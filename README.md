# NEXUS --- AI-Based Phishing URL Detection System

NEXUS is an academic capstone project that uses machine learning and
deep learning to classify URLs as **Legitimate** or **Phishing**. It
combines structured URL/website features, character-level URL analysis,
model evaluation, explainable AI, and an interactive Gradio dashboard.

> **Project type:** Research prototype / academic capstone\
> **Institution:** K.R. Mangalam University\
> **Programme:** B.Tech --- Computer Science and Engineering (AI/ML)\
> **Academic year:** 2026--2027

## Team

  Student          Roll number
  ---------------- -------------
  Aditya Kamboj    2301730009
  
  Tarun Sehrawat   2301730033
  
  Darshdeep Singh  2301730018
  
## Problem Statement

Phishing attacks use very deceptive URLs and websites to imitate trusted
services and trick people into revealing sensitive information. NEXUS
explores how URL characteristics and machine-learning models can help
identify suspicious URLs before a user visits them.

The task is a binary classification problem:

-   `0` --- Legitimate URL
-   `1` --- Phishing URL

## Project Features

-   Dataset inspection, cleaning, and preprocessing.
-   URL-level deduplication and removal of constant features.
-   ANOVA-based feature selection using `SelectKBest`.
-   Comparison of six classical machine-learning algorithms.
-   Experiments with ANN, CNN, and bidirectional LSTM models.
-   A separate character TF-IDF model for classifying newly entered URL
    strings.
-   Model evaluation using accuracy, precision, recall, F1 score, and
    ROC-AUC.
-   Explainable AI analysis using SHAP.
-   Interactive Gradio dashboard with overview, live scanner, threat
    analytics, model intelligence, dataset, and system views.
-   Additional domain-held-out evaluation to examine generalization
    across hostnames.

## Dataset

The notebook uses `dataset_phishing.csv`.

  Property                                            Reported value
  ------------------------------ -----------------------------------
  Original dataset                          11,430 rows × 89 columns
  Original class distribution      5,715 legitimate / 5,715 phishing
  Missing values                                                   0
  Cleaned records                                             11,429
  Numeric predictor features                                      81
  Main train/test split                                9,143 / 2,286
  Selected structured features                                    25

The raw URL field is used by the URL-text pipeline and is excluded from
the structured-feature matrix. The main structured-data experiment uses
a stratified 80:20 train-test split.

**Dataset note:** The dataset itself is not included in this repository
unless it is added separately. Make sure you have permission to
redistribute it before committing it to GitHub.

## Models Evaluated

### Classical machine learning

1.  Logistic Regression
2.  Random Forest
3.  Support Vector Machine (SVM)
4.  K-Nearest Neighbors (KNN)
5.  Gaussian Naive Bayes
6.  XGBoost

### Deep learning

1.  Artificial Neural Network (ANN)
2.  Convolutional Neural Network (CNN)
3.  Bidirectional LSTM

### Direct URL scanner

The dashboard's raw-URL scanner uses:

-   `TfidfVectorizer` with character n-grams (3--5).
-   A maximum of 100,000 TF-IDF features.
-   Class-balanced Logistic Regression.

This separate pipeline can accept a URL string directly, without
requiring the structured website features.

## Reported Results

The following values are transcribed from the project's final
model-comparison table. They are held-out test results for the
configurations shown in the report.

  Model                   Accuracy   Precision   Recall     F1 score      ROC-AUC
  --------------------- ---------- ----------- -------- ------------ ------------
  KNN                       0.9563      0.9579   0.9545   **0.9562**       0.9843
  Random Forest             0.9554      0.9514   0.9598       0.9556   **0.9918**
  SVM                       0.9545      0.9521   0.9571       0.9546       0.9886
  ANN                       0.9523      0.9559   0.9484       0.9521       0.9892
  XGBoost                   0.9444      0.9417   0.9475       0.9446       0.9870
  Logistic Regression       0.9239      0.9195   0.9291       0.9243       0.9766
  CNN                       0.9143      0.9114   0.9178       0.9146       0.9666
  LSTM                      0.8565      0.8399   0.8810       0.8599       0.9401

**How to interpret the results:**

-   KNN has the highest displayed held-out test F1 score: **0.9562**.
-   Random Forest was selected as the preferred classical model based on
    its best cross-validation F1 score of approximately **0.9634**.
