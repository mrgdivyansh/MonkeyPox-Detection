# 🧬 Monkeypox Detection using Vision Transformer (ViT)

A Deep Learning project for automated Monkeypox skin lesion classification using Vision Transformers (ViT) and PyTorch. This project leverages transfer learning, image augmentation, and fold-wise evaluation to improve classification performance on medical imaging datasets.

---

# 🚀 Project Overview

This project aims to detect and classify Monkeypox skin lesions using a Vision Transformer-based deep learning model trained on medical image datasets. The implementation focuses on improving accuracy, generalization, and robustness through:

- Vision Transformer (ViT)
- Data Augmentation
- Transfer Learning
- Fold-wise Cross Validation
- Performance Visualization

---

# 🛠️ Tech Stack

- Python
- PyTorch
- Transformers (Hugging Face)
- Torchvision
- NumPy
- Matplotlib
- PIL
- Kaggle Notebook Environment

---

# 📂 Dataset

Dataset used:
- Mpox Skin Lesion Dataset (MSLD)

The dataset contains:
- Original Images
- Augmented Images
- Train / Validation / Test Splits
- Multiple folds for evaluation

---

# 🧠 Model Architecture

The project uses:

- Vision Transformer (ViTForImageClassification)
- Pretrained transformer-based image encoder
- Fine-tuning on Monkeypox lesion images

Key features:
- Attention-based feature extraction
- Better global context understanding
- Improved classification performance over traditional CNNs

---

# ⚙️ Features Implemented

✅ Custom PyTorch Dataset Class  
✅ Data Preprocessing & Transformations  
✅ Data Augmentation Integration  
✅ Fold-wise Training & Evaluation  
✅ Accuracy Tracking  
✅ Visualization of Results  
✅ GPU Training Support  
✅ Transfer Learning with ViT  

---

# 📈 Results

## Fold-wise Accuracy

| Fold | Accuracy |
|------|----------|
| Fold 1 | 85.14% |
| Fold 2 | 85.37% |
| Fold 3 | 87.50% |
| Fold 4 | 85.19% |
| Fold 5 | 95.24% |

### 📊 Average Accuracy
88.89%

---

# 📊 Performance Visualization

The project includes:
- Fold-wise accuracy graphs
- Accuracy comparison plots
- Model evaluation metrics

---

# ▶️ How to Run

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/your-repo-name.git
```

## 2️⃣ Install Dependencies

```bash
pip install transformers torchvision datasets tqdm
```

## 3️⃣ Run Notebook

Open the notebook:

```bash
monkeypox-detection-vit.ipynb
```

and execute all cells.

---

# 📌 Future Improvements

- Web Deployment using Flask/Streamlit
- Grad-CAM Visualization
- Hyperparameter Optimization
- Multi-class Skin Disease Detection
- Model Quantization for Faster Inference

---

# 👨‍💻 Author

Divyansh Gupta

- GitHub: https://github.com/mrgdivyansh
- LinkedIn: https://www.linkedin.com/in/divyanshgupta-dev

---

# ⭐ If you found this project useful, consider giving it a star!
