# Academic Stress and ChatGPT Adoption in Higher Education

**A hybrid PLS-SEM and machine learning study using an extended Technology Acceptance Model (TAM) moderated by Trust**

B.Sc. Final Year Design Project (FYDP), Department of Computer Science and Engineering, Daffodil International University, Dhaka, Bangladesh (December 2026).

> **Status:** the thesis is complete. A journal manuscript based on it is **in preparation and has not been submitted**. It is not a published or accepted paper and should not be cited as one.

## Authors and supervision

| Role | Name |
|---|---|
| Author | Mehedi Islam Miazi Sami |
| Author | Mohammad Abiduzzaman Khan Mugdho |
| Supervisor | Muhammed Masum Bakaul, Senior Lecturer, Dept. of CSE, DIU |
| Co-supervisor | Dr. Sheak Rashed Haider Noori, Professor, Dept. of CSE, DIU |

## Summary

Few studies of ChatGPT adoption look at academic stress and trust together. This study:

- adds **Academic Stress** as a direct predictor of Behavioral Intention, and
- treats **Trust as a moderator** of the belief-to-intention paths, rather than as a direct predictor.

**Data:** 553 respondents (bachelor, master and PhD students, and university teachers) from six disciplines in Bangladesh, collected with a structured questionnaire (28 Likert items, 6 constructs).

**Analysis pipeline**
1. PLS-SEM in SmartPLS 4: reliability, validity, path coefficients, effect sizes, moderation, PLSpredict.
2. Regression, ANN and DNN with SHAP explainability (scikit-learn, nested cross-validation, fixed 442 / 111 train-test split).
3. Classification algorithms for Behavioral Intention and Actual Use.
4. Comparison of SEM path rankings with SHAP importance.

**Main findings** (details in the report)
- Cronbach's alpha 0.817 to 0.901 for all six constructs; AVE above 0.62 for every construct.
- Perceived Ease of Use, Perceived Usefulness and Academic Stress each significantly predict Behavioral Intention, which strongly predicts Actual Use.
- Trust moderates the effects of Academic Stress and Perceived Usefulness on Behavioral Intention, but not Perceived Ease of Use. Seven of eight hypotheses are supported.
- Adding Trust raises the variance explained in Behavioral Intention by 4.3 percentage points. The final model explains 33.1% of the variance in Behavioral Intention and 47.9% in Actual Use.
- SHAP analysis on the DNN ranks Perceived Usefulness and Academic Stress as the strongest predictors.
- Classification test accuracy is 75.7% for Behavioral Intention and 82.0% for Actual Use, against majority-class baselines of 52.3% and 51.4%.

## Repository layout

```
docs/          Project report (PDF) and defence slides
notebooks/     ml_analysis_pipeline.ipynb  - audit, cleaning, statistics, regression, ANN, DNN+SHAP, classification
data/          Cleaned survey data, SmartPLS input, item mapping, cleaning log, demographic profile
  cleaning-audit/   Duplicate and excluded-record audit files
  raw/              Raw survey export (before cleaning)
instrument/    Constructs and measurement items
results/       SmartPLS 4 outputs
  smartpls-with-moderator/      Model with Trust as moderator
  smartpls-without-moderator/   Baseline model without the moderator
figures/       Images used in the report
  report_images/
```

## Constructs

| Code | Construct | Items |
|---|---|---|
| PEOU | Perceived Ease of Use | 6 |
| PU | Perceived Usefulness | 5 |
| AS | Academic Stress | 5 |
| TR | Trust (moderator) | 4 |
| BI | Behavioral Intention | 5 |
| AU | Actual Use | 3 |

Item wording is in `data/item_mapping.csv`.

## Reproducing the analysis

The notebook was written for **Google Colab** and reads from a Google Drive path. To run it:

1. Upload `data/cleaned_master_dataset.csv` to your own Drive folder.
2. Change the input path at the top of each phase in the notebook.
3. Run the phases in order. The train/test split is created once and reused by later phases.

```bash
pip install -r requirements.txt
```

The PLS-SEM results were produced in **SmartPLS 4** and are provided as exported spreadsheets; `data/smartpls_dataset.csv` is the input file.

## Data and privacy

- Responses are anonymous: no names or email addresses were collected.
- The survey export includes a submission timestamp column. Please do not try to identify respondents.
- The cleaned and raw data files are shared for academic reference.

## Citation

If you use this work, please cite it using `CITATION.cff`. Do not cite the manuscript draft as a publication.

## License

Code is released under the MIT License (see `LICENSE`). The report, slides and data are shared for academic reference; please contact the authors before reuse.
