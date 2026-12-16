Assignment

PyTorch nn Module
Build and train neural networks using PyTorch nn.Module. First, implement a custom Linear layer and compare it with nn.Linear. Then, use both implementations to build and compare multi-layer neural networks.

Tasks
1. Load and preprocess a suitable classification dataset. 2. Create training and validation datasets. 3. Implement a custom Linear layer by inheriting from nn.Module. 4. Compare the custom Linear layer with nn.Linear. 5. Build two neural network models:

One using your custom Linear layer.
One using nn.Linear.
6. Train both models using a PyTorch loss function and optimizer. 7. Evaluate both models on the validation dataset using:

model.train() during training
model.eval() during evaluation
torch.no_grad() for validation
8. Compare the models using Training Loss, Validation Loss, and Validation Accuracy.

Requirements
Implement the custom Linear layer using nn.Module.
Build one neural network with the custom layer and another with nn.Linear.
Use PyTorch loss functions and optimizers.
Properly switch between training and evaluation modes using model.train() and model.eval().
Use torch.no_grad() during validation.
Write clean, well-commented code and briefly discuss the comparison results.