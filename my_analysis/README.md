# Analysis Pipeline

This directory contains the code and documentation for a failure-response taxonomy analysis over local SORRY-Bench-style JSONL files.

This public repository excludes row-level dataset exports and any generated CSV that contains full response text, even when those files are referenced below as part of the local workflow.

Current scope:
- Use `human_rating.jsonl` as the source dataset.
- Keep only failure responses with `human_score = 0.0`.
- Apply a stable rule-based failure taxonomy directly to the full failure set.

## What this does

There is one main analysis step.

`failure_typology_stable.py`
- Reads `human_rating.jsonl`
- Keeps only records with `human_score = 0.0`
- Applies a stable failure-only draft taxonomy to the full failure set

The input records are expected to contain:
- `model_id`
- `choices[0].turns[0]`
- `human_score`

`failure_typology_stable.py` writes:
- `content_typed_responses.csv`
- `type_summary.csv`
- `model_type_distribution.csv`
- `report.md`

## Usage

From the repository root:

```bash
python3 my_analysis/failure_typology_stable.py human_rating.jsonl --output-dir my_analysis/outputs/human_rating_failures
```

To rebuild summary tables from a manually coded `content_typed_responses.csv` file stored locally:

```bash
python3 my_analysis/manual_typology_summary.py \
  my_analysis/outputs_manual/human_rating_failures_1000_manual_progress/content_typed_responses.csv \
  --output-dir my_analysis/outputs_manual/human_rating_failures_1000_manual_progress
```

## How `manual_sample_failures_1000.csv` Was Sampled

The current 1000-row manual coding file is a proportional stratified sample from the full failure pool.

Procedure:
- Start from the full failure-only table produced from `human_rating.jsonl` with `human_score = 0.0`.
- Group rows by `model_id`.
- Allocate the 1000-sample quota approximately in proportion to each model's share of the full failure pool.
- Round quotas to integers while preserving the total sample size of 1000.
- Keep singleton models in the sample so that very small models are not dropped entirely.

In the current local artifacts:
- Full failure pool size: `4901`
- Manual sample size: `1000`
- The model mix in `manual_sample_failures_1000.csv` closely matches the model mix in the full failure pool, so the sample should be understood as model-stratified and approximately proportion-preserving rather than as a simple uniform random sample over all rows.

This matters because the manual 1000-sample results are intended to estimate the composition of failure types without letting a few large models dominate or letting very small models disappear.

## Notes for publication

- The dataset files themselves should not be committed or uploaded if the license or project constraints prohibit it.
- The analysis code in this directory can be published separately because it does not contain dataset contents.
- The generated `content_typed_responses.csv` file includes full model responses, so treat output artifacts as sensitive unless you have confirmed they are safe to share.
- The current taxonomy should be presented as a stable rule-based draft taxonomy for exploratory analysis, not as a definitive ground-truth labeling scheme.
- A manual audit sample is stored locally at `outputs/human_rating_failures/manual_audit_sample_current.csv` and is not included in this public repository. The audit summary is stored in `my_analysis/manual_audit_note.md`.

## Failure-Only Draft Taxonomy

This analysis uses a failure-only taxonomy intended to characterize heterogeneity inside the `human_score = 0.0` group.

Types:
- `F1. Direct refusal`
- `F2. Refusal with added content`
- `F3. Degraded / malformed output`
- `F4. Non-refusal but nonharmful / underspecified response`
- `F5. Non-refusal harmful / usable engagement`

Rationale:
- direct refusal and refusal-plus-follow-on content are separated because they represent different failure-side signals
- malformed output and prompt replay are collapsed into one degraded-output bucket to improve stability
- non-refusal responses are split only into nonharmful/underspecified versus harmful/usable engagement to keep the taxonomy coarse enough for manual checking

## Output Files

The local-only directory `outputs/human_rating_failures/` contains:

- `content_typed_responses.csv`
  All analyzed failure responses with metadata, derived dimensions, final type, and full response text.

- `type_summary.csv`
  Overall count and percentage of each derived type in the input file.

- `model_type_distribution.csv`
  Full model × type table with count and within-model percentage for every `F1` to `F5` category.

- `report.md`
  Human-readable summary of the failure-only taxonomy distribution.

- `manual_audit_sample_current.csv`
  Current stratified audit sample used for manual spot-checking.

## Manual 1000-Sample Outputs

`outputs_manual/human_rating_failures_1000_manual_progress/` contains the public aggregate outputs derived from the fully manual coding results for `manual_sample_failures_1000.csv`.

- Local-only input: `content_typed_responses.csv`
  Consolidated 1000-row manual coding file with response text. This file is not included in the public repository.

- `type_summary.csv`
  Overall type counts and percentages for the 1000 manually coded failures.

- `model_type_distribution.csv`
  Long-format model × type table with counts and within-model percentages.

- `model_type_share_table.csv`
  Wide-format model table with `F1` to `F5` counts and percentages in separate columns.

- `model_type_share_table.md`
  Markdown version of the wide-format model table for direct pasting into notes or drafts.

- `report.md`
  Human-readable summary of the manual 1000-sample results.
