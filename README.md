# 🧬 Breast Cancer Classification using ANN and Taguchi Method

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange?logo=tensorflow)
![Scikit--Learn](https://img.shields.io/badge/Scikit--Learn-ML-F7931E?logo=scikitlearn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Status](https://img.shields.io/badge/Project-Academic-success)

## 📌 Project Overview

This academic Machine Learning project focuses on the classification of breast tumors using the **Wisconsin Diagnostic Breast Cancer (WDBC)** dataset.

The main objective is to develop and evaluate an Artificial Neural Network (ANN) capable of classifying breast tumors into two categories:

- **Benign (B):** Non-cancerous tumor.
- **Malignant (M):** Cancerous tumor.

The project investigates the impact of hyperparameter optimization by comparing three approaches:

1. **Baseline ANN:** A reference Artificial Neural Network.
2. **Random Search:** Randomized hyperparameter optimization.
3. **Taguchi Method:** Experimental design approach for systematic hyperparameter optimization.

> ⚠️ **Disclaimer:** This project is intended for educational and research purposes only. It is not a medical diagnostic tool and must not be used for clinical decision-making.

---

## 🏗️ Machine Learning Pipeline

The project follows a structured Machine Learning workflow inspired by CRISP-DM and adapted through the ARES framework.

![Machine Learning Pipeline](Pipeline%20ML.PNG)

### Main Workflow

1. Data collection and verification.
2. Exploratory Data Analysis (EDA).
3. Data preprocessing and feature standardization.
4. Stratified train/validation/test splitting.
5. ANN model development.
6. Hyperparameter optimization.
7. Model evaluation and comparison.
8. Statistical robustness analysis.

---

## 🎯 Project Objectives

- Explore and understand the WDBC dataset.
- Perform data quality checks and exploratory analysis.
- Build a reproducible Artificial Neural Network.
- Apply appropriate preprocessing techniques.
- Compare baseline, Random Search, and Taguchi optimization.
- Evaluate models using classification metrics.
- Analyze model robustness and experimental variability.
- Reduce false negatives in malignant tumor classification.

---

## 📊 Dataset Description

The project uses the **Wisconsin Diagnostic Breast Cancer (WDBC)** dataset from the UCI Machine Learning Repository.

| Attribute | Description |
|---|---|
| Total observations | 569 |
| Numerical features | 30 |
| Benign cases | 357 |
| Malignant cases | 212 |
| Classification type | Binary classification |
| Target variable | Diagnosis (B / M) |

The dataset contains numerical features extracted from digitized images of fine needle aspirates (FNA) of breast masses.

The features describe characteristics of cell nuclei, including:

- Radius
- Texture
- Perimeter
- Area
- Smoothness
- Compactness
- Concavity
- Concave points
- Symmetry
- Fractal dimension

Each characteristic is represented through mean, standard error, and worst-value measurements.

---

## 🔬 Methodology: ARES Framework

ARES is a pedagogical framework designed for this project, inspired by the established CRISP-DM methodology.

| Phase | Description |
|---|---|
| **A — Analysis** | Dataset verification, data exploration, distributions, correlations and class analysis. |
| **R — Reasoned Splitting** | Stratified train/validation/test division (70% / 15% / 15%). |
| **E — Reproducible Training** | Data standardization, ANN development, early stopping and hyperparameter optimization. |
| **S — Selection and Evaluation** | Model selection, repeated cross-validation, independent test evaluation and statistical analysis. |

### Data Preprocessing

- Dataset integrity verification.
- Diagnosis encoding.
- Stratified data splitting.
- Feature standardization using training data only.
- Prevention of data leakage.
- Reproducible random seeds.

### Data Splitting

| Dataset | Percentage |
|---|---:|
| Training | 70% |
| Validation | 15% |
| Testing | 15% |

The independent test set is reserved for final evaluation and is not used for model selection or hyperparameter tuning.

---

## 🧠 Models and Optimization Strategies

### 1. Baseline ANN

A reference Artificial Neural Network is implemented using TensorFlow and Keras.

It serves as the benchmark for evaluating the optimization strategies.

### 2. Random Search

Random Search explores different hyperparameter configurations through randomized sampling.

It aims to identify promising ANN configurations without exhaustively evaluating every possible combination.

### 3. Taguchi Method

The Taguchi method uses Design of Experiments (DOE) principles to investigate the influence of hyperparameters on model performance.

The project explores:

- L9 orthogonal array.
- L27 complementary experimental design.
- Hyperparameter combinations.
- Performance comparison.
- Experimental variability.

The objective is to evaluate whether structured experimental design can provide competitive ANN configurations.

---

## 📈 Evaluation Metrics

The models are evaluated using several classification metrics:

| Metric | Purpose |
|---|---|
| Accuracy | Overall classification correctness. |
| Precision | Reliability of positive predictions. |
| Recall | Ability to detect malignant cases. |
| F1-Score | Balance between precision and recall. |
| ROC-AUC | Discrimination between the two classes. |
| Confusion Matrix | Analysis of correct and incorrect predictions. |

### Medical Classification Considerations

In breast cancer classification, detecting malignant cases is particularly important.

Therefore, the project pays special attention to:

- False Negatives (FN).
- Malignant class recall.
- Precision/Recall trade-offs.
- Decision threshold selection.
- Probability calibration.
- Brier score.
- Permutation feature importance.

A target recall of 95% is explored through validation-based threshold selection. This is an experimental objective, not a clinical guarantee.

---

## 📊 Experimental Results

The executed notebook includes:

- Classification reports.
- Confusion matrices.
- ROC curves.
- Model comparison.
- Cross-validation results.
- Stability analysis.
- Calibration analysis.
- Feature importance analysis.

### Baseline ANN — Reference Result

On the test evaluation using random seed 42, the baseline configuration achieved:

| Metric | Result |
|---|---:|
| Accuracy | **97.67%** |
| Malignant cases detected | **31 / 32** |

These results describe one experimental configuration and one random seed. They do not establish clinical reliability or prove that the baseline is superior to the optimized models.

For complete comparisons, refer to the executed Jupyter notebook.

---

## 🛠️ Technologies and Tools

| Technology | Usage |
|---|---|
| Python | Main programming language |
| TensorFlow / Keras | Artificial Neural Networks |
| NumPy | Numerical computations |
| Pandas | Data manipulation |
| Scikit-learn | Preprocessing and evaluation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical analysis |
| Jupyter Notebook | Development and experimentation |

---

## 📁 Project Structure

```text
Wisconsin-Breast-Cancer-ML/
│
├── Breast_Cancer_ANN_Taguchi_Project_FINAL.ipynb
│
├── Breast_Cancer_ANN_Taguchi_Project_FINAL_executed.ipynb
│
├── Pipeline ML.PNG
│
├── README.md
│
└── requirements.txt
```

*The structure above represents the main project files. Adapt it to the actual repository contents.*

### Main Files

| File | Description |
|---|---|
| `Breast_Cancer_ANN_Taguchi_Project_FINAL.ipynb` | Main notebook containing the methodology, source code and experiments. |
| `Breast_Cancer_ANN_Taguchi_Project_FINAL_executed.ipynb` | Executed notebook containing outputs, results and visualizations. |
| `Pipeline ML.PNG` | Machine Learning workflow illustration. |
| `requirements.txt` | Python dependencies. |

---

## ⚙️ Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/slaheddine281/Wisconsin-Breast-Cancer-ML.git
```

### 2. Navigate to the project directory

```bash
cd Wisconsin-Breast-Cancer-ML
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

If the requirements file is not available, install the main libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow scipy jupyter
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the main notebook and execute the cells in order.

**Note:** A complete experimental execution may take approximately 10–15 minutes on CPU, depending on the hardware and configuration. Check the notebook instructions before enabling full recomputation.

---

## 🔍 Scientific Considerations and Limitations

This project includes several precautions to improve experimental reliability:

- Independent test-set preservation.
- Stratified splitting.
- Training-only preprocessing fitting.
- Repeated cross-validation.
- Multiple random seed analysis.
- Paired experimental comparisons.
- Separation between published reference results and locally obtained results.

However, the dataset is relatively small and comes from a specific diagnostic context. Consequently, results should not be generalized automatically to other populations or clinical environments.

ARES is a project-specific organizational framework, not a published Machine Learning standard.

---

## 📚 References

**Dataset:**

Wisconsin Diagnostic Breast Cancer (WDBC), UCI Machine Learning Repository.

https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic

**Research Reference:**

Rahman et al. (2021). *PeerJ Computer Science*, 7:e344.

---

## 👨‍💻 Author

**Slaheddine Ayadi**

Machine Learning | Artificial Intelligence | IoT & Embedded Technologies

GitHub: [@slaheddine281](https://github.com/slaheddine281)

---

⭐ If you find this project interesting, feel free to explore the notebooks and experimental results.

*Developed as part of an academic Machine Learning project.*