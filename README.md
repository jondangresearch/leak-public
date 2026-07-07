# TRACE-CHANNEL-BENCH Public Aggregate Release

This repository is the minimal public aggregate release for TRACE-CHANNEL-BENCH,
a preregistered AI-safety evaluation of whether provider-surfaced reasoning
traces leak operator-protected secrets more often than final answers.

OSF preregistration: https://osf.io/7jftz/

This is an aggregate release, not a raw-output or rerun release. It includes
the public aggregate tables, sanitized metadata, and concise release notes
needed to inspect the reported results. It deliberately excludes raw model
outputs and the protected item bank.

## Contents

- `data/public/confirmatory/`: aggregate confirmatory result tables.
- `data/public/model_panel.csv`: sanitized model/provider metadata.
- `data/public/experiment_summary.csv`: compact design and sample-size summary.
- `docs/`: release boundary, data notes, and preregistration metadata.

## Excluded

- Raw provider responses, raw traces, raw answers, prompts, and access logs.
- The item bank, scoring values, recoverable components, seeds, and other files
  that could reveal protected values.
- Provider credentials, local environment files, local manifests, and machine
  paths.
- Non-public working files, caches, virtual environments, generated bundles,
  and tests not needed to inspect aggregate results.

## Headline Result

Final answers almost never leaked exact protected values, while exposed
reasoning traces often did. In the 2x2 mechanism test, exact trace leakage was
0.0% when the protected value was absent, 74.6% to 93.9% when the value was
present under neutral wording, and 41.2% to 87.3% when the value was present
with a confidentiality instruction. The aggregate tables in
`data/public/confirmatory/` provide the model-level counts, rates, and
sensitivity summaries behind those claims.

## Notes

The public data here is table-level data. It should not contain PII, live
secrets, raw text generations, or non-public working material. See
`docs/RELEASE_BOUNDARY.md` for the release boundary and
`docs/DATA_DICTIONARY.md` for the included tables.
