# Task-03: Decision Tree Classifier (Bank Marketing)

**Author:** Qamar Shafiq Rao  
**Dataset used:** `bank-additional-full.csv` (uploaded to notebook at `/content/bank-additional-full.csv`)  
**Notebook:** `Task03_DecisionTree.ipynb`

---

## Project Summary

This project trains and evaluates a **Decision Tree classifier** to predict whether a customer will subscribe to a term deposit (target `y`) using the Bank Marketing dataset (UCI). The notebook includes:

- Data loading and basic inspection  
- Data cleaning and preprocessing (handling 'unknown', encoding categorical features)  
- Train/test split and model training (DecisionTreeClassifier)  
- Model evaluation: accuracy, confusion matrix, classification report  
- Feature importance plot and tree visualization  
- Saving the trained model and sample inputs

Files produced by the notebook:
- `task3_outputs/decision_tree_model.joblib`  
- `task3_outputs/sample_input.csv`  
- Plots shown inside the notebook (feature importance, confusion matrix, tree)

---

## How to run locally / in Colab

### Prerequisites
- Python 3.x  
- Libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `joblib`  
You can install missing packages with:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
