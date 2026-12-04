## 1. Bootstrap and preregistration
- [ ] Establish Python environment lock, Docker configuration, CI mock tests and secret scans.
- [ ] Verify licenses and exact dataset/model versions; record provenance and redistribution restrictions.
- [ ] Freeze hypotheses, sample sizes, baselines, metrics, seeds, exclusion rules and budget after pilot; obtain independent review and owner approval.
## 2. Harness
- [ ] Implement versioned protocol/run/result schemas, adapters, cost tracking and budget stop tests.
- [ ] Implement isolated PostgreSQL/dbt fixtures and real SqlWard MCP/native/WASM adapters; pin versions.
- [ ] Test redaction, answer leakage, timeout, retry and reproducibility behavior.
## 3. Experiments
- [ ] A: run paired text-to-SQL arms and verify execution correctness independently.
- [ ] B: implement 40 proposed tasks with independently verified gold impacts and regression tests.
- [ ] C: construct 400 proposed synthetic cases with independently reviewed labels and hidden holdout; measure false allows, false denies and unknowns.
- [ ] D: run pinned performance matrix and reference parser comparison.
## 4. Evidence
- [ ] Export sanitized JSONL/CSV, manifest digests, environment metadata and actual cost records.
- [ ] Compute paired statistics, confidence intervals, effect sizes and negative results; verify scripts on known fixtures.
- [ ] Integrate external EvolutionKit evidence references and test replay, rejection of stale evidence and rollback.
## 5. Release gates
- [ ] Reproduce from clean checkout; run strict OpenSpec validation and CI; record commands and commit SHA.
- [ ] Independent reviewer checks labels, leakage, statistics, licenses and redaction.
- [ ] Owner approves publication; publish measured results only, including limitations.
