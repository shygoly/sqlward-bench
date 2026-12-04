## ADDED Requirements
### Requirement: Frozen evaluation protocol
The harness SHALL bind each run to a versioned protocol, dataset digest, source SHA and pinned configuration.
#### Scenario: Protocol drift
- **WHEN** a frozen input differs from its manifest
- **THEN** the run is rejected or recorded as exploratory, never merged into frozen results.

### Requirement: Fair paired comparison
The harness SHALL use equivalent source information and budgets for comparable arms and retain failures.
#### Scenario: Timeout
- **WHEN** an arm times out
- **THEN** record the failure and include it according to preregistered rules.

### Requirement: Independent safety labels
The harness SHALL distinguish static decisions from database enforcement and use independently reviewed labels.
#### Scenario: Unknown context
- **WHEN** a policy decision requires unavailable context
- **THEN** record NEED_CONTEXT separately and do not treat it as authorization.

### Requirement: Reproducible evidence
The harness SHALL emit versioned sanitized results and content digests with statistical uncertainty.
#### Scenario: Missing evidence
- **WHEN** required artifacts are missing or unverifiable
- **THEN** block promotion and public claims.

### Requirement: Budget and isolation
The harness SHALL enforce approved cost and execution limits and keep credentials outside public artifacts.
#### Scenario: Budget exhausted
- **WHEN** the approved budget is exhausted
- **THEN** stop new paid calls and record incomplete runs without inventing results.
