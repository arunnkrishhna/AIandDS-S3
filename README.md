# Handwritten Digit Classification (MNIST) using PyTorch

A Semester 3 **Artificial Intelligence and Data Science** project built in **Google Colab** using **PyTorch**. It trains a Multi-Layer Perceptron (`SimpleMLP`) neural network to recognize handwritten digits (`0–9`) from the MNIST dataset.

---

## Model Architecture
- **Flatten Layer:** Converts each `28×28` grayscale image into a `784`-element vector
- **Hidden Layer:** Fully connected `Linear(784, 128)` with `ReLU` activation
- **Output Layer:** Fully connected `Linear(128, 10)` for the 10 digit classes

## Training Configuration
- **Dataset:** MNIST (`torchvision.datasets.MNIST`)
- **Batch Size:** `64` (training), `100` (testing)
- **Loss Function:** `CrossEntropyLoss`
- **Optimizer:** `Adam` (`lr = 0.001`)
- **Epochs:** `5`

---

## Results

| Epoch | Training Loss | Training Accuracy |
| :--- | :--- | :--- |
| Epoch 1/5 | 0.3453 | 90.55% |
| Epoch 2/5 | 0.1591 | 95.42% |
| Epoch 3/5 | 0.1122 | 96.70% |
| Epoch 4/5 | 0.0845 | 97.49% |
| Epoch 5/5 | 0.0676 | 97.98% |

- **Final Test Accuracy:** **97.25%**

---

## Files Included
- **[Open Untitled1.ipynb - Colab.pdf](./Untitled1.ipynb%20-%20Colab.pdf)** — Complete Google Colab notebook code, training logs, and prediction visualizations.


