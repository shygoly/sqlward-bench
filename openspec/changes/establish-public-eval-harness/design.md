## Context
SqlWard is an offline Rust/WASM engine. External benchmark runners own model calls, database execution and costs.

## Goals / Non-Goals
Compare fair baselines and publish reproducible evidence. Do not claim general SQL safety, causal certainty or universal model improvement.

## Decisions
### Protocol and data
Verify dataset license, version, download and redistribution rights; record provenance and SHA-256. Arcwise-Plat-SQL is a candidate, not an approved dependency. Use Spider/BIRD only if separately approved. Separate development, frozen evaluation and hidden holdout; prevent answer-derived lineage and prompt leakage. Confirm sample sizes by pilot power analysis before freezing; N=40 and N=400 are planning targets.
### Experiment A
A0 full schema, A1 ordinary schema retrieval, A2 bounded SqlWard context, A3 A2 plus structured diagnostics. Equal underlying metadata, model version, retry/tool budget and execution rules. Measure execution correctness, token/cost, latency and retries. Use at least three pinned model configurations if available; verify exact model IDs and prices before approval.
### Experiment B
B0 standard coding agent with search/build/test, B1 same agent plus real MCP tools. Pin dbt project SHA and use isolated worktrees. Tasks include rename, dependency impact, metric change, view change and regression tests. Independently adjudicate task success and missed impacts; report unsupported dynamic SQL.
### Experiment C
Use isolated synthetic PostgreSQL and frozen policy fixtures. Include direct/indirect column dependencies, missing catalog, relation rules and unsupported syntax. Distinguish DENY from NEED_CONTEXT and actual enforcement from static decisions. Compare database least privilege/native RLS and other compatible controls without weakening baselines. Independently label cases; no self-generated oracle. No production execution.
### Experiment D
Pin hardware, OS, compiler, parser and source SHA; measure cold/warm, cache hit/miss, catalog sizes 100/1000/5000, native/WASM P50/P95/P99, throughput, memory and gzip bytes. Separate parser acceptance from authorization and compare a pinned PostgreSQL reference parser on appropriate fixtures.
### Evidence and statistics
Record run_id, protocol_id, task_id, arm, seed, source_sha, dataset_digest, model_id, status, correctness, latency_ms, input/output tokens, cost_usd and artifact digest. Store redacted traces and SHA-256 manifests. Use paired bootstrap (10,000 resamples, cluster by task/database where appropriate), exact McNemar for paired binary outcomes and Wilcoxon for paired continuous metrics where assumptions hold. Report effect sizes, confidence intervals, missingness, multiplicity and negative results.
### Security and budget
Use environment-injected credentials, local Docker, read-only database roles and resource limits. No secrets in logs or CI artifacts; public CI uses mock providers only. Proposed API budget $72–$200 requires owner approval and provider-side limits; enforce local budget stop. Export sanitized evidence to EvolutionKit via versioned external adapter; no runtime coupling. Independent review and owner approval before public claims.
