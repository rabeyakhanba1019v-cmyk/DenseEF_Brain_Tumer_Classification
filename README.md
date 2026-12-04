# 🧠 DenseEf: Brain Tumor MRI Classification

DenseEf is a deep learning framework for automated multi-class brain tumor classification from MRI images. The model combines EfficientNet-B4 and DenseNet-121 using feature fusion with Squeeze-and-Excitation (SE) attention and an uncertainty-aware learning objective to improve classification performance while providing explainable predictions using Grad-CAM and LIME. fileciteturn0file0L19-L43

---

## 📌 Features

- Dual-backbone architecture
  - EfficientNet-B4
  - DenseNet-121
- SE-based feature fusion
- Composite uncertainty-aware loss
- Explainable AI
  - Grad-CAM
  - LIME
- Five-fold cross validation
- Multi-class MRI brain tumor classification

---

## 📂 Dataset

Brain Tumor MRI Dataset

Classes:

- Glioma
- Meningioma
- Pituitary
- No Tumor

Total Images: **7,200 MRI scans (1,800 per class)**. fileciteturn0file0L137-L143

---

## 🏗 Model Architecture

Pipeline:

MRI Image
↓
Preprocessing & Data Augmentation
↓
EfficientNet-B4
+
DenseNet-121
↓
Feature Concatenation
↓
SE Attention Module
↓
Dropout
↓
Fully Connected Layer
↓
Softmax Classification

---

## 🔬 Training Configuration

- Framework: PyTorch
- GPU: NVIDIA Tesla T4 (Google Colab)
- Optimizer: AdamW
- Learning Rate: 3e-4
- Scheduler: Cosine Annealing
- Batch Size: 32
- Epochs: 8
- Mixed Precision Training (AMP)

fileciteturn0file0L259-L283

---

## 📊 Performance

Overall Test Accuracy

**99.58%**

| Class | Precision | Recall | F1-score |
|--------|-----------|---------|----------|
| Glioma | 100% | 98.33% | 99.15% |
| Meningioma | 98.90% | 100% | 99.44% |
| No Tumor | 99.44% | 100% | 99.72% |
| Pituitary | 100% | 100% | 100% |

fileciteturn0file0L314-L352

---

## 📈 Evaluation

- Accuracy
- Precision
- Recall
- F1-score
- ROC Curve
- Confusion Matrix
- Five-fold Cross Validation
- t-SNE Visualization
- Grad-CAM
- LIME

---

## 🛠 Technologies

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- OpenCV
- Scikit-learn
- Matplotlib
- Grad-CAM
- LIME

---

## 📁 Repository Structure

```
Braintumer_classification.ipynb
```

---

## 🚀 Future Improvements

- Patient-level evaluation
- External validation
- Model calibration
- Transformer-based comparison
- Clinical deployment
- Lightweight inference

fileciteturn0file0L439-L535

---

## 📖 Citation

If you use this repository in your research, please cite:

**DenseEf: An Ensemble Deep Learning Model for Brain Tumor Classification using MRI**

---

## 👨‍💻 Authors

- Md. Mijanur Rahman
- Rabeya Khan Tasnuva
- Hasan Mahamud Nion
- Sadia Afroz Munni
- Kanis Mariam Modina
- Md. Rezaul Karim Khan

fileciteturn0file0L2-L16

---

## 📄 License

This repository is intended for research and educational purposes.
