# NFL Sack Probability Model

**Author:** Harrison Pickett  
**Project Type:** Football analytics / predictive modeling  
**Primary Tools:** Python, pandas, scikit-learn, matplotlib  
**Modeling Goal:** Predict the probability that an NFL quarterback dropback results in a sack.

## Project Overview

This project builds a pre-play sack probability model using NFL play-by-play data from the 2021, 2022, and 2023 seasons. The goal is to estimate the likelihood that a quarterback dropback will result in a sack using only information that would be available before or at the start of the play.

The project was designed as a practical football data modeling exercise focused on data validation, leakage control, feature engineering, model evaluation, and clear football interpretation. Rather than treating the task as a pure accuracy competition, the notebook emphasizes whether the model can produce useful and explainable sack-risk probabilities.

## Problem Definition

The target variable is defined as:

> A sack is a regular-season quarterback dropback that ended in a sack.

The modeling population includes regular-season quarterback dropbacks and excludes kneels, spikes, and non-dropback plays. This framing keeps the model focused on plays where a sack was a possible outcome.

## Data Availability

The raw challenge data is not included in this repository because it was provided as part of a data modeling challenge. The notebook is designed to run locally when the original data files are placed in the project folder.

A rendered HTML version of the completed analysis is included so the full workflow, outputs, charts, and model results can be reviewed without rerunning the notebook.

## Modeling Approach

The project follows a structured modeling workflow:

1. Review the data dictionaries and identify usable fields.
2. Define the modeling population and target variable.
3. Perform exploratory data analysis on sack rates by situation, team, defense, and quarterback.
4. Remove post-play and outcome-derived fields to avoid target leakage.
5. Engineer football-specific features, including:
   - Down and distance indicators
   - Field position indicators
   - Score and time context
   - Shotgun and no-huddle indicators
   - Prior offense sack rate allowed
   - Prior defense sack rate generated
   - Prior quarterback sack rate
   - Prior-week snap count and advanced stat features
6. Train and compare a baseline model, logistic regression model, and Extra Trees model.
7. Evaluate model quality using probability-focused metrics and risk buckets.

## Models Tested

The notebook compares three models:

- **Baseline average sack rate:** Predicts the same sack probability for every play.
- **Logistic regression:** Provides a transparent benchmark and interpretable directional relationships.
- **Extra Trees classifier:** Captures nonlinear relationships and interactions between football context, team tendencies, and quarterback tendencies.

The Extra Trees model was selected as the final model because it produced the strongest overall performance on the 2023 test set.

## Evaluation

Because sacks are relatively rare, raw accuracy is not emphasized. The project uses metrics better suited for probability prediction and rare-event modeling:

- Log loss
- Brier score
- ROC AUC
- Precision-recall AUC
- Calibration curve
- Risk-decile evaluation

The final model was evaluated on the 2023 season after training on 2021–2022 data. This time-based split better simulates a realistic future-season prediction task.

## Key Result

The model was able to meaningfully separate low-risk and high-risk dropback situations. In the 2023 test set, the highest-risk decile had a sack rate substantially above the overall test-season average, while the lowest-risk decile had a much lower sack rate.

This suggests that while sacks are difficult to predict perfectly, pre-play context and historical team/QB tendencies can provide useful sack-risk stratification.

## Limitations

This model is intentionally built from play-by-play and supporting tabular data. It does not include several important football factors that would likely improve sack prediction, including:

- Pass-block win rate
- Pass-rush win rate
- Blitz indicators
- Coverage type
- Time to throw
- Route concept
- Receiver separation
- Detailed offensive line assignments
- In-game injury or substitution context

Because of those limitations, the model should be interpreted as a practical sack-risk model rather than a perfect predictor of sacks.

## Repository Files

- `Harrison_Pickett_Sack_Probability_Model.ipynb` — full Python notebook
- `Harrison_Pickett_Sack_Probability_Model.html` — rendered HTML report
- `Harrison_Pickett_Sack_Predictions_2023.csv` — 2023 test-set prediction output
- `requirements.txt` — Python package requirements
- `README_Run_Instructions.txt` — instructions for running the notebook locally if the raw data files are available

## How to Review This Project

The easiest way to review the completed project is to open:

`Harrison_Pickett_Sack_Probability_Model.html`

The HTML file contains the completed notebook, including written explanations, code, tables, charts, model evaluation, and final conclusions.

## Project Takeaway

This project demonstrates an end-to-end football analytics workflow: data validation, leakage-aware feature engineering, predictive modeling, probability evaluation, and clear interpretation of model results. The final model does not claim to perfectly predict sacks, but it does show that sack risk can be meaningfully modeled and explained using structured football data.