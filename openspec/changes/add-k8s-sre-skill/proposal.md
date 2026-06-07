## Why

Operating an H200 k8s cluster currently requires an SRE to manually pivot between `kubectl`, Prometheus, and Elasticsearch every time a pod errors or an alert fires — correlating events, previous-crash logs, app logs, and metrics by hand under time pressure. A single read-only Claude Code skill can encode the team's diagnostic runbooks and drive these tools through MCP, turning "pod X is CrashLooping" or a pasted alert into a root-cause analysis with ready-to-run remediation commands — without ever mutating the cluster itself.

## What Changes

- Add a single `k8s-sre` Claude Code skill that performs **read-only** service-health diagnosis on the cluster.
- The skill is **manually triggered**: the operator pastes an alert payload or a pod/service name and asks for investigation.
- The skill accesses the cluster, Prometheus, and Elasticsearch exclusively through **read-only MCP servers** — it never runs mutating operations. It outputs recommended `kubectl`/remediation commands for the human to execute.
- Ship a catalog of core k8s **diagnostic runbooks** (CrashLoopBackOff, OOMKilled, ImagePullBackOff, Pending/unschedulable, PVC filling up, stuck rollout, Node NotReady, Service has no endpoints), each with a fixed structure: signal → queries → interpretation → ranked root causes → recommended commands.
- Ship a `cluster-context.md` reference file holding environment-specific details (ES index naming + k8s metadata field names, Prometheus stack/label conventions) that the runbooks read, so queries map to the real environment. Ships with documented defaults that the operator overrides later.
- GPU/DCGM-specific diagnosis is explicitly **out of scope for this change** (parked); the architecture leaves a mount point so GPU runbooks can be added later without restructuring.

## Capabilities

### New Capabilities
- `k8s-sre-skill`: The skill's invocation contract — when it triggers, its strict read-only posture, and the format of its diagnostic output (root-cause analysis plus recommended human-run commands, never mutating the cluster).
- `k8s-diagnostic-runbooks`: The catalog of core service-health runbooks and the standard structure every runbook must follow, including the pod-error → ES-log-correlation flow and the alert → root-cause-PromQL flow.
- `observability-mcp-access`: How the skill reaches the cluster, Prometheus, and Elasticsearch through read-only MCP servers, with read-only enforced at both the permission layer and the MCP layer, plus the overridable `cluster-context.md` environment configuration.

### Modified Capabilities
<!-- None. This is a greenfield skill; no existing specs in openspec/specs/. -->

## Impact

- **New skill**: `.claude/skills/k8s-sre/` (`SKILL.md`, `runbooks/`, `queries/`, `cluster-context.md`).
- **New dependencies / infra**: three MCP servers (Kubernetes, Prometheus, Elasticsearch) configured in read-only mode; a read-only kubeconfig/ServiceAccount and read-only ES API key (operator-provided).
- **No production cluster changes**: the skill is diagnostic only; it issues no mutating API calls.
- **Out of scope (parked)**: GPU/DCGM runbooks, automated/alert-driven triggering, and any auto-remediation.
