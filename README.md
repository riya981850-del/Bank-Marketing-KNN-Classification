# Bank-Marketing-KNN-Classification
Bank Marketing Prediction using K-Nearest Neighbors (KNN) with hyperparameter tuning and model evaluation.
# Bank Marketing Prediction using K-Nearest Neighbors (KNN)

## Project Overview
This project uses Machine Learning to predict whether a customer will subscribe to a bank term deposit based on their personal and campaign-related information.

The **K-Nearest Neighbors (KNN)** algorithm is used to build the classification model. Different parameter combinations are tested to find a suitable model and understand its performance.

## Dataset
- Dataset: Bank Marketing Dataset
- Total Records: 11,162
- Total Columns: 17
- Target Variable: `deposit`
- Target Classes: `yes` and `no`

## Technologies Used
- Python
- Jupyter Notebook / Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Data Loading and Exploration
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Categorical Data Encoding
5. Feature Scaling
6. Train-Test Split
7. Feature Selection
8. KNN Model Training
9. Hyperparameter Tuning using GridSearchCV
10. Model Evaluation and Comparison

## KNN Experiments

Different KNN configurations were tested to study their effect on model performance:

- Different values of K (number of neighbors)
- Uniform and Distance-based weights
- Euclidean and Manhattan distance metrics
- Selected features vs. all features
- Model performance with and without the duration feature
- Hyperparameter optimization using GridSearchCV

## Model Evaluation

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC Curve and ROC-AUC
- Precision-Recall Curve
- 5-Fold Cross-Validation
- Learning Curve
- Overfitting Assessment

## Key Findings

- Different K values and distance metrics affect KNN performance.
- Feature selection was tested to understand the impact of input features.
- The duration feature had a noticeable impact on model performance.
- GridSearchCV was used to identify suitable hyperparameter combinations.
- Cross-validation was used to assess model generalization.

## Project Files

| File | Description |
|---|---|
| `ml_knn_updated.ipynb` | Complete project notebook |
| `bank.csv` | Dataset used for model training and evaluation |

## How to Run

1. Clone or download this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Upload `bank.csv` if using Google Colab.
4. Run the notebook cells sequentially.

## Conclusion

This project demonstrates the implementation of the K-Nearest Neighbors algorithm for a real-world classification problem. It explores preprocessing, feature selection, hyperparameter tuning, cross-validation, and multiple evaluation techniques to understand and improve model performance.

---

**Machine Learning Project | KNN Classification**
