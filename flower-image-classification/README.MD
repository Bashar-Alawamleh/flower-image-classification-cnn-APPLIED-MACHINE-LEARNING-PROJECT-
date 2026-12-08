<div align="center">

# 🌸 Flower Image Classification

**Multi-class flower recognition across 5 categories using CNNs & Transfer Learning**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-Metrics-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Status](https://img.shields.io/badge/Status-Completed-2ea44f?style=for-the-badge)](#)

</div>

---

> **Overview:** End-to-end image classification workflow trained on **4,317 flower images** across **daisy**, **dandelion**, **rose**, **sunflower**, and **tulip**, comparing a custom CNN baseline against pretrained transfer learning models (`ResNet50`, `MobileNetV2`, and `EfficientNetB0`).

---

## 🎯 Classes & Dataset Snapshot

| Metric / Detail | Value |
| :--- | :--- |
| **Target Classes (5)** | `daisy` · `dandelion` · `rose` · `sunflower` · `tulip` |
| **Total Images** | 4,317 images |
| **Train / Validation Split** | 3,457 train / 860 validation |
| **Input Resolution** | $224 \times 224$ |
| **Optimizer & Loss** | Adam · Categorical Cross-Entropy |

---

## 🧠 Model Architectures & Techniques

* **Baseline Model:** Custom Convolutional Neural Network (CNN)
* **Transfer Learning & Fine-Tuning:** `ResNet50`, `MobileNetV2`, and `EfficientNetB0`
* **Regularization & Overfitting Controls:** Dropout, L2 regularization, batch normalization, data augmentation, and early stopping
* **Evaluation Suite:** Accuracy, precision, recall, F1-score, and confusion matrix

---

## 📊 Model Comparison

| Model | Approach | Accuracy | Precision | Recall | F1-Score | Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Custom CNN** | Baseline | `TBD` | `TBD` | `TBD` | `TBD` | Baseline benchmark |
| **ResNet50** | Transfer Learning | `TBD` | `TBD` | `TBD` | `TBD` | — |
| **MobileNetV2** | Transfer Learning | `TBD` | `TBD` | `TBD` | `TBD` | Lightweight architecture |
| **EfficientNetB0** | Transfer Learning / Fine-Tuning | `TBD` | `TBD` | `TBD` | `TBD` | Top performer in slides |

> 💡 *Tip:* Replace `TBD` with your exact scores from the notebook and presentation once finalized.

---

## 📁 Project Structure

```text
flower-image-classification/
├── flower_classification.ipynb   # Preprocessing, training, and evaluation
├── presentation.pdf            # Project slides & model comparison
└── README.md                   # Project documentation