-   The separate raw-URL TF-IDF classifier reported **92.04% accuracy**
    on its own stratified hold-out split.
-   A separate domain-held-out Random Forest experiment reported
    **95.52% accuracy** and **0.9517 F1**.

These figures come from different experiments and evaluation setups;
they should not be treated as one directly comparable test.

## Explainable AI

The project uses **SHAP TreeExplainer** to examine how selected features
influence tree-model predictions. Features highlighted in the report
include `google_index`, `page_rank`, `nb_hyperlinks`, `nb_www`,
`phish_hints`, and `domain_age`.

SHAP explanations describe model behavior on the evaluated data. They do
not establish that a feature causes a URL to be malicious.

## Technology Stack

-   **Language:** Python
-   **Development environment:** Google Colab
-   **Data processing:** pandas, NumPy
-   **Machine learning:** scikit-learn, XGBoost
-   **Deep learning:** TensorFlow / Keras
-   **Explainable AI:** SHAP
-   **Visualization:** Plotly
-   **Interactive interface:** Gradio
-   **Model export:** joblib

## Running the Notebook

The project workflow is documented and implemented in the Google Colab
notebook.

1.  Clone or download this repository.
2.  Open the notebook in Google Colab.
3.  Upload `dataset_phishing.csv` when the notebook requests the
    dataset, or place it at the path expected by the notebook.
4.  Run the notebook cells in order, beginning with imports and dataset
    loading.
5.  Continue through preprocessing, feature selection, model training,
    evaluation, SHAP analysis, and dashboard launch.
6.  When the Gradio interface cell runs, use the generated demo link to
    open the dashboard.

Install the main libraries in a Colab cell if they are not already
available:

``` python
!pip install -q pandas numpy scikit-learn xgboost tensorflow shap plotly gradio joblib
```

The exact notebook cells and file paths in your repository should be
treated as the source of truth for execution.

## Model Files

The notebook records exporting two model artifacts with joblib:

-   `phishing_url_model.pkl` --- raw-URL text classifier.
-   `phishing_structured_model.pkl` --- structured-feature classifier.

These artifacts were generated by the notebook but were not included
with the report supplied for this README. Generate them by running the
relevant notebook cells, or add the files to the repository if you have
them and intend to distribute them.

## Repository Contents

A suggested GitHub layout is:

``` text
NEXUS/
├── README.md
├── capstone project.ipynb
├── dataset_phishing.csv              # include only if redistribution is permitted
├── phishing_url_model.pkl            # generated by notebook
├── phishing_structured_model.pkl     # generated by notebook
└── report/
    └── NEXUS_Capstone_Report.pdf     # optional project report
```

This is a suggested layout, not a claim about the files currently
present in the repository. Adjust the names and folders to match your
actual GitHub project.

## Limitations and Responsible Use

-   This is an academic research prototype, not a production
    browser-protection service.
-   The direct URL scanner does not crawl the live webpage, inspect
    JavaScript, verify SSL certificates in real time, or query live
    threat-intelligence feeds.
-   Model probabilities are estimates, not guarantees that a website is
    safe or malicious.
-   Dataset age and collection procedure have not been independently
    validated in the project report.
-   Domain-held-out evaluation is useful, but it does not replace
    chronological testing on newly emerging URLs or independent external
    validation.
-   Do not use the system as the only basis for security decisions.
    Avoid opening suspicious links to test them.

## Future Improvements

-   Evaluate with independent, recently collected phishing and
    legitimate URLs.
-   Add URL normalization and safe domain-reputation checks.
-   Investigate optional live-content analysis in an isolated
    environment.
-   Measure inference latency, throughput, and probability calibration.
-   Add drift monitoring, scheduled retraining, audit logs, and
    authenticated deployment.
-   Tune decision thresholds based on the cost of false positives and
    false negatives.

## Acknowledgements

We acknowledge K.R. Mangalam University and the open-source Python
ecosystem, including scikit-learn, XGBoost, TensorFlow/Keras, SHAP,
Plotly, and Gradio.

------------------------------------------------------------------------

**NEXUS --- AI-Based Phishing URL Detection System**\
*Capstone Project \| B.Tech CSE (AI/ML) \| K.R. Mangalam University \|
2026--2027*
