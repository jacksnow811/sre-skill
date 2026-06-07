## Context

A senior SRE operates an H200 GPU k8s cluster monitored by Prometheus, Grafana, and Elasticsearch. Incident diagnosis today means manually correlating `kubectl` events/logs, PromQL, and ES app logs. We want a Claude Code skill that automates the *reading and correlating* while keeping a human firmly in control of any change.

Constraints fixed with the operator:
- Access is exclusively through **read-only MCP servers** (not raw CLI in skill logic).
- The skill is **diagnose-only** — it never mutates the cluster; it emits recommended commands.
- Triggering is **manual** (operator pastes an alert or names a workload).
- Scope is **core k8s service health**; GPU/DCGM diagnosis is parked.
- ES/Prometheus environment specifics will be supplied later; the design must not hard-code them.

The repo uses OpenSpec spec-driven workflow; this design backs the three capabilities `k8s-sre-skill`, `k8s-diagnostic-runbooks`, and `observability-mcp-access`.

## Goals / Non-Goals

**Goals:**
- One maintainable `k8s-sre` skill that routes a symptom to the right runbook and returns a cited RCA plus human-run commands.
- Decouple runbook *knowledge* from data *access* (MCP) and from *environment specifics* (`cluster-context.md`), so each can change independently.
- Make the read-only guarantee structural, not just behavioral.
- Cover the two headline flows: pod-error → ES-log correlation, and alert → root-cause PromQL (with time-to-full projection for filling volumes).

**Non-Goals:**
- GPU/DCGM runbooks (parked; architecture leaves a mount point).
- Automated/webhook/scheduled triggering and any auto-remediation.
- Building or modifying the MCP servers themselves (we configure existing ones).
- Defining the operator's real index/field/label values now (placeholders + defaults only).

## Decisions

**1. MCP servers over raw CLI in skill logic.**
Chosen so the knowledge layer stays portable and the access layer can enforce read-only centrally. Candidates: Kubernetes — `containers/kubernetes-mcp-server` (has a read-only mode, actively maintained); Prometheus — a PromQL/alerts query MCP (e.g. `pab1it0/prometheus-mcp-server`); Elasticsearch — `elastic/mcp-server-elasticsearch` (read-oriented, ES|QL). Alternative considered: embedding `kubectl`/`curl` in the skill — rejected because read-only enforcement and tool boundaries become the skill's responsibility and are easy to get wrong.

**2. Single skill with progressive disclosure, not a multi-skill suite.**
`SKILL.md` is a thin router; runbooks and query libraries live in bundled files loaded on demand. Chosen for simpler maintenance at the current (modest) runbook count. Alternative considered: 3 focused skills (triage/pod/alert) — better trigger precision but more files to keep in sync; revisit if the catalog grows large.

**3. Two-layer read-only enforcement.**
Layer 1 (authoritative): bound credentials — a kubeconfig/ServiceAccount limited to `get/list/watch` and an ES API key limited to read/view. Layer 2 (defense in depth): MCP servers run in read-only mode. Rationale: even a buggy skill or a compromised prompt cannot mutate the cluster because the credentials themselves cannot. Alternative considered: relying on MCP read-only flags alone — rejected as a single point of failure.

**4. Environment specifics isolated in `cluster-context.md`.**
Runbooks reference symbolic config (ES index pattern, k8s-metadata field names, message field, Prometheus label conventions). Ships with documented industry-standard defaults the operator overrides later. Rationale: lets us finish and validate the spec/skill before the operator hands over real values, and keeps runbooks environment-agnostic.

**5. Fixed runbook schema.**
Every runbook: trigger signal → queries (k8s/PromQL/ES) → interpretation → ranked root causes → recommended commands. Rationale: predictable output, easy to author/review, and each scenario doubles as a test case.

**6. Graceful degradation.**
If Prometheus or ES is unreachable, continue with remaining sources and flag the missing evidence rather than aborting. Rationale: partial diagnosis under a partial outage is exactly when the SRE needs help most.

## Risks / Trade-offs

- **MCP server maturity / drift in tool names** → Pin versions; keep the access layer thin so a swap touches config, not runbooks.
- **ES field/index assumptions wrong before real values arrive** → All queries bind to `cluster-context.md`; defaults are clearly marked TODO so a mismatch is obvious, not silent.
- **Single-skill router mis-classifies an ambiguous symptom** → Generic triage fallback path always available; router cites why it chose a runbook so the operator can redirect.
- **Read-only ES API key still allows expensive queries** → Scope queries by pod/time-window from context; document query cost expectations in the runbook.
- **Over-trust in ranked root causes** → Output always cites raw evidence so the operator can verify, and remediation is never auto-applied.

## Migration Plan

This is additive (new skill + MCP config); nothing to migrate or roll back in production.
1. Author the skill files (`SKILL.md`, `runbooks/`, `queries/`, `cluster-context.md`) with default placeholders.
2. Stand up the three MCP servers in read-only mode against read-only credentials.
3. Validate runbooks against placeholder/staging data.
4. Operator fills real values into `cluster-context.md`; re-validate the two headline flows.
- Rollback: remove the skill and MCP config; no cluster state was ever changed.

## Open Questions

- ES index naming + k8s-metadata field names + message field (operator to provide → `cluster-context.md`).
- Is Prometheus `kube-prometheus-stack` (so we can use its standard alert names/labels directly) or custom?
- Final MCP server choices and how credentials are mounted/secured in the operator's environment.
- Read-only kubeconfig/ServiceAccount: operator-provided, or do we ship the RBAC manifest as part of this skill?
