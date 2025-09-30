# Decision Trees and Random Forests on Heart Disease Dataset

## Overview
This project explores tree-based machine learning models, focusing on Decision Trees and Random Forest classifiers. The goal is to predict the presence of heart disease using clinical data. The project covers preparation, model training, evaluation, visualization, and interpretation of feature importance.

## Dataset
- **Dataset:** Heart Disease Dataset
- **Description:** Contains clinical attributes related to heart disease diagnosis.
- Place the dataset CSV file (e.g., `heart.csv`) in the project folder.

## Steps and Methodology
1. **Data Loading:** Load the dataset using Pandas.
2. **Exploration:** Analyze and understand data structure.
3. **Data Splitting:** Split dataset into training (70%) and testing (30%) sets.
4. **Model Training:**
   - Train Decision Tree classifier.
   - Visualize the decision tree to understand splits.
5. **Overfitting Analysis:** Control tree depth to prevent overfitting.
6. **Random Forest Training:** Train a Random Forest and compare with decision tree.
7. **Feature Importance:** Extract and interpret feature importance from Random Forest.
8. **Evaluation:** Evaluate the models using accuracy score.
9. **Visualization:** Plot decision tree using matplotlib and graphviz.

## Results
- Accuracy scores for decision tree and random forest models.
- Visualization of decision tree structure.
- Feature importance ranking.

## Project Motivation
This project aims to apply interpretable tree-based models to predict heart disease, enabling understanding of key clinical features influencing diagnosis. Decision Trees offer clear decision rules while Random Forest improves accuracy via ensemble learning.

## Challenges Faced
Handling missing values and tuning hyperparameters to avoid overfitting were key challenges. Visualizing complex trees required use of additional visualization libraries.

## Future Work
- Experiment with other classifiers (e.g., SVM, Gradient Boosting).  
- Perform hyperparameter optimization with grid search.  
- Deploy models as web service for real-time diagnosis support.

## References
- [Heart Disease Dataset](https://archive.ics.uci.edu/ml/datasets/heart+Disease)  
- Scikit-learn documentation: https://scikit-learn.org/stable/index.html

## How to Run

1. Clone or download this repository.
2. Install required libraries if not already installed:
3. Ensure the dataset CSV file (e.g., `heart.csv`) is in the same directory as `task5.py`.
4. Run the Python script:
5. Observe printed accuracy and view the decision tree visualization.

## Files Included
- `task5.py`: Python script for data loading, training, and visualization.
- `heart.csv`: Dataset file.
- `README.md`: Project documentation.

## Author
[Adithya]  


