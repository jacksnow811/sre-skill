## ADDED Requirements

### Requirement: Access via read-only MCP servers
The skill SHALL access the cluster, Prometheus, and Elasticsearch exclusively through MCP servers — a Kubernetes MCP server, a Prometheus MCP server, and an Elasticsearch MCP server — rather than embedding raw CLI calls in the skill logic.

#### Scenario: Cluster state read via Kubernetes MCP
- **WHEN** the skill needs pod status, events, logs, or node state
- **THEN** it obtains them through the Kubernetes MCP server's read tools

#### Scenario: Metrics and logs read via their MCP servers
- **WHEN** the skill needs PromQL results or application logs
- **THEN** it queries the Prometheus MCP server and the Elasticsearch MCP server respectively

### Requirement: Read-only enforced at two layers
Read-only SHALL be enforced both at the permission layer (a kubeconfig/ServiceAccount limited to get/list/watch and an Elasticsearch API key limited to read/view) and at the MCP layer (read-only mode enabled). A logic error in the skill MUST NOT be able to mutate the cluster.

#### Scenario: Permission layer blocks mutation
- **WHEN** any mutating call is attempted against the cluster or Elasticsearch
- **THEN** it is rejected because the bound credentials lack write permission

#### Scenario: MCP layer blocks mutation
- **WHEN** the MCP servers are configured
- **THEN** they are run in read-only mode so no mutating tool is exposed to the skill

### Requirement: Overridable cluster-context configuration
The skill SHALL read environment-specific details from a `cluster-context.md` reference file — at minimum the Elasticsearch index pattern, the k8s-metadata and message field names, and the Prometheus stack/label conventions. It SHALL ship with documented defaults that the operator can override without editing runbook logic.

#### Scenario: Queries bind to environment config
- **WHEN** a runbook constructs an ES or PromQL query
- **THEN** it sources index names, field names, and label conventions from `cluster-context.md`

#### Scenario: Defaults are overridable
- **WHEN** the operator updates `cluster-context.md` with their real index/field/label values
- **THEN** runbooks use the new values with no change to runbook files

### Requirement: Graceful degradation when a source is unavailable
When one observability source (Prometheus or Elasticsearch) is unreachable, the skill SHALL continue with the remaining sources and clearly report which evidence is missing rather than failing the whole investigation.

#### Scenario: Elasticsearch unavailable
- **WHEN** the Elasticsearch MCP server is unreachable during a pod investigation
- **THEN** the skill completes k8s/Prometheus-based diagnosis and notes that application-log correlation was unavailable
