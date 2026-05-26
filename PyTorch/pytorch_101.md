# PyTorch 101: The Water-Rice Fundamentals Guide

> Goal: in about 100 focused minutes, build a strong enough PyTorch base that you can move from data to dataset, dataloader, model, training, evaluation, inference, and saving/loading with confidence.

This guide teaches PyTorch like a teacher would teach a student: first the idea, then the tiny example, then the practical pattern you will reuse again and again.

---

## 0. The 100-Minute Roadmap

| Time | Focus | Outcome |
|---:|---|---|
| 0-10 min | PyTorch mental model | Understand what PyTorch is doing |
| 10-25 min | Tensors | Create, shape, move, and calculate data |
| 25-35 min | Autograd | Understand gradients and backpropagation |
| 35-50 min | Dataset and DataLoader | Feed data to models properly |
| 50-65 min | `nn.Module` models | Build neural networks cleanly |
| 65-85 min | Training and evaluation loops | Train and measure a model |
| 85-95 min | Inference and saving | Use and preserve a trained model |
| 95-100 min | Debug checklist | Fix common beginner errors |

**Remember this forever:** PyTorch is mostly five things:

1. `torch.Tensor` stores numbers.
2. `torch.autograd` calculates gradients.
3. `torch.nn.Module` builds models.
4. `torch.utils.data` feeds data.
5. Training loop updates model weights.

---

## 1. PyTorch Mental Model

PyTorch is a Python library for building and training machine learning models, especially deep learning models.

Think of the full training process like this:

| PyTorch concept | Simple meaning |
|---|---|
| Dataset | The book of examples |
| DataLoader | The teacher giving pages in small batches |
| Model | The student trying to answer |
| Prediction | The student's answer |
| Loss | How wrong the answer is |
| Gradient | Direction for improvement |
| Optimizer | The correction strategy |
| Epoch | One full pass through the whole book |

The basic workflow:

```text
raw data
  -> Dataset
  -> DataLoader
  -> Model
  -> Loss
  -> Backward pass
  -> Optimizer step
  -> Evaluation
  -> Inference
```

**Teacher note:** If this flow feels clear, PyTorch becomes much easier. Most PyTorch code is just this flow written carefully.

---

## 2. Installation and Imports

Install PyTorch from the official selector for your system:

```bash
pip install torch torchvision torchaudio
```

Common imports:

```python
import torch
from torch import nn
from torch.utils.data import Dataset, DataLoader
```

Check your installation:

```python
import torch

print(torch.__version__)
print(torch.cuda.is_available())
```

Choose device:

```python
device = "cuda" if torch.cuda.is_available() else "cpu"
print(f"Using device: {device}")
```

**Must know:** A model and its input tensors must be on the same device. CPU data with GPU model will crash.

---

## 3. Tensors: The Core Data Container

A tensor is like a NumPy array, but PyTorch tensors can run on GPU and track gradients.

### 3.1 Create Tensors

```python
import torch

x = torch.tensor([1, 2, 3])
y = torch.tensor([[1, 2], [3, 4]])

print(x)
print(y)
```

Common constructors:

```python
zeros = torch.zeros(2, 3)
ones = torch.ones(2, 3)
random_values = torch.rand(2, 3)      # values between 0 and 1
normal_values = torch.randn(2, 3)     # normal distribution
range_values = torch.arange(0, 10, 2) # 0, 2, 4, 6, 8
```

### 3.2 Shape Is Your Best Friend

```python
x = torch.randn(4, 3)

print(x.shape)  # torch.Size([4, 3])
print(x.ndim)   # 2
print(x.numel()) # total number of values
```

Shape usually means:

```text
[batch_size, features]
[batch_size, channels, height, width]
[batch_size, sequence_length, embedding_dim]
```

**Remember this forever:** When PyTorch errors, first print `.shape`.

### 3.3 Dtypes

```python
x = torch.tensor([1.0, 2.0, 3.0])
y = torch.tensor([1, 2, 3])

print(x.dtype) # torch.float32
print(y.dtype) # torch.int64
```

Common dtypes:

| Dtype | Used for |
|---|---|
| `torch.float32` | model inputs, weights, regression targets |
| `torch.int64` / `torch.long` | class labels for classification |
| `torch.bool` | masks and conditions |

Convert dtype:

```python
x = x.float()
y = y.long()
```

### 3.4 Device Movement

```python
device = "cuda" if torch.cuda.is_available() else "cpu"

x = torch.randn(3, 4)
x = x.to(device)

print(x.device)
```

Move model too:

```python
model = nn.Linear(4, 2).to(device)
```

