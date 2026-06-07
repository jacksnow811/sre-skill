## ADDED Requirements

### Requirement: Manual invocation trigger
The skill SHALL activate when an operator manually provides a diagnosis request — a pasted alert payload, an alert name, or a pod/service/namespace reference — and asks for investigation. The skill SHALL NOT require any automated/webhook trigger to function.

#### Scenario: Operator pastes an alert
- **WHEN** an operator pastes a Prometheus/Alertmanager alert payload and asks what is wrong
- **THEN** the skill activates and begins the matching diagnostic runbook

#### Scenario: Operator names a workload
- **WHEN** an operator references a specific pod or service (e.g. "pod api-7c9 in ns payments is CrashLooping")
- **THEN** the skill activates and begins pod/service-level diagnosis for that target

#### Scenario: No automated trigger required
- **WHEN** no webhook or scheduled trigger is configured
- **THEN** the skill still functions fully via manual invocation

### Requirement: Strict read-only posture
The skill SHALL NOT issue any mutating operation against the cluster, Prometheus, or Elasticsearch. It SHALL only read state (describe, get, list, query, search) and SHALL surface remediation as commands for a human to run, never executing them itself.

#### Scenario: Diagnosis never mutates
- **WHEN** the skill investigates any incident
- **THEN** it performs only read operations and makes no create/update/delete/scale/restart call

#### Scenario: Remediation is delegated to the human
- **WHEN** the skill identifies a fix that requires a mutating action (e.g. `kubectl rollout restart`)
- **THEN** it presents the exact command for the operator to run rather than executing it

### Requirement: Diagnostic output format
The skill SHALL return, for each investigation: a concise root-cause analysis, the supporting evidence it gathered (events, logs, metrics), a ranked list of most-likely root causes, and copy-pasteable recommended commands for the operator.

#### Scenario: Structured RCA returned
- **WHEN** the skill completes an investigation
- **THEN** it outputs root-cause analysis, cited evidence, ranked likely causes, and recommended human-run commands

#### Scenario: Evidence is cited
- **WHEN** the skill states a conclusion
- **THEN** it references the specific event, log line, or metric value that supports it

### Requirement: Single-skill packaging
The capability SHALL be delivered as one `k8s-sre` Claude Code skill whose `SKILL.md` acts as the router/entry point and loads individual runbook and query reference files on demand (progressive disclosure).

#### Scenario: One skill routes to runbooks
- **WHEN** the skill is invoked
- **THEN** `SKILL.md` classifies the symptom and loads only the relevant runbook file(s)

### Requirement: GPU diagnosis out of scope
The skill SHALL focus on core k8s service-health signals using basic k8s/Prometheus metrics. GPU/DCGM-specific diagnosis SHALL be out of scope for this change, with the architecture leaving room to add GPU runbooks later without restructuring.

#### Scenario: GPU request is deferred
- **WHEN** an operator asks for GPU-specific (DCGM/XID/thermal) diagnosis
- **THEN** the skill states GPU diagnosis is not yet covered and continues with any in-scope k8s-level analysis it can provide
