# Badminton Match Outcome Prediction

> **Work in progress:** This repository documents my current progress on an end-to-end machine learning project. The project is not yet complete; I am publishing it to show my approach to data cleaning, leakage-safe feature engineering, exploratory analysis, modelling, validation and tuning.

## Project overview

This project aims to predict whether **Player 1 wins a men's singles badminton match** using information available **before the match begins**.

The main question I am investigating is:

> **Do historical player-performance features improve match-outcome prediction beyond using rankings alone?**

The project uses badminton match data together with historical BWF ranking data. Particular attention is given to avoiding **data leakage**, since rankings and player-history features must reflect only information that would have been known before each match.

## Current progress

| Notebook | Status | What it covers |
|---|---|---|
| `01_data_cleaning_and_merging.ipynb` | Complete | Data inspection, cleaning, reshaping historical rankings, time-safe ranking merge and ranking features |
| `02_historical_features_and_split.ipynb` | Complete | Historical player features, leakage checks and chronological train/test split |
| `03_eda.ipynb` | Complete | Hypothesis-driven EDA using training data only |
| `04_preprocessing_and_modelling.ipynb` | Complete | Preprocessing pipelines, baseline models and initial model comparison |
| `05_model_eval_and_tuning.ipynb` | In progress | Model-family comparison, time-aware cross-validation, bias/variance analysis and hyperparameter tuning |
| `06_interpretation_and_error_analysis.ipynb` | Planned | Model interpretation, error analysis and robustness checks |

## Data preparation

The raw match dataset contains **3,761 men's singles matches** before cleaning.

The workflow currently includes:

- removing retired/incomplete matches;
- creating a binary target, `team_one_win`;
- standardising player names for matching;
- reshaping historical BWF ranking data;
- attaching each player's **latest available ranking before the match date**;
- ensuring ranking dates are never later than match dates;
- excluding post-match information such as scores from model inputs.

Player names and IDs are used to construct historical features and inspect errors, but are not used directly as modelling features to reduce the risk of player memorisation.

## Feature engineering

Current pre-match features include:

### Ranking features
- Player 1 ranking
- Player 2 ranking
- Ranking difference
- Indicator for whether Player 1 is better ranked

### Historical performance features
- Previous matches played by each player
- Previous overall win rate for each player
- Difference in overall win rate
- Difference in prior match experience

### Match-context features
- Tournament type
- Round
- Country
- Player nationalities

Historical features are calculated using **only matches from earlier dates**. Matches occurring on the same date do not contribute to one another's historical features because their exact ordering is unknown.

## Exploratory data analysis

EDA is performed only on the development/training period.

Current hypotheses investigated include:

1. **The better-ranked player is more likely to win.**
   - When Player 1 is better ranked, Player 1 wins about **69%** of matches in the development data.
   - When Player 1 is not better ranked, Player 1 wins about **34%** of matches.

2. **A higher historical win-rate advantage is associated with a higher probability of winning.**

3. **Greater prior match experience is associated with a higher probability of winning.**

4. **Home-country advantage may affect match outcomes.**

These are observational relationships and are not treated as causal findings.

## Modelling approach

The project currently compares:

- `DummyClassifier`
- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

Preprocessing is implemented with scikit-learn `Pipeline` and `ColumnTransformer`.

Numerical features use:
- median imputation;
- standard scaling.

Categorical features use:
- most-frequent imputation;
- one-hot encoding with unseen categories ignored.

All preprocessing is fitted on training data only.

## Validation strategy

Because the data is time-ordered, I avoid using random train/test splits as the primary validation approach.

Current evaluation uses:

- chronological train/validation splits;
- expanding-window, time-aware cross-validation;
- an untouched final test period reserved for later evaluation.

Metrics include:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrix

## Results so far

These results are **intermediate validation results**, not final test-set performance.

With ranking + historical features:

| Model | Validation Accuracy | ROC-AUC |
|---|---:|---:|
| Logistic Regression | **0.680** | **0.725** |
| Gradient Boosting | 0.659 | 0.708 |
| Random Forest | 0.629 | 0.672 |
| Decision Tree | 0.549 | 0.549 |

Adding categorical context improved some models. In the initial chronological validation split:

- **Gradient Boosting** achieved the highest validation accuracy at about **0.689**.
- **Logistic Regression** achieved the highest ROC-AUC at about **0.731**.

Time-aware cross-validation suggested that Logistic Regression generalised more consistently than the untuned tree-based models. Decision Tree and Random Forest showed substantial train-validation gaps, indicating overfitting.

After limited hyperparameter tuning, the strongest current tuned result is:

- **Gradient Boosting + ranking + historical + categorical features**
- Mean time-aware CV ROC-AUC: **0.737**
- Mean time-aware CV accuracy: **0.684**

These figures may change as the project is completed.

## Tools

- Python
- pandas
- NumPy
- scikit-learn
- Matplotlib
- Jupyter Notebook

## Repository structure

```text
badminton-match-prediction/
├── README.md
├── requirements.txt
├── .gitignore
└── notebooks/
    ├── 01_data_cleaning_and_merging.ipynb
    ├── 02_historical_features_and_split.ipynb
    ├── 03_eda.ipynb
    ├── 04_preprocessing_and_modelling.ipynb
    ├── 05_model_eval_and_tuning.ipynb
    └── 06_interpretation_and_error_analysis.ipynb
```

The datasets are intentionally not included in this repository at this stage.

## Next steps

- Complete probability-threshold analysis
- Complete model interpretation
- Perform detailed error and subgroup analysis
- Run robustness checks
- Evaluate the selected model once on the untouched final test period
- Refactor repeated code where useful
- Add final visualisations and conclusions

## Limitations

Current limitations include:

- rankings may occasionally be stale;
- historical features are limited by the available match-history coverage;
- players with little recorded history have less reliable historical features;
- exact ordering of matches played on the same date is unavailable;
- injuries, playing style and other potentially relevant pre-match information are not included;
- current reported results are development/validation results rather than final test results.

## Project status

This repository is being published while development is ongoing. I am using it to document both the **results** and the **reasoning/process** behind the project, including leakage prevention, time-aware validation and model-selection decisions.
