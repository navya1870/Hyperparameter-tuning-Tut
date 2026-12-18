# Hyperparameter-tuning-Tut

This notebook explores how model settings affect Iris flower classification. It tries different neighbor counts for K-Nearest Neighbors (KNN) and compares grid search and randomized search for tuning a Support Vector Machine (SVM).

## What I Learned

- How changing the neighbor count in KNN or the kernel and `C` value in SVM can affect model accuracy.
- How `GridSearchCV` checks every combination in a parameter grid and `RandomizedSearchCV` samples a fixed number of combinations.
- How to compare settings using mean accuracy across five cross-validation folds.

**Tools used:** Python, Google Colab, pandas, NumPy, Matplotlib, Seaborn, and scikit-learn.

## Author
Navya