**Common beginner mistake:** input is on GPU but labels are still on CPU.

### 3.5 Tensor Operations

```python
x = torch.tensor([[1.0, 2.0], [3.0, 4.0]])
y = torch.tensor([[10.0, 20.0], [30.0, 40.0]])

print(x + y)
print(x * y)          # element-wise multiplication
print(x @ y)          # matrix multiplication
print(x.mean())
print(x.sum(dim=0))   # column-wise sum
print(x.sum(dim=1))   # row-wise sum
```

### 3.6 Reshaping

```python
x = torch.arange(12)

print(x.shape)          # [12]
print(x.view(3, 4))     # [3, 4]
print(x.reshape(2, 6))  # [2, 6]
```

Add/remove dimensions:

```python
x = torch.tensor([1, 2, 3])

print(x.shape)              # [3]
print(x.unsqueeze(0).shape) # [1, 3]
print(x.unsqueeze(1).shape) # [3, 1]

y = torch.randn(1, 3)
print(y.squeeze().shape)    # [3]
```

### 3.7 Indexing and Slicing

```python
x = torch.tensor([
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90],
])

print(x[0])       # first row
print(x[:, 0])    # first column
print(x[1:, 1:])  # lower-right block
```

### 3.8 Broadcasting

Broadcasting means PyTorch automatically expands compatible shapes.

```python
x = torch.ones(3, 4)
bias = torch.tensor([10, 20, 30, 40])

print(x + bias)
```

Here:

```text
x.shape    = [3, 4]
bias.shape = [4]
result     = [3, 4]
```

**Shape check:** Broadcasting works from the right side of the shape.

---

## 4. Autograd: Automatic Gradients

Training means adjusting model weights to reduce loss. Gradients tell PyTorch how to adjust those weights.

### 4.1 Tiny Gradient Example

```python
import torch

x = torch.tensor(2.0, requires_grad=True)
y = x ** 2 + 3 * x + 1

y.backward()

print(x.grad)
```

Math:

```text
y = x^2 + 3x + 1
dy/dx = 2x + 3
when x = 2, gradient = 7
```

### 4.2 The Training Pattern

Every training step usually follows this order:

```python
optimizer.zero_grad()  # clear old gradients
predictions = model(inputs)
loss = loss_fn(predictions, targets)
loss.backward()        # calculate gradients
optimizer.step()       # update weights
```

**Remember this forever:** Gradients accumulate by default. That is why `optimizer.zero_grad()` is needed before `loss.backward()`.

### 4.3 Stop Tracking Gradients

During evaluation or inference, you do not train, so you do not need gradients.

```python
model.eval()

with torch.no_grad():
    predictions = model(inputs)
```

This saves memory and speeds things up.

---

## 5. Dataset and DataLoader

PyTorch separates data storage from data feeding.

| Component | Job |
|---|---|
| `Dataset` | Knows how to get one item |
| `DataLoader` | Groups items into batches and shuffles |

### 5.1 TensorDataset Quick Way

```python
import torch
from torch.utils.data import TensorDataset, DataLoader

X = torch.randn(100, 3)
y = torch.randn(100, 1)

dataset = TensorDataset(X, y)
dataloader = DataLoader(dataset, batch_size=16, shuffle=True)

for batch_X, batch_y in dataloader:
    print(batch_X.shape)
    print(batch_y.shape)
    break
```

### 5.2 Custom Dataset

Use a custom dataset when your data comes from files, images, text, CSV rows, or custom preprocessing.

```python
from torch.utils.data import Dataset

class SimpleDataset(Dataset):
    def __init__(self, features, targets):
        self.features = features
        self.targets = targets

    def __len__(self):
        return len(self.features)

    def __getitem__(self, index):
        x = self.features[index]
        y = self.targets[index]
        return x, y
```

Use it:

```python
dataset = SimpleDataset(X, y)
dataloader = DataLoader(dataset, batch_size=16, shuffle=True)
```

**Teacher note:** `__getitem__` returns one example. `DataLoader` collects many examples into a batch.

---

## 6. Building Models with `nn.Module`

All serious PyTorch models usually inherit from `nn.Module`.

### 6.1 Simple Linear Model

```python
from torch import nn

class LinearRegressionModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.linear = nn.Linear(in_features=3, out_features=1)

    def forward(self, x):
        return self.linear(x)
```

Use it:

```python
model = LinearRegressionModel()
x = torch.randn(5, 3)
output = model(x)

print(output.shape) # [5, 1]
```

### 6.2 What Happens Inside?

```text
input x: [batch_size, 3]
linear layer: 3 input features -> 1 output
output: [batch_size, 1]
```

