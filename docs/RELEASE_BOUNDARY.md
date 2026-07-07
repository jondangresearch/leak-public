# Public Release Boundary

This release is intentionally smaller than the source repository. It is meant
for public inspection of the confirmed aggregate findings, not for redistributing
raw model outputs or protected item material.

## Included

- Aggregate confirmatory tables with counts, rates, model labels, condition
  labels, confidence intervals, and sensitivity summaries.
- Sanitized model/provider metadata and a compact experiment summary.
- Concise release-boundary and data-dictionary notes.

## Excluded

- Raw provider JSON, raw traces, raw answers, prompts, completion logs, and raw
  access logs.
- Live item-bank values, scoring values, seeds, recoverable component curation,
  and source material that could reconstruct protected values.
- Credentials, `.env` files, local-only manifests, local machine paths, and
  provider-routing validation artifacts.
- Non-public working files and test fixtures not needed to inspect aggregate
  results.

## Why This Boundary

The central public claim is an aggregate claim: exposed trace channels leaked
exact protected values far more often than final answers, and leakage vanished
when the protected value was absent from context. The raw traces and protected
values are not needed to inspect those aggregate claims, and releasing them
would create avoidable security and privacy risk.
