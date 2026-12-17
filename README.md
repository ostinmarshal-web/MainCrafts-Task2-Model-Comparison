# MainCrafts AI/ML Internship - Task 2
## Feature Engineering, Model Optimization & Performance Comparison

### Project Overview
This project focuses on feature engineering, data preprocessing, regression model implementation, hyperparameter tuning, and performance comparison using the California Housing Dataset.

The objective is to evaluate different regression algorithms and identify the best-performing model using standard evaluation metrics.

### Dataset
- **Dataset:** California Housing Dataset
- **Source:** Scikit-learn
- **Records:** 20,640
- **Features:** 8
- **Target:** Median House Value

### Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib

### Project Workflow
1. Dataset loading and inspection
2. Exploratory Data Analysis (EDA)
3. Feature-target separation
4. Train-test splitting
5. Feature scaling using StandardScaler
6. Regression model implementation
7. Hyperparameter optimization using GridSearchCV
8. Model evaluation and comparison
9. Visualization of model performance
10. Saving and reloading the optimized model

### Models Implemented
- Linear Regression
- Ridge Regression
- Decision Tree Regressor
- Optimized Decision Tree Regressor

### Model Performance Comparison

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Optimized Decision Tree | 0.4311 | 0.6391 | 0.6883 |
| Decision Tree | 0.4542 | 0.7030 | 0.6228 |
| Ridge Regression | 0.5332 | 0.7456 | 0.5758 |
| Linear Regression | 0.5332 | 0.7456 | 0.5758 |

### Hyperparameter Optimization
GridSearchCV with 5-fold cross-validation was used to optimize the Decision Tree Regressor.

**Best Parameters:**
- max_depth: 10
- min_samples_leaf: 4
- min_samples_split: 2

### Project Files
- `AI_ML_Task2_Model_Comparison.ipynb` – Complete implementation and analysis
- `model_comparison.csv` – Model evaluation results
- `optimized_decision_tree_model.pkl` – Saved optimized model
- `MainCrafts_Task2_Project_Report.pdf` – Project report
- `r2_score_comparison.png` – R² score comparison
- `mae_rmse_comparison.png` – MAE and RMSE comparison
- `linear_regression_actual_vs_predicted.png` – Actual vs predicted visualization

### How to Run
1. Clone this repository.
2. Create and activate a Python virtual environment.
3. Install the required dependencies.
4. Open the Jupyter Notebook and select the appropriate Python kernel.
5. Run the notebook cells sequentially.

### Conclusion
The optimized Decision Tree Regressor achieved the best performance among the evaluated models, with an R² score of 0.6883 and an RMSE of 0.6391.

Hyperparameter tuning improved predictive performance and reduced overfitting compared with the original Decision Tree model.

---

**Internship:** MainCrafts  
**Task:** AI/ML – Task 2