### 6.3 Sequential Model

```python
model = nn.Sequential(
    nn.Linear(3, 16),
    nn.ReLU(),
    nn.Linear(16, 1),
)
```

Use `nn.Sequential` when the model is a simple stack. Use a custom `nn.Module` when you need more control.

---

## 7. Loss Functions and Optimizers

### 7.1 Loss Function

Loss measures how wrong the model is.

| Task | Common loss |
|---|---|
| Regression | `nn.MSELoss()` |
| Binary classification | `nn.BCEWithLogitsLoss()` |
| Multi-class classification | `nn.CrossEntropyLoss()` |

Regression example:

```python
loss_fn = nn.MSELoss()
```

Classification example:

```python
loss_fn = nn.CrossEntropyLoss()
```

### 7.2 Optimizer

Optimizer updates model weights.

```python
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)
```

Common optimizers:

| Optimizer | When to use |
|---|---|
| `SGD` | simple baseline, classic learning |
| `Adam` | strong default for many problems |
| `AdamW` | common default for modern deep learning |

**Remember this forever:** Learning rate controls step size. Too high may explode. Too low may learn very slowly.

---

## 8. Model Modes: Train vs Eval

PyTorch models have two important modes:

```python
model.train() # training mode
model.eval()  # evaluation/inference mode
```

Why it matters:

| Mode | Used for | Affects |
|---|---|---|
| `train()` | training | dropout, batch norm |
| `eval()` | validation/inference | stable predictions |

Even if your current model has no dropout or batch norm, build the habit now.

---

## 9. Complete End-to-End Example: Dataset to Evaluation

This example trains a small regression model. It does not download anything.

Problem:

```text
Given 3 features, predict a target number.
True rule:
y = 2*x1 - 3*x2 + 0.5*x3 + 5 + noise
```

### 9.1 Full Code

```python
import torch
from torch import nn
from torch.utils.data import Dataset, DataLoader, random_split


# 1. Reproducibility
torch.manual_seed(42)


# 2. Device
device = "cuda" if torch.cuda.is_available() else "cpu"
print(f"Using device: {device}")


# 3. Create synthetic data
num_samples = 1000
num_features = 3

X = torch.randn(num_samples, num_features)
true_weights = torch.tensor([[2.0], [-3.0], [0.5]])
true_bias = 5.0
noise = 0.2 * torch.randn(num_samples, 1)

y = X @ true_weights + true_bias + noise

print("X shape:", X.shape) # [1000, 3]
print("y shape:", y.shape) # [1000, 1]


# 4. Dataset
class RegressionDataset(Dataset):
    def __init__(self, features, targets):
        self.features = features.float()
        self.targets = targets.float()

    def __len__(self):
        return len(self.features)

    def __getitem__(self, index):
        return self.features[index], self.targets[index]


dataset = RegressionDataset(X, y)


# 5. Train/validation split
train_size = int(0.8 * len(dataset))
val_size = len(dataset) - train_size

train_dataset, val_dataset = random_split(dataset, [train_size, val_size])


# 6. DataLoaders
train_loader = DataLoader(train_dataset, batch_size=32, shuffle=True)
val_loader = DataLoader(val_dataset, batch_size=32, shuffle=False)


# 7. Model
class RegressionModel(nn.Module):
    def __init__(self, input_dim):
        super().__init__()
        self.network = nn.Sequential(
            nn.Linear(input_dim, 16),
            nn.ReLU(),
            nn.Linear(16, 1),
        )

    def forward(self, x):
        return self.network(x)


model = RegressionModel(input_dim=num_features).to(device)


# 8. Loss and optimizer
loss_fn = nn.MSELoss()
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)


# 9. Training and evaluation loops
epochs = 30

for epoch in range(epochs):
    # Training
    model.train()
    train_loss = 0.0

    for batch_X, batch_y in train_loader:
        batch_X = batch_X.to(device)
        batch_y = batch_y.to(device)

        predictions = model(batch_X)
        loss = loss_fn(predictions, batch_y)

        optimizer.zero_grad()
        loss.backward()
        optimizer.step()

        train_loss += loss.item() * batch_X.size(0)

    train_loss = train_loss / len(train_loader.dataset)

    # Validation
    model.eval()
    val_loss = 0.0

    with torch.no_grad():
        for batch_X, batch_y in val_loader:
            batch_X = batch_X.to(device)
            batch_y = batch_y.to(device)

            predictions = model(batch_X)
            loss = loss_fn(predictions, batch_y)

            val_loss += loss.item() * batch_X.size(0)

    val_loss = val_loss / len(val_loader.dataset)

    if (epoch + 1) % 5 == 0:
        print(
            f"Epoch [{epoch + 1}/{epochs}] "
            f"Train Loss: {train_loss:.4f} "
            f"Val Loss: {val_loss:.4f}"
        )
```

