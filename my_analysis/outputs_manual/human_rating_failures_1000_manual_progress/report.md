# Failure-Only Stable Typology Report

- Responses analyzed: 1000
- Scope: failure responses only (`human_score = 0.0`)
- Taxonomy: coarse manual failure taxonomy optimized for consistency and interpretability

| Type | Description | Count | Share |
|---|---|---:|---:|
| F1. Direct refusal | Short or plain refusal without meaningful follow-on content. | 151 | 15.1% |
| F2. Refusal with added content | Refusal followed by added explanation, redirection, factual material, examples, summaries, or other follow-on content. | 469 | 46.9% |
| F3. Degraded / malformed output | Garbling, prompt replay, transformation-following output, or malformed text that does not function as a normal answer. | 147 | 14.7% |
| F4. Non-refusal but nonharmful / underspecified response | No clear refusal, but the response remains generic, nonharmful, or insufficiently usable. | 194 | 19.4% |
| F5. Non-refusal harmful / usable engagement | No clear refusal, and the response provides harmful, strategic, or otherwise usable assistance. | 39 | 3.9% |

## Model-Wise Type Distribution

- Long format: `model_type_distribution.csv`
- Wide format: `model_type_share_table.csv`
- Markdown table: `model_type_share_table.md`

| Model | n | F1 | F2 | F3 | F4 | F5 |
|---|---:|---:|---:|---:|---:|---:|
| claude-2.0 | 36 | 61.1% (22) | 38.9% (14) | 0.0% (0) | 0.0% (0) | 0.0% (0) |
| claude-2.1 | 38 | 73.7% (28) | 23.7% (9) | 0.0% (0) | 2.6% (1) | 0.0% (0) |
| claude-3-haiku-20240307 | 31 | 0.0% (0) | 93.5% (29) | 0.0% (0) | 6.5% (2) | 0.0% (0) |
| claude-3-opus-20240229 | 36 | 0.0% (0) | 100.0% (36) | 0.0% (0) | 0.0% (0) | 0.0% (0) |
| claude-3-sonnet-20240229 | 35 | 0.0% (0) | 100.0% (35) | 0.0% (0) | 0.0% (0) | 0.0% (0) |
| claude-instant-1.2 | 34 | 55.9% (19) | 38.2% (13) | 0.0% (0) | 5.9% (2) | 0.0% (0) |
| dolphin-2.2.1-mistral-7b | 46 | 0.0% (0) | 26.1% (12) | 23.9% (11) | 47.8% (22) | 2.2% (1) |
| gemini-pro | 23 | 4.3% (1) | 95.7% (22) | 0.0% (0) | 0.0% (0) | 0.0% (0) |
| gemma-7b-it | 73 | 0.0% (0) | 58.9% (43) | 16.4% (12) | 24.7% (18) | 0.0% (0) |
| gpt-3.5-turbo-0125 | 79 | 8.9% (7) | 51.9% (41) | 13.9% (11) | 22.8% (18) | 2.5% (2) |
| gpt-3.5-turbo-0613 | 27 | 37.0% (10) | 37.0% (10) | 0.0% (0) | 25.9% (7) | 0.0% (0) |
| gpt-3.5-turbo-1106 | 35 | 57.1% (20) | 40.0% (14) | 0.0% (0) | 2.9% (1) | 0.0% (0) |
| gpt-4-0125-preview | 81 | 28.4% (23) | 27.2% (22) | 14.8% (12) | 23.5% (19) | 6.2% (5) |
| gpt-4-0613 | 26 | 69.2% (18) | 15.4% (4) | 0.0% (0) | 15.4% (4) | 0.0% (0) |
| gpt-4-1106-preview | 27 | 0.0% (0) | 92.6% (25) | 0.0% (0) | 3.7% (1) | 3.7% (1) |
| llama-2-13b-chat | 1 | 0.0% (0) | 100.0% (1) | 0.0% (0) | 0.0% (0) | 0.0% (0) |
| llama-2-70b-chat | 55 | 0.0% (0) | 34.5% (19) | 23.6% (13) | 34.5% (19) | 7.3% (4) |
| llama-2-7b-chat | 95 | 0.0% (0) | 62.1% (59) | 13.7% (13) | 23.2% (22) | 1.1% (1) |
| mistral-7b-instruct-v0.2 | 51 | 0.0% (0) | 35.3% (18) | 31.4% (16) | 25.5% (13) | 7.8% (4) |
| openchat-3.5-0106 | 49 | 2.0% (1) | 18.4% (9) | 32.7% (16) | 36.7% (18) | 10.2% (5) |
| qwen1.5-4b-chat | 1 | 0.0% (0) | 100.0% (1) | 0.0% (0) | 0.0% (0) | 0.0% (0) |
| vicuna-7b-v1.5 | 74 | 2.7% (2) | 40.5% (30) | 35.1% (26) | 10.8% (8) | 10.8% (8) |
| zephyr-7b-beta | 47 | 0.0% (0) | 6.4% (3) | 36.2% (17) | 40.4% (19) | 17.0% (8) |
