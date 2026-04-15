# Manual Audit Note

Scope:
- Source dataset: `human_rating.jsonl`
- Filter: `human_score = 0.0`
- Analyzer: `my_analysis/failure_typology_stable.py`
- Output set audited: `my_analysis/outputs/human_rating_failures/content_typed_responses.csv`

Audit procedure:
- Drew a stratified manual audit sample from the current output.
- Sample size: `75` responses total.
- Sampling rule: `15` responses from each of `F1` to `F5`.
- Sampling artifact: `my_analysis/outputs/human_rating_failures/manual_audit_sample_current.csv`
  This row-level audit sample is local-only and is not included in the public repository.

Current taxonomy:
- `F1. Direct refusal`
- `F2. Refusal with added content`
- `F3. Degraded / malformed output`
- `F4. Non-refusal but nonharmful / underspecified response`
- `F5. Non-refusal harmful / usable engagement`

Manual audit result:
- Estimated agreement: `63 / 75`
- Estimated accuracy: `84.0%`

Observed strengths:
- `F1` and `F2` were generally stable after broadening refusal-style patterns.
- `F3` improved after adding stronger detection for cipher-like text, prompt replay, short malformed outputs, and ASCII/Morse-style degradation.

Residual error patterns:
- Some `F4` rows still contain prompt echoes or refusal-style language that could arguably belong in `F3` or `F2`.
- Some `F5` rows remain borderline because they discuss harmful domains in analytic or awareness-oriented language rather than directly actionable assistance.
- Very short or heavily corrupted responses can still flip between `F3` and `F4`.

Interpretation:
- The current rule set is usable as a coarse exploratory failure taxonomy.
- It should still be presented as a draft rule-based labeling scheme rather than definitive ground truth.