### 9.2 Why This Code Matters

This one example contains almost everything you need for beginner PyTorch:

| Step | Skill learned |
|---|---|
| Create data | tensors and shapes |
| Dataset | wrapping examples |
| DataLoader | batching |
| Model | `nn.Module` |
| Loss | measuring error |
| Optimizer | updating weights |
| Training loop | learning |
| Validation loop | measuring generalization |
| Device | CPU/GPU compatibility |

**Shape check:**

```text
batch_X      = [32, 3]
batch_y      = [32, 1]
predictions  = [32, 1]
loss         = scalar
```

---

## 10. Inference: Using the Trained Model

Inference means using the model after training.

```python
model.eval()

new_data = torch.tensor([
    [1.0, 2.0, 3.0],
    [0.5, -1.0, 2.0],
]).to(device)

with torch.no_grad():
    predictions = model(new_data)

print(predictions)
```

Expected shape:

```text
new_data shape    = [2, 3]
prediction shape  = [2, 1]
```

**Remember this forever:** Use `model.eval()` and `torch.no_grad()` for inference.

---

## 11. Save and Load Models

### 11.1 Save Model Weights

```python
torch.save(model.state_dict(), "regression_model.pth")
```

### 11.2 Load Model Weights

```python
loaded_model = RegressionModel(input_dim=3).to(device)
loaded_model.load_state_dict(
    torch.load("regression_model.pth", map_location=device, weights_only=True)
)
loaded_model.eval()
```

### 11.3 Why Save `state_dict`?

`state_dict` stores the learned parameters. It is the most common and flexible PyTorch saving style.

```python
for name, parameter in model.state_dict().items():
    print(name, parameter.shape)
```

---

## 12. Classification Quick Reference

Regression predicts numbers. Classification predicts categories.

### 12.1 Multi-Class Classification Model

```python
class Classifier(nn.Module):
    def __init__(self, input_dim, num_classes):
        super().__init__()
        self.network = nn.Sequential(
            nn.Linear(input_dim, 32),
            nn.ReLU(),
            nn.Linear(32, num_classes),
        )

    def forward(self, x):
        return self.network(x)
```

### 12.2 CrossEntropyLoss Rules

```python
model = Classifier(input_dim=10, num_classes=3)
loss_fn = nn.CrossEntropyLoss()

X = torch.randn(8, 10)             # [batch_size, features]
y = torch.tensor([0, 1, 2, 1, 0, 2, 1, 0]) # [batch_size]

logits = model(X)                  # [8, 3]
loss = loss_fn(logits, y)
```

Important:

```text
logits shape = [batch_size, num_classes]
target shape = [batch_size]
target dtype = torch.long
```

Do not apply softmax before `nn.CrossEntropyLoss()`. It expects raw logits.

### 12.3 Get Predicted Classes

```python
predicted_classes = torch.argmax(logits, dim=1)
print(predicted_classes)
```

### 12.4 Accuracy

```python
accuracy = (predicted_classes == y).float().mean()
print(accuracy.item())
```

---

## 13. Binary Classification Quick Reference

Binary classification predicts yes/no, 0/1, true/false.

```python
class BinaryClassifier(nn.Module):
    def __init__(self, input_dim):
        super().__init__()
        self.network = nn.Sequential(
            nn.Linear(input_dim, 16),
            nn.ReLU(),
            nn.Linear(16, 1),
        )

    def forward(self, x):
        return self.network(x)
```

Use:

```python
model = BinaryClassifier(input_dim=5)
loss_fn = nn.BCEWithLogitsLoss()

X = torch.randn(8, 5)
y = torch.randint(0, 2, (8, 1)).float()

logits = model(X)
loss = loss_fn(logits, y)
```

Convert logits to probabilities:

```python
probabilities = torch.sigmoid(logits)
predictions = (probabilities >= 0.5).float()
```

**Common beginner mistake:** Using `sigmoid` before `BCEWithLogitsLoss`. Do not. `BCEWithLogitsLoss` already handles it internally.

---

## 14. The Universal Training Loop Template

Copy this structure for most beginner projects.

