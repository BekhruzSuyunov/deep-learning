# Gradient engine

PyTorch works out gradients on its own. This is a small version of that idea in Python and NumPy, inspired by Andrej Karpathy's [micrograd](https://github.com/karpathy/micrograd).

![Graph with the value and gradient of every step](graph.svg)

*The graph it draws for `g = relu(a ** (a + b) + a * b)`, with a = 1 and b = 5.*

**What is inside**

- `Value`: a number that remembers which calculation made it
- Addition, subtraction, multiplication, division, powers, ReLU and sigmoid
- `backwards()`: sorts the graph and applies the chain rule from the result back to the inputs
- `draw_graph()`: draws every step with its value and gradient

**Limits**

It works on single numbers, not matrices, and both sides of an operation must be a `Value`.

Code: [main.ipynb](main.ipynb). Assignment: [task.md](task.md). My notes: [notes.md](notes.md).
