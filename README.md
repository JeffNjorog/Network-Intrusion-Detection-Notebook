# Intrusion Detection in Embedded System Network Traffic

A Jupyter Notebook that uses simple scikit-learn models to classify embedded-system network traffic as **normal** or an **attack**.

## Dataset
- **File:** `embedded_system_network_security_dataset.csv` (Kaggle)
- **Size:** 1,000 rows, 18 columns
- **Target:** `label` (assumed `0` = normal, `1` = attack; confirm with the dataset source)
- **Class balance:** about 90% normal and 10% attack (100 attacks), so F1 on the attack class is the main metric
- **Features:** packet size, inter-arrival time, source and destination ports, packet count per 5 s, spectral entropy, frequency band energy, and one-hot encoded protocol, IP and TCP flag columns

## What the Notebook Covers
1. Loading and inspecting the data
2. Cleaning: missing values, duplicates, constant columns, outliers
3. Exploratory data analysis: class balance, feature distributions by class, correlations
4. Preparing features (one-hot encoding `dst_port`, scaling inside pipelines) and a stratified train/test split
5. A majority-class baseline
6. Comparing models with 5-fold cross-validation: Logistic Regression, KNN, Decision Tree, Random Forest and Gradient Boosting
7. Evaluating the best model (classification report, confusion matrix, ROC curve)
8. Hyperparameter tuning of Random Forest with `GridSearchCV`

## Key Findings
- Always predicting "normal" gives about 0.90 accuracy but detects no attacks, so accuracy alone is misleading.
- Logistic Regression performed best (test F1 of about 0.28). It caught about 70% of attacks, but only about 18% of its alerts were real attacks.
- The tuned Random Forest reached a test F1 of about 0.20 and did not beat Logistic Regression.
- With only 1,000 rows and 100 attacks, and features that separate the classes poorly, the model is not ready for real-world use.

## Requirements
- Python 3.x
- numpy, pandas, matplotlib, seaborn, scikit-learn, joblib

```
pip install numpy pandas matplotlib seaborn scikit-learn joblib
```

## How to Run
1. Clone the repository:
   ```
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. Place `embedded_system_network_security_dataset.csv` in the project folder.
3. The notebook was written for Google Colab and mounts Google Drive to load the data. To run it locally, remove the `drive.mount` cell and change the `pd.read_csv` path to `"embedded_system_network_security_dataset.csv"`.
4. Open `intrusion_detection.ipynb` in Jupyter or Colab and run all cells.

## Author
Geofrey Njoroge Kariuki
