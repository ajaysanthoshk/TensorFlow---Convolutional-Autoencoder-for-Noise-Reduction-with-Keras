
# Gesture Recognition for Rock-Paper-Scissors using VGG19

## 🎯 Objective
This project builds a robust gesture recognition model for the classic game **Rock-Paper-Scissors** using transfer learning with the pre-trained **VGG19** architecture. The model achieves near-perfect accuracy in classifying hand gestures from images.

---

## 📁 Dataset
**Source:** Rock-Paper-Scissors dataset  
**Split:**  
- **Training:** 1,401 images (rps-final-dataset/train)  
- **Validation:** 350 images (rps-final-dataset/val)  
- **Testing:** 437 images  
**Classes:** Rock, Paper, Scissors  
**Distribution:** Balanced (~33% per class)

---

## 🧠 Methodology

### 1. **Preprocessing**
- Images resized to 224×224×3
- Pixel values normalized to [0,1] (divided by 255)
- Data augmentation applied during training (random flip, rotation, zoom)

### 2. **Model Architecture**
- **Base Model:** Pre-trained VGG19 (ImageNet weights)
- **Modifications:**
  - Flatten layer added after base model
  - Dense output layer with 3 neurons (Softmax activation)
- **Trainable Parameters:** Only the dense layer (75,267 params) – VGG19 layers frozen

### 3. **Training Configuration**
- **Epochs:** 10
- **Batch Size:** 32
- **Optimizer:** Adam
- **Loss Function:** Sparse Categorical Cross-Entropy
- **Callback:** Early Stopping (patience=5)
- **Training Time:** ~8 minutes per epoch

---

## 📊 Results

### **Test Performance**
- **Test Accuracy:** 99.77%
- **Test Loss:** 0.0186

### **Confusion Matrix**
| Actual \ Predicted | Paper | Rock | Scissors |
|--------------------|-------|------|----------|
| **Paper**          | 141   | 0    | 0        |
| **Rock**           | 1     | 145  | 0        |
| **Scissors**       | 0     | 0    | 150     |

*Only 1 misclassification (Rock → Paper)*

### **Classification Report**
| Class     | Precision | Recall | F1-Score | Support |
|-----------|-----------|--------|----------|---------|
| Paper     | 0.99      | 1.00   | 1.00     | 141     |
| Rock      | 1.00      | 0.99   | 1.00     | 146     |
| Scissors  | 1.00      | 1.00   | 1.00     | 150     |
| **Average** | **1.00** | **1.00** | **1.00** | **437** |

---

## 📈 Visualization

### **Loss Curve**
- Training and validation loss decreased steadily
- Validation loss stabilized at ~0.0130 by epoch 10

### **Accuracy Curve**
- Validation accuracy reached **100%** by epoch 7
- Training accuracy also converged to near-perfect levels

---

## 🚀 Deployment
- **Saved Model:** `vgg-rps-final.h5`
- **Pipeline:**  
  - Input: Single hand gesture image  
  - Output: Predicted class (Rock, Paper, Scissors)
- **Tested** on new images (`rps-results` folder) with accurate predictions

---

## ✅ Achievements
- State-of-the-art test accuracy (**99.77%**)
- Efficient transfer learning – reduced training time and resource usage
- Robust to variations in gesture orientation and background

---

## ⚠️ Challenges
- Slight misclassification in Rock class due to feature overlap
- Limited dataset diversity may affect real-world generalization

---

## 🔮 Future Work
- Expand dataset with more gestures, lighting conditions, and backgrounds
- Implement real-time gesture recognition using webcam input
- Optimize model for mobile/edge device deployment
- Explore other architectures (ResNet, EfficientNet) for comparison

---

## 🛠️ Tools & Libraries
- TensorFlow / Keras
- NumPy, Pandas
- Matplotlib, Seaborn
- OpenCV (for image processing)
- Scikit-learn (for evaluation metrics)

---

## 📦 Repository Structure
├── data/
│ ├── train/
│ ├── val/
│ └── test/
├── models/
│ └── vgg-rps-final.h5
├── notebooks/
│ └── gesture_recognition_vgg19.ipynb
├── results/
│ └── predictions/
├── README.md
└── requirements.txt

---

## 👨‍💻 Author
**Ajay Santhosh Kavitha Veeramani**  
*Project completed as part of a deep learning and computer vision course.*

---

## 📜 License
This project is for educational purposes. Dataset sourced from public repositories.

---
.
