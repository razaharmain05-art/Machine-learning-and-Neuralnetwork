MLNN Assignment: Diabetes Outcome Prediction

Name: Harmain Raza
Student ID: 25023333

This project predicts whether a patient is diabetic (Outcome 1) or not (Outcome 0) from eight health measurements, using Random Forest and XGBoost. The same task was coded with two genAI tools, ChatGPT and Claude, to compare them.

FILES
chatgpt_assignment.ipynb - notebook written with ChatGPT
CLAUDE_assignment.ipynb - notebook written with Claude
MLNN_assignment_data_2026A.xlsx - original dataset (never modified)

HOW TO RUN
1. Keep the dataset in the same folder as the notebooks.
2. Open a notebook and choose Run All (about 2 minutes each).

WHAT THE NOTEBOOKS DO
1. Cleaning: fixes target labels, units, quotes and decimal commas; sets placeholders, -999 and impossible values (such as ages of -25 and 500) to missing; removes 8 duplicates, leaving 768 rows.
2. EDA: class balance, glucose distribution and correlation heatmap.
3. Models: Random Forest and XGBoost on stratified 80/20 and 75/25 splits (seed 42), first with default settings, then tuned with 5-fold cross-validation on the training data only. Missing values are filled with training medians to avoid data leakage.
4. Evaluation: F1 for the diabetic class (main metric), recall, confusion matrices and training curves.

RESULTS
Default models overfitted (training F1 of 1.00, test F1 about 0.6). After tuning, test F1 rose to about 0.65 to 0.70, with XGBoost slightly ahead on the test sets. Glucose was the most important feature.

VERSIONS
Tested with scikit-learn 1.7.2 and xgboost 3.4.1. Results may differ slightly with other versions.
