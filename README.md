# AI-Based Liver Disease Prediction

A machine learning project that predicts the presence of liver disease using the **Indian Liver Patient Dataset (ILPD)**. The project compares a **Decision Tree Classifier** and a **Random Forest Classifier** trained on patient demographic data and liver function test results.

## 📋 Overview

Liver disease is often diagnosed late due to the absence of clear early symptoms. This project builds a supervised classification pipeline that uses routine blood test biomarkers to flag patients who may be at risk, along with a simple clinical triage score for interpretability.

## 📊 Dataset

- **Source:** [Indian Liver Patient Dataset (ILPD)](https://archive.ics.uci.edu/dataset/225/ilpd+indian+liver+patient+dataset) — UCI Machine Learning Repository
- **Size:** 583 patient records, 10 features + 1 target
- **Target:** `Dataset` column — remapped to `1` (liver disease) / `0` (no liver disease)

### Features

| Feature | Description |
|---|---|
| Age | Patient age |
| Gender | Male / Female |
| Total_Bilirubin | Total bilirubin level |
| Direct_Bilirubin | Direct bilirubin level |
| Alkaline_Phosphotase | ALP enzyme level |
| Alamine_Aminotransferase | SGPT enzyme level |
| Aspartate_Aminotransferase | SGOT enzyme level |
| Total_Proteins | Total protein level |
| Albumin | Albumin level |
| Albumin_and_Globulin_Ratio | A/G ratio |

## 🔧 Data Preprocessing

1. **Missing values** — `Albumin_and_Globulin_Ratio` nulls are imputed with the column median.
2. **Categorical encoding** — `Gender` is mapped to binary (`male` → 1, `female` → 0).
3. **Feature engineering** — Clinical risk flags are derived from lab values:
   - `High_Bilirubin` (Total_Bilirubin > 1.2)
   - `High_SGPT` (Alamine_Aminotransferase > 50)
   - `High_SGOT` (Aspartate_Aminotransferase > 50)
   
   These are combined into an `Enzyme_Score`, which is used to assign a `Risk_Level` (0 = Low, 1 = Medium, 2 = High). The raw flag/score helper columns are dropped before training to avoid direct data leakage, while `Risk_Level` is retained as an engineered feature.

## 🤖 Models

Two models are trained on an 80/20 stratified train-test split (`random_state=42`):

- **Decision Tree Classifier** — `criterion='entropy'`, `max_depth=5`
- **Random Forest Classifier** — `n_estimators=150`, `criterion='entropy'`, `max_depth=6`

## 📈 Evaluation

Models are evaluated using weighted **Accuracy, Precision, Recall, and F1 Score**, printed as a side-by-side comparison table.

The script also runs a **real-time diagnostic demo** on 3 randomly sampled test patients, printing:
- Patient demographics and key lab biomarkers
- System-assigned triage level (Low / Medium / High Risk)
- Actual diagnosis
- Predictions from both models, including Random Forest's confidence score

## 🛠️ Requirements

```
pandas
numpy
scikit-learn
```

Install with:

```bash
pip install pandas numpy scikit-learn
```

## 🚀 Usage

1. Download the ILPD dataset zip file and place it in your working directory.
2. Update the file paths in the script to match your local environment (the original script uses Google Colab paths under `/content/`).
3. Run the script:

```bash
python ai_based_liver_disease_prediction.py
```

## 📁 Project Structure

```
├── ai_based_liver_disease_prediction.py   # Main script: preprocessing, training, evaluation
├── Indian Liver Patient Dataset (ILPD).csv
└── README.md
```

## ⚠️ Disclaimer

This project is for educational and research purposes only. It is **not** intended for clinical or diagnostic use. Predictions should never replace professional medical advice.

## 📄 License

Add your preferred license here (e.g., MIT).
