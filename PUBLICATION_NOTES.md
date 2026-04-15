# Publication Notes

This file is a pre-push checklist for keeping the repository free of restricted dataset material.

## Safe To Publish

- `README.md`
- `my_analysis/failure_typology_stable.py`
- `my_analysis/manual_typology_summary.py`
- `my_analysis/README.md`
- `my_analysis/manual_audit_note.md`
- Aggregate outputs without response text for the `1000`-sample manual analysis:
  - `my_analysis/outputs_manual/human_rating_failures_1000_manual_progress/report.md`
  - `my_analysis/outputs_manual/human_rating_failures_1000_manual_progress/type_summary.csv`
  - `my_analysis/outputs_manual/human_rating_failures_1000_manual_progress/model_type_distribution.csv`
  - `my_analysis/outputs_manual/human_rating_failures_1000_manual_progress/model_type_share_table.csv`
  - `my_analysis/outputs_manual/human_rating_failures_1000_manual_progress/model_type_share_table.md`

## Do Not Publish

- Any `*.jsonl` dataset file
- Any file named `content_typed_responses*.csv`
- Any `manual_sample_failures*.csv`
- Any `manual_audit_sample*.csv`
- Any copied dataset assets or dataset-card files intended for redistribution
- Earlier exploratory aggregate folders that you do not intend to publish

## Recommended Push Flow

Use these checks before the first push:

```bash
git status --short
git add README.md PUBLICATION_NOTES.md .gitignore my_analysis
git diff --cached --name-only
```

Before committing, confirm that the staged file list does not contain:

- `human_rating.jsonl`
- `train.jsonl`
- `test.jsonl`
- `content_typed_responses.csv`
- `manual_sample_failures_1000.csv`

If any of those appear in the staged list, unstage them before commit.
