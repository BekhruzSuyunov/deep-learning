 
Assignment

Feedforward Neural Network (FNN)
Implement a Feedforward Neural Network (FNN) from scratch using NumPy and compare it with scikit-learn's MLPClassifier on the Digits dataset.

Dataset
Download and load the dataset using:

from sklearn.datasets import load_digits

digits = load_digits()
X = digits.data
y = digits.target
Tasks
1. Load the Digits dataset and explore its structure (samples, features, classes). 2. Preprocess the data (train/test split and feature scaling). 3. Implement a Feedforward Neural Network (FNN) from scratch using NumPy. 4. Train and evaluate the custom FNN. 5. Build and train an equivalent model using MLPClassifier from scikit-learn. 6. Compare both models using Accuracy, Precision, Recall, F1-score, and Confusion Matrix.

Requirements
Implement the FNN from scratch using NumPy.
Do not use TensorFlow, PyTorch, Keras, or other deep learning frameworks.
Use scikit-learn only for the dataset, preprocessing, evaluation, and MLPClassifier.
Write clean, well-commented code.