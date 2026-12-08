Assignment

Backpropagation Algorithm
Implement an automatic differentiation system similar to PyTorch's Tensor (inspired by Andrej Karpathy's micrograd) that supports gradient computation and backpropagation.

Tasks
1. Create a custom class (e.g., Tensor or Value) to store data, gradients, and the computational graph. 2. Implement basic mathematical operations (+, -, , /, ) with automatic graph construction. 3. Implement the backward() method to compute gradients using the backpropagation algorithm. 4. Support common activation functions such as ReLU, Sigmoid, or Tanh*. 5. Verify the computed gradients using several mathematical examples. 6. Demonstrate the correctness of your implementation by comparing the gradients with manually calculated values.

Requirements
Implement everything from scratch using Python (NumPy is allowed).
Do not use automatic differentiation libraries such as PyTorch, TensorFlow, JAX, or Autograd.
Write clean, well-commented code and explain the key components of your implementation.