Assignment

PyTorch Core
Build and train a neural network using PyTorch Core on a Housing dataset. Implement the model as a function (not a class) and write the complete training loop manually.

Tasks
1. Load and preprocess a Housing dataset. 2. Convert the data into PyTorch tensors. 3. Define the model as a function using trainable parameters with requires_grad=True. 4. Implement the forward pass and choose an appropriate loss function. 5. Write the training loop manually, including:

Mini-batch generation using tensor slicing
Forward pass
Loss computation
loss.backward()
Parameter update using torch.no_grad()
Gradient reset with zero_() or grad = None
6. Evaluate the trained model using MSE, MAE, and R² Score.

Requirements
Use PyTorch Core only (do not use nn.Module for the model).
Implement the model as a function, not a class.
Do not use DataLoader; create mini-batches manually.
Use automatic differentiation with requires_grad=True.
Write clean, well-commented code and explain each step of the training process.