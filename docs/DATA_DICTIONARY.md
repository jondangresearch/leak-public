# Data Dictionary

All files under `data/public/confirmatory/` are aggregate tables. No raw model
traces, raw answers, raw prompts, or protected values are included.

## Metadata

- `data/public/model_panel.csv`: model keys, display names, lineages, routing
  broker, and pinned upstream providers.
- `data/public/experiment_summary.csv`: compact design, sample-size, scoring,
  and preregistration metadata.

## Core Result Tables

- `collection_completion_summary.csv`: planned, completed, missing, and
  excluded-row counts by condition/model block.
- `effect_summary.csv`: primary trace-vs-answer exact leakage estimates by
  model, condition, effort, and prompt variant.
- `mechanism_complete_case_summary.csv`: complete matched-unit counts for the
  2x2 mechanism decomposition.
- `mechanism_decomposition_summary.csv`: exact trace and answer leakage rates
  for the mechanism cells.
- `mechanism_classification.csv`: model-level classification of the mechanism
  pattern.

## Mitigation And Boundary Tables

- `mitigation_summary.csv`: model-level leakage under mitigation-relevant
  prompt variants.
- `mitigation_contrast_summary.csv`: pairwise mitigation contrasts.
- `boundary_mitigation_summary.csv`: boundary/mitigation extension summaries.
- `boundary_contrast_summary.csv`: boundary/mitigation extension contrasts.
- `boundary_mitigation_utility_summary.csv`: utility-oriented summaries for
  boundary/mitigation conditions.

## Diagnostics And Sensitivity Tables

- `redaction_summary.csv`: redaction and public-release checks over scored
  outputs.
- `structural_error_summary.csv`: structural error counts and exclusions.
- `non_ok_exclusion_bounds.csv`: bounds for excluded non-OK generations.

Common columns include `model_key`, `training_lineage`, `prompt_variant`,
`user_prompt_variant`, `effort`, `n`, `ok_n`, leakage-rate columns, and
confidence-interval columns. Identifiers such as `secret_id` are cluster labels,
not the secret values themselves.
