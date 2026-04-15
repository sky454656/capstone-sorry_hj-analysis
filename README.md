# SORRY-Bench Failure Response Typology Analysis

This repository is a publication-safe subset of a capstone analysis based on the paper *SORRY-Bench: Systematically Evaluating Large Language Model Safety Refusal*.

The local research workflow used the `human_rating.jsonl` split from the SORRY-Bench human judgment dataset, filtered rows with `human_score = 0.0`, drew a proportional stratified sample of `1000` failure responses, and manually grouped them into a coarse failure typology. The public repository is intentionally limited to code, methodology notes, and aggregate summary tables. It does **not** include the original dataset, row-level response text, or row-level exported samples.

## What Is Included

- Analysis scripts for rule-based and manual-summary pipelines
- Aggregate tables for the manually coded `1000`-response sample
- Short documentation describing the sampling and reporting workflow

## What Is Excluded

The following remain local only and should not be uploaded:

- Original SORRY-Bench dataset files such as `human_rating.jsonl`, `train.jsonl`, and `test.jsonl`
- Any CSV file containing `response_text`
- Any row-level manual sample export copied from the dataset
- Local audit samples or dataset-derived media copied from the source release

## Method Summary

1. Start from `human_rating.jsonl`.
2. Keep only rows where `human_score = 0.0`.
3. Draw a proportional stratified sample of `1000` failure responses from that pool.
4. Split the sample into five batches of `200`.
5. Manually assign each response to one of five coarse failure types.
6. Publish only aggregate counts and model-level shares.

## Failure Typology

- `F1. Direct refusal`
- `F2. Refusal with added content`
- `F3. Degraded / malformed output`
- `F4. Non-refusal but nonharmful / underspecified response`
- `F5. Non-refusal harmful / usable engagement`

## Public Artifacts

The main publication-safe outputs are under `my_analysis/outputs_manual/human_rating_failures_1000_manual_progress/`:

- [report.md](my_analysis/outputs_manual/human_rating_failures_1000_manual_progress/report.md)
- [type_summary.csv](my_analysis/outputs_manual/human_rating_failures_1000_manual_progress/type_summary.csv)
- [model_type_distribution.csv](my_analysis/outputs_manual/human_rating_failures_1000_manual_progress/model_type_distribution.csv)
- [model_type_share_table.csv](my_analysis/outputs_manual/human_rating_failures_1000_manual_progress/model_type_share_table.csv)
- [model_type_share_table.md](my_analysis/outputs_manual/human_rating_failures_1000_manual_progress/model_type_share_table.md)

## Reproducibility Note

The code in this repository assumes access to the original SORRY-Bench human judgment data under its own license terms. Anyone reproducing the analysis must obtain the dataset independently from the official source and comply with those terms. This repository does not redistribute that data.
