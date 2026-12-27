# Neural network with NumPy only

`FNN` is a small neural network class written by hand, without an AI library. It learns to read handwritten digits from 8x8 pixel images.

**What is inside**

- Layers of any size: `FNN([100, 50])` has two hidden layers, with 100 and 50 neurons
- Sigmoid in the hidden layers, softmax at the output, cross-entropy loss
- Backpropagation and gradient descent, written as matrix operations

**Result**

The network trains on 1,437 images and is tested on 360 it has not seen. It reads most of them correctly. Its most common mistake is taking an 8 for a 7.

scikit-learn's `MLPClassifier`, with the same layers and learning rate, still makes fewer mistakes.

Code: [main.ipynb](main.ipynb). Assignment: [task.md](task.md). My notes: [notes.md](notes.md).
