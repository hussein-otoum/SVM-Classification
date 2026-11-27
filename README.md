Support Vector Machine (SVM) Classification – Six Optimization Algorithms

Project Overview

This project implements a Support Vector Machine (SVM) classifier and compares six optimization algorithms for hyperparameter optimization.

The main objective is to evaluate different optimization strategies and analyze their impact on classification performance.

Dataset

Breast Cancer Wisconsin Diagnostic Dataset

* Source: Scikit-learn
* Problem Type: Binary Classification
* Number of Features: 30
* Classes: Benign and Malignant

Machine Learning Algorithm

* Support Vector Machine (SVM)
* RBF Kernel

Optimization Algorithms

The project compares six optimization algorithms:

1. Gradient Descent (GD)
2. Stochastic Gradient Descent (SGD)
3. Mini-Batch Gradient Descent
4. Momentum
5. RMSprop
6. Adam

Note: The optimization algorithms are adapted using SPSA (Simultaneous Perturbation Stochastic Approximation) to optimize SVM hyperparameters (C and gamma).

Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1-Score
* Log Loss
* Confusion Matrix
* ROC Curve
* ROC-AUC

Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* Kaggle Notebook

Project Structure

SVM-Classification/
│
├── SVM_Classification_Six_Optimizers.ipynb
└── README.md

How to Run

1. Clone or download this repository.
2. Open the Jupyter Notebook using Kaggle or Google Colab.
3. Run all cells in order.
4. Review the evaluation metrics and visualizations.

Project Goals

* Implement SVM Classification.
* Apply six optimization strategies for hyperparameter tuning.
* Compare model performance.
* Analyze optimization results.
* Identify the best-performing optimizer in this experiment.

Author

Hussein Zaid Al-Otoum

Data Science and Artificial Intelligence Student
## Kaggle Notebook
[View Notebook on Kaggle](https://www.kaggle.com/code/husseinotoum/notebook03f9abd56c)

Conclusion

This project provides a comparative study of six optimization algorithms for SVM hyperparameter tuning using SPSA, evaluating their impact on classification performance.
