# SVM-Tutorial
# Support Vector Machines (SVM) for Nonlinear Classification

## Project Overview
This project demonstrates **Support Vector Machines (SVMs)** and their application to nonlinear classification tasks. The tutorial focuses on exploring the impact of different **kernel functions** (Linear, Polynomial, RBF) and **hyperparameter tuning**. It also compares SVM performance with other machine learning models and a simple neural network.

The project includes:
- Dataset creation and preprocessing
- Training SVMs with different kernels
- Hyperparameter tuning using GridSearchCV
- Comparison with other ML models and a Multilayer Perceptron (MLP) neural network
- Decision boundary and confusion matrix visualizations
- Accuracy evaluation

---

## Dataset
- **Synthetic 2D dataset (`make_moons`)** with 500 samples
- Non-linear, two-class dataset forming crescent shapes
- Noise added to make classification more challenging
- Train/Test split: 70% training, 30% testing

---

## Features
- Feature scaling using `StandardScaler`
- SVM with Linear, Polynomial, and RBF kernels
- Hyperparameter tuning (`C`, `gamma`) for RBF SVM
- Comparison with Logistic Regression, k-Nearest Neighbors, Decision Tree, Random Forest, Gradient Boosting, and MLP Neural Network
- Decision boundary plots for visual understanding
- Confusion matrix for evaluation

---

## Dependencies
The project requires the following Python libraries:
- numpy
- matplotlib
- scikit-learn

Install dependencies using pip:
```bash
pip install numpy matplotlib scikit-learn
