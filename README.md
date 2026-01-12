---

# AlexNet Implementation in Keras (TensorFlow)

This repository contains a **correct, from-scratch implementation of the AlexNet convolutional neural network** using the **Keras Sequential API (TensorFlow backend)**.
The implementation is architecturally faithful to the original AlexNet paper (Krizhevsky et al., 2012), with necessary adjustments for modern deep learning frameworks.

---

##  Overview

**AlexNet** is a landmark deep convolutional neural network that won the **ImageNet Large Scale Visual Recognition Challenge (ILSVRC) 2012**, marking the beginning of modern deep learning in computer vision.

Key contributions of AlexNet include:

* Deep convolutional architecture
* ReLU activations instead of sigmoid/tanh
* Use of dropout to reduce overfitting
* Large convolutional kernels in early layers
* GPU-accelerated training

---

##  Architecture Summary

| Layer Type | Configuration                  |
| ---------- | ------------------------------ |
| Input      | 227 × 227 × 3 RGB image        |
| Conv1      | 96 filters, 11×11, stride 4    |
| MaxPool    | 3×3, stride 2                  |
| Conv2      | 256 filters, 5×5, padding same |
| MaxPool    | 3×3, stride 2                  |
| Conv3      | 384 filters, 3×3               |
| Conv4      | 384 filters, 3×3               |
| Conv5      | 256 filters, 3×3               |
| MaxPool    | 3×3, stride 2                  |
| FC1        | 4096 neurons + Dropout         |
| FC2        | 4096 neurons + Dropout         |
| Output     | Softmax (17 classes)           |

---

## 📂 Project Structure

```
alexnet/
│
├── alexnet.py        # Model definition
├── README.md         # Project documentation
└── requirements.txt # Dependencies
```

---

##  Requirements

* Python 3.8+
* TensorFlow 2.x
* Keras (included with TensorFlow)
* NumPy

Install dependencies:

```bash
pip install tensorflow numpy
```

---

##  Model Implementation

The model is implemented using **Keras Sequential API** and includes:

* Proper kernel size hierarchy (`11 → 5 → 3`)
* Correct padding to prevent spatial collapse
* Dropout applied only in fully connected layers
* No invalid assumptions about tensor shapes
* Fully compatible with `model.summary()`

---

##  Compilation Details

* **Optimizer:** Stochastic Gradient Descent (SGD)
* **Learning Rate:** 0.01
* **Momentum:** 0.9
* **Loss Function:** Categorical Crossentropy
* **Metrics:** Accuracy

---

##  Output Classes

The final dense layer outputs predictions for **17 classes**, using a **softmax activation**.

You can modify the number of output classes by changing:

```python
Dense(NUM_CLASSES, activation='softmax')
```

---

##  Important Notes

* This implementation is intended for **learning and architectural understanding**.
* Original AlexNet used **Local Response Normalization (LRN)**, which is omitted here as it is obsolete in modern practice.
* Batch Normalization is intentionally excluded to preserve architectural fidelity.
* AlexNet is computationally heavy compared to modern CNNs (e.g., ResNet, EfficientNet).

---

##  Reference

> Krizhevsky, A., Sutskever, I., & Hinton, G. E. (2012).
> *ImageNet Classification with Deep Convolutional Neural Networks.*
> Advances in Neural Information Processing Systems (NeurIPS).

---

##  Use Cases

* Understanding classical CNN architectures
* Academic study of deep learning history
* Baseline experimentation
* Portfolio and educational projects

---

##  License

This project is provided for **educational purposes**.
You are free to use, modify, and distribute it with proper attribution.

---
