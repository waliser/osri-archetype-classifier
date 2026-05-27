# OSRI Personality Archetype Explorer

Personal exploratory notebook project using OSRI survey data to study which traits and questionnaire items best describe a user-defined preferred female personality archetype.

This is not formal psychometric research, not a validated personality assessment, and not something that should be treated as 100% true. The notebook is an exploratory prototype built around personal criteria and the limits of the dataset.

## Project goal

The goal of this notebook is to:
- reduce many OSRI questionnaire items into a smaller set of interpretable latent traits
- define a preferred archetype using manual thresholds on those traits
- inspect which original survey items are most associated with that archetype

The main question is not "what is the objective truth?" but "if I define a personality archetype this way, what patterns in the dataset best map to it?"

## Method

The notebook follows this workflow:
- load the OSRI dataset
- filter to female respondents (the target population for the archetype analysis)
- exclude the duplicate item flagged in the dataset codebook
- run factor analysis to compress the questionnaire into latent traits
- interpret those factors manually
- define a personal archetype with threshold rules on those factors
- train a random forest on the raw items to predict that label
- inspect feature importances to see which questions drive the classification

## Important caveat

The `match` label is manually defined by me. That means the model is mostly learning to reconstruct my own filter logic from the raw questionnaire items. It is not discovering a universally valid psychological category.

## What this project is

- A personal data exploration project
- A notebook for experimenting with factor analysis and interpretable modeling
- A way to turn subjective preferences into something measurable enough to inspect

## What this project is not

- Formal psychometric research
- A scientifically validated personality model
- Proof that the factors or thresholds are objectively correct
- A real-world matching or prediction system
- Something that should be read as 100% true

## Limitations

- The archetype label is subjective and hand-defined.
- Factor interpretation depends on judgment, not just math.
- Thresholds were manually calibrated.
- The dataset may not represent real-world populations well.
- The notebook does not validate outcomes through real-life follow-up.
- The random forest is useful for interpretation, but it does not turn the project into a validated model.

## Dataset

**Source:** [Kaggle — Open Sex Role Inventory](https://www.kaggle.com/datasets/mathurinache/open-sex-role-inventory)

Download the dataset from Kaggle and place `data.csv` inside a folder named `OSRI44_dev_data/` in the same directory as the notebook. The notebook expects this exact path: `OSRI44_dev_data/data.csv`.

The dataset contains 44 OSRI behavioral items plus metadata. A codebook is available in `OSRI44_dev_data/codebook.txt`.

## Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
plotly
factor_analyzer
```

Install with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn plotly factor_analyzer
```

## Files

- `osri_classifier_clean.ipynb` — main notebook
- `OSRI44_dev_data/data.csv` — dataset (download separately, see above)
- `OSRI44_dev_data/codebook.txt` — item descriptions
- `DATA_SOURCE` — dataset download link
