# Edmonton Winter Parking Notice: A/B Test

A survey research project comparing two versions of a City of Edmonton–style winter parking /
snow-removal notice, to see which one people understand better and are more likely to follow.
It covers the whole research process: questionnaire design, survey logic, data cleaning,
analysis and a findings memo.

> The responses in this repo are **synthetic** (100 generated records). They show the method,
> not real public opinion.

## Results (synthetic data)

| Measure | Message A | Message B |
|---|---|---|
| Clarity of required action (1–5) | 3.09 | 3.24 |
| Intention to comply (1–5) | 2.72 | 2.95 |
| Correct comprehension | 75.9% | 85.7% |

Message B did better on all three measures. See `report/insights_memo_template.md` for the
recommendation and limitations.

## Structure

| Folder | Contents |
|---|---|
| `survey/` | `questionnaire.md` (questions and why each is asked), `message_A.md` / `message_B.md` (the two notices), `survey_logic.md` (randomisation, quality checks, skip logic) |
| `data/` | `responses_synthetic.csv` (raw responses), `data_dictionary.csv` (every column, its type and allowed values) |
| `notebooks/` | `01_cleaning.ipynb`: removes duplicates, checks missing values and 1–5 score ranges, saves `data/responses_cleaned.csv`. `02_analysis.ipynb`: summary statistics and charts by message version |
| `report/` | `insights_memo_template.md`: key findings, recommendation and limitations |

## Run it

```bash
pip install pandas matplotlib jupyter
cd notebooks
jupyter notebook
```

Run `01_cleaning.ipynb` first. It creates `data/responses_cleaned.csv`, which
`02_analysis.ipynb` reads. The cleaned file is git-ignored because it can be regenerated.

To use real data, program the survey in Qualtrics or Google Forms following
`survey/survey_logic.md`, export the responses with the same columns as the data dictionary,
and replace `responses_synthetic.csv`.

## License

MIT. See `LICENSE`.
