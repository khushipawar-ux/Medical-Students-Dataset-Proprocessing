# 🧠 ML Medical Students Dataset — Data Preprocessing and Feature Engineering Pipeline

# 📄 Overview

This Jupyter notebook implements a complete **machine learning preprocessing pipeline** for tabular data. It prepares raw datasets for model training by handling missing values, encoding categorical features, scaling numerical values, and ensuring overall data consistency.
The notebook is modular, making it suitable for reusability in multiple ML workflows (classification, regression, clustering, etc.).

# ⚙️ Tech Stack

| Category          | Libraries                     |
| ----------------- | ----------------------------- |
| **Data Handling** | `pandas`, `numpy`             |
| **Preprocessing** | `scikit-learn`                |
| **Environment**   | Jupyter Notebook (Python 3.x) |

# 🧩 Key Features

1. **Data Import and Exploration**

   * Load datasets from CSV or Excel files.
   * Inspect basic data statistics and detect null or categorical columns.

2. **Missing Value Treatment**

   * Numerical columns → imputed using `SimpleImputer(strategy='mean')`.
   * Categorical columns → imputed using `SimpleImputer(strategy='most_frequent')`.

3. **Categorical Encoding**

   * `LabelEncoder` for binary/ordinal columns.
   * `OneHotEncoder` for nominal multi-class features.

4. **Feature Scaling**

   * Standardization using `StandardScaler`.
   * Optional normalization via `MinMaxScaler` for specific model requirements.

5. **Feature Selection / Cleanup**

   * Identification and removal of redundant or highly correlated features.
   * Ensures numeric-only data compatibility with most ML models.

6. **Ready-to-Train Output**

   * Returns a clean `DataFrame` ready for model training (e.g., Logistic Regression, Random Forest, etc.).

# 📦 Installation

Make sure you have Python 3.8+ and install the required libraries:
    pip install pandas numpy scikit-learn jupyter

# **Download Dataset from**
  https://www.kaggle.com/datasets/slmsshk/medical-students-dataset

# 🚀 Usage

1. **Open the notebook**

   jupyter notebook "ML Task.ipynb"

2. **Run all cells sequentially** to:

   * Import libraries.
   * Load dataset.
   * Preprocess and clean data.
   * Scale and encode features.

3. **Export the processed dataset**:

   df.to_csv("processed_data.csv", index=False)

# 📊 Output

* A fully processed dataset (`processed_data.csv` or final `DataFrame` in memory)
* No missing values
* Encoded categorical features
* Scaled numerical columns

# 🧩 Future Enhancements

* Integration with `Pipeline` and `ColumnTransformer` for automation.
* Model training extension (e.g., Random Forest, XGBoost).
* Add exploratory data analysis (EDA) visualizations.

# 👩‍💻 Author

Developed by **Khushi Pawar* — for practicing algorithms.
