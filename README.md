# Laptop Dataset Analysis — Laptop Type Classification

This project explores a laptop dataset and builds a **Decision Tree Classifier** to predict a laptop's product type (`TypeName`) from its available specifications and other attributes.

> **Important scope note:** The uploaded notebook performs laptop-type classification. It does **not** train a model to predict `Price (Euro)`. The price column is used as one of the input features, while `TypeName` is the target.

## Project Overview

The notebook covers the following workflow:

1. **Exploratory Data Analysis (EDA)** — inspect the dataset, columns, summary statistics, target distribution, missing values, and duplicate records.
2. **Preprocessing** — encode categorical columns with `LabelEncoder`.
3. **Feature and target selection** — use `TypeName` as the target and the remaining 14 columns as input features.
4. **Model training** — train a `DecisionTreeClassifier` using entropy, `max_depth=3`, and `random_state=42`.
5. **Evaluation and visualization** — calculate accuracy and a classification report, then visualize the confusion matrix, decision tree, and feature importance.

## Dataset

The notebook expects a CSV file named:

```text
laptop_price - dataset.csv
```

Place this file in the same directory as the notebook before running it.

Dataset details observed in the notebook:

- **Rows:** 1,275
- **Columns:** 15
- **Target:** `TypeName`
- **Target categories:** Notebook, Gaming, Ultrabook, 2 in 1 Convertible, Workstation, and Netbook
- **Missing values:** none detected
- **Duplicate rows:** none detected

The notebook does not specify the original dataset URL. Add the original source and any applicable dataset license/attribution here before publishing the repository.

## Model and Results

The notebook uses an 80:20 train-test split with `random_state=42`.

| Setting | Value |
|---|---:|
| Training samples | 1,020 |
| Testing samples | 255 |
| Model | Decision Tree Classifier |
| Criterion | Entropy |
| Maximum depth | 3 |
| Test accuracy | **74.12%** |

The classification report shows that performance differs across the six target classes. Some classes have no predicted samples, so the accuracy score should not be interpreted as equally strong performance for every class.

### Feature Importance

The highest feature-importance values reported by the trained decision tree are:

| Feature | Importance |
|---|---:|
| Weight (kg) | 50.36% |
| Price (Euro) | 33.94% |
| GPU_Type | 10.60% |
| Inches | 5.10% |

These values describe the trained tree's feature importance for predicting `TypeName`; they are not a causal explanation of laptop prices.

## Repository Structure

```text
.
├── laptop_price_analysis.ipynb
├── laptop_price - dataset.csv
├── README.md
└── requirements.txt
```

The CSV is not included automatically. Add it only if you have the right to redistribute it; otherwise, provide the original dataset source and download instructions.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/ahdan09/Laptop-Price-Prediction.git
cd Laptop-Price-Prediction
```

### 2. (Optional) Create and activate a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the dataset

Put `laptop_price - dataset.csv` in the repository root, next to the notebook.

### 5. Run the notebook

Open `laptop_price_analysis.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab, then run the cells from top to bottom.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## Notes and Possible Improvements

- Evaluate class-wise performance and address the class imbalance visible in the target distribution.
- Compare the current tree with tuned Decision Tree and other classification models.
- Use a preprocessing pipeline and preserve fitted encoders so predictions on new records use the same category mapping.
- Review whether `Product` and `Price (Euro)` should be included as features for the intended use case.
- If the intended project is **laptop price prediction**, the target must instead be `Price (Euro)` and the notebook needs a regression workflow and regression metrics.

## Author

**Ahdan Abde Rifai**

---

This README documents the uploaded notebook's actual implementation and reported results.
