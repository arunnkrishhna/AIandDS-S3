# Handwritten Digit Classification (MNIST) using PyTorch

A Semester 3 **Artificial Intelligence and Data Science** project built in **Google Colab** using **PyTorch**[span_2](start_span)[span_2](end_span). It trains a Multi-Layer Perceptron (`SimpleMLP`) neural network to recognize handwritten digits (`0–9`) from the MNIST dataset[span_3](start_span)[span_3](end_span).

---

## Model Architecture
- **Flatten Layer:** Converts each `28×28` grayscale image into a `784`-element vector[span_4](start_span)[span_4](end_span)
- **Hidden Layer:** Fully connected `Linear(784, 128)` with `ReLU` activation[span_5](start_span)[span_5](end_span)
- **Output Layer:** Fully connected `Linear(128, 10)` for the 10 digit classes[span_6](start_span)[span_6](end_span)

## Training Configuration
- **Dataset:** MNIST (`torchvision.datasets.MNIST`)[span_7](start_span)[span_7](end_span)
- **Batch Size:** `64` (training), `100` (testing)[span_8](start_span)[span_8](end_span)
- **Loss Function:** `CrossEntropyLoss`[span_9](start_span)[span_9](end_span)
- **Optimizer:** `Adam` (`lr = 0.001`)[span_10](start_span)[span_10](end_span)
- **Epochs:** `5`[span_11](start_span)[span_11](end_span)

---

## Results

| Epoch | Training Loss | Training Accuracy |
| :--- | :--- | :--- |
| Epoch 1/5 | 0.3453[span_12](start_span)[span_12](end_span) | 90.55%[span_13](start_span)[span_13](end_span) |
| Epoch 2/5 | 0.1591[span_14](start_span)[span_14](end_span) | 95.42%[span_15](start_span)[span_15](end_span) |
| Epoch 3/5 | 0.1122[span_16](start_span)[span_16](end_span) | 96.70%[span_17](start_span)[span_17](end_span) |
| Epoch 4/5 | 0.0845[span_18](start_span)[span_18](end_span) | 97.49%[span_19](start_span)[span_19](end_span) |
| Epoch 5/5 | 0.0676[span_20](start_span)[span_20](end_span) | 97.98%[span_21](start_span)[span_21](end_span) |

- **Final Test Accuracy:** **97.25%**[span_22](start_span)[span_22](end_span)

---

## Files Included
- `Untitled1.ipynb - Colab.pdf` — Complete Google Colab notebook code, training logs, and prediction visualizations[span_23](start_span)[span_23](end_span)[span_24](start_span)[span_24](end_span)[span_25](start_span)[span_25](end_span).

