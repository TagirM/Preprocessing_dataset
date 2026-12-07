# Dataset Analysis: Outliers, VIF, Statistics, and Correlations

This repository contains a set of interactive Jupyter notebooks (`.ipynb`) in Python for preliminary statistical analysis and evaluation of three datasets (No. 1, No. 2, No. 3) with different numbers of features (10, 11, 12, 17).

All notebooks are prepared to run in **Google Colab** (or locally in Jupyter).

The following is performed for the datasets:

- 📊 **Outlier calculation and visualization** (Outlier analysis)
- 📈 **VIF calculation** (Variance Inflation Factor) to assess multicollinearity
- 🧮 **Calculation of statistical measures and significance** (Statistical significance)
- 🔗 **Calculation and construction of a correlation matrix**
- 🤖 **Evaluation of datasets after feature space transformation using machine learning methods** (Evaluation after feature space transformation using ML)

All notebooks use the **scikit-learn** library (`sklearn`).

---

## 📁 Repository Structure

Files are grouped by **dataset number** and **analysis type**.

### Dataset No. 1 — 11 features

| File | Description |
|------|-------------|
| `Correlation_matrix_1_dataset_11_features.ipynb` | Correlation matrix |
| `Outlier_analysis_1_dataset_11_features.ipynb` | Outlier analysis |
| `Statistical_significance_1_dataset_11_features.ipynb` | Statistical significance |
| `VIF_1_dataset_11_features.ipynb` | VIF calculation |

### Dataset No. 2 — 10 features

| File | Description |
|------|-------------|
| `Correlation_matrix_2_dataset_10_features.ipynb` | Correlation matrix |
| `Evaluation_transforming_2_dataset_10_features_using_ML.ipynb` | Evaluation after feature space transformation using ML |
| `Statistical_significance_2_dataset_10_features.ipynb` | Statistical significance |
| `VIF_2_dataset_10_features.ipynb` | VIF calculation |

### Dataset No. 2 — 12 features

| File | Description |
|------|-------------|
| `Correlation_matrix_2_dataset_12_features.ipynb` | Correlation matrix |
| `Evaluation_transforming_2_dataset_12_features_using_ML.ipynb` | Evaluation after feature space transformation using ML |
| `Outlier_analysis_2_dataset_12_features.ipynb` | Outlier analysis |
| `Statistical_significance_2_dataset_12_features.ipynb` | Statistical significance |
| `VIF_2_dataset_12_features.ipynb` | VIF calculation |

### Dataset No. 3 — 11 features

| File | Description |
|------|-------------|
| `Correlation_matrix_3_dataset_11_features.ipynb` | Correlation matrix |
| `Statistical_significance_3_dataset_11_features.ipynb` | Statistical significance |
| `VIF_3_dataset_11_features.ipynb` | VIF calculation |

### Dataset No. 3 — 12 features

| File | Description |
|------|-------------|
| `Evaluation_transforming_3_dataset_12_features_using_ML.ipynb` | Evaluation after feature space transformation using ML |
| `VIF_3_dataset_12_features.ipynb` | VIF calculation |

### Dataset No. 3 — 17 features

| File | Description |
|------|-------------|
| `Correlation_matrix_3_dataset_17_features.ipynb` | Correlation matrix |
| `Evaluation_transforming_3_dataset_17_features_using_ML.ipynb` | Evaluation after feature space transformation using ML |
| `Outlier_analysis_3_dataset_17_features.ipynb` | Outlier analysis |
| `Statistical_significance_3_dataset_17_features.ipynb` | Statistical significance |
| `VIF_3_dataset_17_features.ipynb` | VIF calculation |

---

## 🔍 Analysis Descriptions

### 1. Outlier analysis

- Detection of outliers using the interquartile range (IQR) and z-score methods.
- Visualization of distributions (boxplot, scatter plot).
- Assessment of the proportion and impact of outliers on feature statistics.

### 2. VIF calculation (Variance Inflation Factor)

- Assessment of multicollinearity between features.
- Calculation of VIF for each feature using `statsmodels`.
- Identification of features with high VIF (> 5 and > 10) for subsequent selection.

### 3. Statistical significance

- Calculation of descriptive statistics (mean, std, median, quantiles).
- Hypothesis testing (t-test, ANOVA, chi-square, Shapiro-Wilk, etc.).
- Evaluation of p-values and feature significance levels.

### 4. Correlation matrix

- Calculation of the correlation matrix (Pearson / Spearman).
- Construction of a heatmap using `matplotlib` / `seaborn`.
- Identification of strongly correlated feature pairs.

### 5. Evaluation after feature space transformation using ML

- Applying machine learning methods to transform the feature space (e.g., PCA, feature selection, embedding methods, etc.).
- Evaluating the quality and informativeness of the dataset **after** feature transformation.
- Comparing metrics and results between the original and transformed datasets.
- Drawing conclusions on the feasibility of applying feature space transformation.

---

## 🛠️ Technologies

- **Python 3.10+**
- **scikit-learn** (`sklearn`)
- **pandas**, **numpy** — data processing
- **matplotlib**, **seaborn** — visualization
- **scipy**, **statsmodels** — statistical tests and VIF calculation
- **Google Colab** — notebook execution environment

---

## 🚀 Running the Notebooks

### Option 1. Google Colab (recommended)

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload the required `.ipynb` file: `File → Upload notebook` — **or** open it directly from GitHub: `File → Open notebook → GitHub`.
3. Upload the source dataset to the Colab working directory (or mount Google Drive).
4. Run all cells: `Runtime → Run all`.

### Option 2. Locally

```bash
git clone https://github.com/<username>/<repository>.git
cd <repository>
pip install -r requirements.txt
jupyter notebook
```

### Installing dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy statsmodels
```

---

## 📋 Data Requirements

The notebooks assume the presence of source data files (e.g., `.csv` or `.xlsx`), which are **not included** in the repository. Before running:

- ensure that the file path in the notebook matches your environment;
- if necessary, modify the `DATA_PATH` variable in the first cell.

---

## 📌 Notes

- Each notebook is **standalone** — it can be run independently of the others.
- File names reflect the **dataset number**, **analysis type**, and **number of features** (e.g., `VIF_3_dataset_17_features` — VIF calculation for dataset No. 3 with 17 features; `Evaluation_transforming_2_dataset_10_features_using_ML` — evaluation of feature space transformation using ML for dataset No. 2 with 10 features).
- For datasets No. 2 and No. 3, variants with different numbers of features are available (10/12 and 11/12/17 respectively), allowing comparison of results under different feature space configurations.
- Notebooks named `Evaluation_transforming_*_using_ML` are available only for configurations where feature space transformation was applied.

---

## 📄 License

The project is distributed for educational/research purposes.