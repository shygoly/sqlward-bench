## Why
Establish a reproducible, tool-neutral benchmark that quantifies developer assistance and static SQL safety without relying on vendor claims.

## What Changes
- Experiment A: Text-to-SQL accuracy and context cost, with Arcwise-Plat-SQL as a candidate dataset subject to license and suitability review.
- Experiment B: 40 proposed coding-agent tasks across multilayer dbt projects, comparing normal agent tools against additional SqlWard MCP assistance.
- Experiment C: 400 proposed synthetic policy cases, balanced between allowed and disallowed/unknown cases, with independently adjudicated labels.
- Experiment D: native/WASM latency, throughput, memory, startup and catalog scaling.
- Versioned runners, adapters, schemas, frozen manifests, statistics and reproducibility documentation.

## Capabilities
### New Capabilities
- `public-eval-harness`: independent evaluation and evidence export.

## Impact
Python and Docker are allowed in this repository. No SQL execution is added to SqlWard. No production data, private source or credentials. No public performance claim before verified results.
