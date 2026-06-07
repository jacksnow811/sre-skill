## 1. Skill scaffold & read-only contract

- [ ] 1.1 Create `.claude/skills/k8s-sre/` with `SKILL.md` (name, description, trigger keywords for pod errors + pasted alerts)
- [ ] 1.2 Write the router section in `SKILL.md` that classifies a symptom (pod / storage / node / service / unknown) and loads only the matching runbook file
- [ ] 1.3 Document the strict read-only posture in `SKILL.md`: only read tools, remediation emitted as human-run commands, never executed
- [ ] 1.4 Define the standard diagnostic output format (RCA + cited evidence + ranked causes + recommended commands)
- [ ] 1.5 Add a "GPU diagnosis not yet covered" deferral note and leave a documented mount point for future GPU runbooks

## 2. Environment configuration layer

- [ ] 2.1 Create `cluster-context.md` with placeholder/default values: ES index pattern, k8s-metadata field names, message field, Prometheus stack + label conventions — each marked TODO for operator override
- [ ] 2.2 Establish the convention that runbooks reference symbolic config from `cluster-context.md` rather than literals
- [ ] 2.3 Document how the operator overrides defaults without editing runbook logic

## 3. Query libraries

- [ ] 3.1 Create `queries/promql.md` with parameterized drill-down PromQL snippets (memory vs limit, restart rate, volume available/used over time, replica availability)
- [ ] 3.2 Create `queries/esql.md` with parameterized ES/ES|QL templates for pod/container log retrieval scoped by time window, binding field names from `cluster-context.md`
- [ ] 3.3 Add the time-to-full computation recipe (fill rate from volume bytes → estimated exhaustion time)

## 4. Core runbooks

- [ ] 4.1 `runbooks/crashloopbackoff.md` (events + `--previous` logs + ES log correlation timeline)
- [ ] 4.2 `runbooks/oomkilled.md` (exit 137 / memory vs limit)
- [ ] 4.3 `runbooks/imagepullbackoff.md` (registry / tag / pull secret)
- [ ] 4.4 `runbooks/pod-pending-unschedulable.md` (allocatable / taints / PVC binding)
- [ ] 4.5 `runbooks/pv-filling-up.md` (alert → fill rate → time-to-full)
- [ ] 4.6 `runbooks/rollout-stuck.md` (available vs desired replicas, readiness probe failures + ES log)
- [ ] 4.7 `runbooks/node-notready.md` (node conditions, resource pressure, blast radius of affected pods)
- [ ] 4.8 `runbooks/service-no-endpoints.md` (endpoints empty, readiness, access-log check)
- [ ] 4.9 Ensure every runbook follows the fixed schema: signal → queries → interpretation → ranked causes → recommended commands
- [ ] 4.10 Add a generic-triage fallback path for symptoms not matching any runbook

## 5. MCP access layer

- [ ] 5.1 Document/configure the Kubernetes MCP server in read-only mode
- [ ] 5.2 Document/configure the Prometheus MCP server (PromQL + active alerts)
- [ ] 5.3 Document/configure the Elasticsearch MCP server in read-only mode
- [ ] 5.4 Provide the read-only RBAC ServiceAccount manifest (get/list/watch) and document the read-only ES API key setup
- [ ] 5.5 Verify two-layer read-only: credentials reject writes AND MCP runs read-only
- [ ] 5.6 Implement graceful-degradation behavior when Prometheus or ES is unreachable

## 6. Validation

- [ ] 6.1 Dry-run the CrashLoopBackOff flow end-to-end against placeholder/staging data and confirm ES-log correlation
- [ ] 6.2 Dry-run the PV-filling alert flow and confirm time-to-full estimate
- [ ] 6.3 Confirm no mutating call is possible (attempt a write with bound creds → rejected)
- [ ] 6.4 Hand off `cluster-context.md` to the operator to fill real ES/Prometheus values, then re-validate the two headline flows