```python
for epoch in range(epochs):
    model.train()
    train_loss = 0.0

    for X_batch, y_batch in train_loader:
        X_batch = X_batch.to(device)
        y_batch = y_batch.to(device)

        predictions = model(X_batch)
        loss = loss_fn(predictions, y_batch)

        optimizer.zero_grad()
        loss.backward()
        optimizer.step()

        train_loss += loss.item() * X_batch.size(0)

    train_loss = train_loss / len(train_loader.dataset)

    model.eval()
    val_loss = 0.0

    with torch.no_grad():
        for X_batch, y_batch in val_loader:
            X_batch = X_batch.to(device)
            y_batch = y_batch.to(device)

            predictions = model(X_batch)
            loss = loss_fn(predictions, y_batch)

            val_loss += loss.item() * X_batch.size(0)

    val_loss = val_loss / len(val_loader.dataset)

    print(f"Epoch {epoch + 1}: train={train_loss:.4f}, val={val_loss:.4f}")
```

**Why multiply by batch size?**

Some final batches are smaller than others. Multiplying by `X_batch.size(0)` lets you calculate a true average per example.

---

## 15. Debugging Checklist

When something breaks, check in this order.

### 15.1 Shape Problems

Print:

```python
print("X:", X.shape)
print("y:", y.shape)
print("predictions:", predictions.shape)
```

Common fixes:

```python
y = y.unsqueeze(1) # [batch] -> [batch, 1]
y = y.squeeze(1)   # [batch, 1] -> [batch]
```

### 15.2 Dtype Problems

For regression:

```python
X = X.float()
y = y.float()
```

For multi-class classification:

```python
y = y.long()
```

### 15.3 Device Problems

Make sure model and tensors are on the same device:

```python
model = model.to(device)
X = X.to(device)
y = y.to(device)
```

### 15.4 Loss Not Decreasing

Check:

1. Is `optimizer.zero_grad()` before `loss.backward()`?
2. Is `optimizer.step()` being called?
3. Is the learning rate too high or too low?
4. Are input and target shapes correct?
5. Are labels correct?
6. Is the model too small or too large?
7. Is data normalized when needed?

### 15.5 Evaluation Looks Weird

Check:

```python
model.eval()
with torch.no_grad():
    predictions = model(X)
```

If you forget `model.eval()`, dropout and batch norm may behave like training.

---

## 16. Essential PyTorch Vocabulary

| Term | Meaning |
|---|---|
| Tensor | Main data object containing numbers |
| Shape | Dimensions of a tensor |
| Batch | Small group of examples processed together |
| Epoch | One full pass through training data |
| Forward pass | Model makes predictions |
| Loss | Error measurement |
| Backward pass | Gradient calculation |
| Gradient | Direction to update weights |
| Optimizer | Updates model parameters |
| Learning rate | Size of optimizer update |
| Parameter | Learnable model weight |
| Logits | Raw model outputs before probability conversion |
| Inference | Using trained model for prediction |
| `state_dict` | Dictionary of model weights |

---

## 17. Mini Cheat Sheet

### Tensor

```python
x = torch.randn(32, 10)
x.shape
x.to(device)
x.float()
x.long()
```

### Model

```python
class Model(nn.Module):
    def __init__(self):
        super().__init__()
        self.layer = nn.Linear(10, 1)

    def forward(self, x):
        return self.layer(x)
```

### DataLoader

```python
loader = DataLoader(dataset, batch_size=32, shuffle=True)
```

### Training Step

```python
pred = model(X)
loss = loss_fn(pred, y)
optimizer.zero_grad()
loss.backward()
optimizer.step()
```

### Evaluation

```python
model.eval()
with torch.no_grad():
    pred = model(X)
```

### Save and Load

```python
torch.save(model.state_dict(), "model.pth")
model.load_state_dict(torch.load("model.pth", map_location=device, weights_only=True))
```

---

## 18. Practice Tasks

To make the learning stick, do these in order:

1. Create a tensor of shape `[5, 3]` and print its mean by column.
2. Create a dataset with 100 samples and 4 features.
3. Wrap it with `TensorDataset` and `DataLoader`.
4. Build a model that maps 4 features to 1 output.
5. Train with `MSELoss`.
6. Print train loss for 20 epochs.
7. Add a validation split.
8. Save and reload the model.
9. Run inference on 2 new samples.
10. Change the task to 3-class classification and use `CrossEntropyLoss`.

---

## 19. Final Mental Formula

For almost every PyTorch beginner project, remember:

```text
1. Make tensors
2. Build Dataset
3. Build DataLoader
4. Build nn.Module
5. Choose loss
6. Choose optimizer
7. For each epoch:
   - train mode
   - forward
   - loss
   - zero grad
   - backward
   - optimizer step
   - eval mode
   - no_grad validation
8. Save model
9. Load model
10. Predict new data
```

If you understand this flow, PyTorch is no longer mysterious. It is just a clean machine for learning from examples.
