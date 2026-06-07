## ADDED Requirements

### Requirement: Standard runbook structure
Every runbook SHALL follow a fixed structure: trigger signal, the queries to run (k8s / PromQL / ES), interpretation logic, a ranked list of most-likely root causes, and recommended human-run remediation commands.

#### Scenario: Runbook follows the standard shape
- **WHEN** any runbook in the catalog is authored or used
- **THEN** it contains, in order, trigger signal → queries → interpretation → ranked root causes → recommended commands

#### Scenario: Recommended commands are read-only-safe to suggest
- **WHEN** a runbook lists recommended commands
- **THEN** mutating commands are clearly marked as operator-executed and are never run by the skill

### Requirement: Core runbook catalog
The skill SHALL ship runbooks covering the core service-health failure modes: CrashLoopBackOff, OOMKilled, ImagePullBackOff, Pod Pending / unschedulable, PersistentVolume filling up, stuck Deployment rollout, Node NotReady, and Service has no endpoints.

#### Scenario: A covered failure mode has a runbook
- **WHEN** an incident matches one of the listed failure modes
- **THEN** the skill has a dedicated runbook for it and follows that runbook

#### Scenario: Unknown symptom falls back to generic triage
- **WHEN** an incident does not match any catalog runbook
- **THEN** the skill performs generic read-only triage (describe, events, logs, basic metrics) and reports findings

### Requirement: Pod-error to ES-log correlation flow
For pod-level errors, the skill SHALL gather k8s events and previous-crash logs, then correlate them with application logs in Elasticsearch scoped to the affected pod/container and a relevant time window, producing a unified timeline.

#### Scenario: CrashLoopBackOff pulls and correlates ES logs
- **WHEN** the skill diagnoses a CrashLoopBackOff pod
- **THEN** it reads k8s events and `--previous` logs AND queries Elasticsearch for that pod/container's logs in the crash time window, correlating them into one timeline

#### Scenario: ES fields resolved from cluster context
- **WHEN** the skill builds an Elasticsearch query for pod logs
- **THEN** it uses the index pattern and k8s-metadata field names defined in `cluster-context.md`

### Requirement: Alert to root-cause PromQL flow
For Prometheus alerts, the skill SHALL map the alert name to its runbook and run drill-down PromQL to establish the root cause, including quantitative projections where applicable (e.g. for a filling PersistentVolume, computing the fill rate and estimated time-to-full).

#### Scenario: PVC-filling alert estimates time-to-full
- **WHEN** the skill diagnoses a `KubePersistentVolumeFillingUp`-style alert
- **THEN** it queries available/used volume bytes over time, computes the fill rate, and estimates when the volume will be full

#### Scenario: Alert mapped to its runbook
- **WHEN** an alert name is provided
- **THEN** the skill selects the runbook registered for that alert name and runs its drill-down queries
