# LLM Teams for Russian Multimodal ChGK Questions

This repository contains the code and data for a study *Reasoning Together: Designing and Evaluating MLLM Team Strategies for Multimodal Quiz Questions* by Anastasia Kotelnikova, Viktor Byzov, Maria Dolzhenkova, and Evgeny Kotelnikov. The study evaluates individual multimodal large language models and team-based strategies on Russian-language *What? Where? When?* questions that combine text and images.

## Repository contents

- `dataset/` contains metadata and researcher-created annotations for the 1,170 evaluation questions (`questions.json`) and the nine questions used during prompt development (`validation_questions.json`);
    - the latest version of the dataset is maintained separately at https://github.com/kotelnikov-ev/mchgk-dataset.
- `prompts/` contains the prompts used for individual answering, team   strategies, answer-equivalence grouping, and answer evaluation.
- `results/results.json` contains the released model outputs, normalized answer variants, and final evaluation labels used in the analysis.
- `dataset_statistics.ipynb` calculates dataset statistics and produces plots of the year, human success rate, image type, and topic distributions.
- `get_individual_answers.ipynb` queries six models independently through the OpenRouter API.
- `get_team_strategies.ipynb` runs Silent Team, Talkative Team, Silent Debate, and Talkative Debate configurations.
- `evaluate_model_answers.ipynb` evaluates individual model answers using deterministic matching followed by an LLM judge.
- `join_same_model_answers.ipynb` uses an LLM judge to group semantically equivalent individual answers.
- `majority_voting_and_adaptive_team.ipynb` constructs Majority Voting and Adaptive Team answers from previously generated outputs without making API calls.
- `results_analysis.ipynb` reproduces the tables, statistical tests, and figures reported in the Results and Discussion sections of the paper.
- `requirements.txt` lists the Python dependencies used by the notebooks.

## Notebook workflow

The notebooks can be used in the following order when regenerating model
outputs:

1. `get_individual_answers.ipynb`
1. `get_team_strategies.ipynb`
1. `evaluate_model_answers.ipynb`
1. `join_same_model_answers.ipynb`
1. `majority_voting_and_adaptive_team.ipynb`

`dataset_statistics.ipynb` is independent of the inference workflow.

`results_analysis.ipynb` reads the bundled `results/results.json` directly and can also be run independently.

Generated intermediate files are written to `model_answers/`, `team_answers/`, and `answer_evaluations/`; these directories are not part of the released snapshot. API notebooks checkpoint their output and resume from completed question IDs when rerun.

## Rights and data boundary

The repository does not contain source question text, official answers, source images, or other third-party materials that the authors are not entitled to redistribute. The dataset snapshot contains source links, metadata, and researcher-created annotations only.

## Citation

If you use this repository in your research, please cite the article:

> Kotelnikova, A., Byzov, V., Dolzhenkova, M., and Kotelnikov, E. (2026). *Reasoning Together: Designing and Evaluating MLLM Team Strategies for Multimodal Quiz Questions*.

## License

The source code in this repository is licensed under the MIT License.

The dataset included in the `dataset/` directory is distributed under the CC BY 4.0 license and is also available from the dedicated repository:
https://github.com/kotelnikov-ev/mchgk-dataset