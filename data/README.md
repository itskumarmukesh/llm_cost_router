## 1. What this is
RouterBench is a public dataset of benchmark prompts together with answers from 11 different LLMs, built for developing and testing LLM routers. For every prompt it records each model's response, the estimated cost of that response, and a score saying whether the answer was correct. This project uses only the 0-shot version (prompts without worked examples), because real users send plain questions.

## 2. Where it came from
- Published by: Martian (Hugging Face account: withmartian)
- Dataset page: https://huggingface.co/datasets/withmartian/routerbench
- DOI: 10.57967/hf/1996
- Paper: Hu et al., "RouterBench: A Benchmark for Multi-LLM Routing System", 2024, arXiv:2403.12031
- Code repository (separate from the data): https://github.com/withmartian/routerbench
- File used: routerbench_0shot.pkl

## 3. License and terms
- The Hugging Face dataset page states no license, and its Files tab has no LICENSE file.
- The GitHub code repository is MIT-licensed. I am not assuming that license also covers the data.
- Prompts come from public benchmarks (MMLU, GSM8K, MT-Bench, MBPP, HellaSwag, Winogrande and others), each with its own terms. Not audited individually.
- Responses were produced by 11 LLMs, some commercial; providers' terms may apply to those outputs.
- How this project handles it: educational, non-commercial research and portfolio use only; the raw file is not redistributed (excluded from Git, download instructions below); the paper is cited.
- Last checked: 24-10-2026. Paper checked for a data license but not realated to it found.

## 4. Known limitations
- The models are older, so quality and prices are not today's. Use this data to study routing behaviour, not to predict current costs.
- Costs are estimates based on the dataset authors' API pricing.
- Prompts come from public benchmarks, not real user traffic, so a router that works here may behave differently on real queries.
- Models may have seen some benchmark questions during training (contamination).
- English only.
- Scores come from the dataset authors' pipeline and are not re-verified here.

## 5. How this project uses and changes the data
- The raw file stays untouched in data/raw/.
- Cleaned versions are written to data/processed/ (ignored by Git).
- Cleaning is done in notebooks so every step can be repeated.

## 4. What one row means
One row = one benchmark prompt, with every model's result on it.
- sample_id is unique. 16 prompt texts appear twice (32 rows): 14 pairs inside one source and 2 pairs across MMLU subjects (clinical-knowledge and college-medicine). Handling: keep the first copy and drop the later one (16 rows) before splitting, so the same question cannot land in both train and test. Only exact matches are detected; near-duplicates are not.
- The 86 sources are 57 MMLU subjects plus 29 others. MT-Bench appears as three sources: mtbench, mtbench-math and mtbench-reference. About 15 sources look Chinese-language by name; chinese-remainder-theorem is a maths topic, not Chinese-language text.

## 5. Validation findings
Checked in notebooks/01_data_validation.ipynb.
- Size: 36,497 rows x 37 columns, 86 distinct sources (eval_name).
- sample_id is unique. 16 prompt texts appear more than once.
- No missing values, and no empty prompts or empty model responses.
- The 11 score columns are stored as generic objects but contain only numbers between 0.0 and 1.0 (converted to numeric in processed data).
- All 11 cost columns are above zero (smallest value about 0.0000038).
- Prompt length: 32 to 5,024 characters, median 727.
- The source mix is very uneven: hellaswag (10,042 rows) and grade-school-math (7,450 rows) are about 48% of all rows. MMLU is split into many mmlu-<subject> sources.
- The file is sorted by source, so it must never be split by row position.
- Prompts are stored as the text of a Python list: 27,420 have one part, 9,077 have two (an instruction followed by the question). Some sources (for example MMLU) repeat a benchmark-specific instruction inside the text, so the wording can reveal which benchmark a prompt came from. Handling: parts are joined with a line break into prompt_text; the effect of template wording is tested in the modelling steps.
- MT-Bench is only 80 prompts in total (three sources), too few for firm conclusions on its own.
- test-match (3 rows) is a tiny sanity-check source, not a realistic task, and is removed.
- - Removed test-match (3 rows) and 16 duplicate prompts (first copy kept): 36,497 -> 36,478 rows.
- Added family (grouping of the 86 sources) and prompt_text (list parts joined into one string); converted score columns to numbers; renamed columns to score__<model> and cost__<model>; dropped the response and oracle columns.
- Saved as data/processed/routerbench_clean.parquet (ignored by Git).
- grade-school-math prompts (7,450 rows) begin with a shared task description and include worked example questions before the real question. Every row in this source therefore shares a long identical opening, which makes the source easy to recognise and the prompts long.
- mtbench prompts are two-turn conversations (the second turn refers to "your previous response"); joining the turns into one text is a simplification.
- abstract2title, consensus_summary and mtbench are open-ended tasks with no single correct answer, so how their scores were produced is unclear.