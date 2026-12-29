# 🧠 MRI Brain Tumor Detection Using CNN

## 📌 Project Overview

MRI Brain Tumor Detection is a deep learning-based image classification project that uses a **Convolutional Neural Network (CNN)** to detect and classify brain tumors from MRI images.

The model analyzes MRI scans and classifies them into four categories: Glioma, Meningioma, Pituitary Tumor, and No Tumor.

The primary objective of this project is to explore how deep learning and medical image processing can support automated brain MRI image classification.

## 🎯 Objectives

- Develop a CNN model for brain MRI image classification.
- Classify MRI images into four different categories.
- Apply image preprocessing and data augmentation.
- Evaluate model performance using classification metrics.
- Build a foundation for AI-assisted medical image analysis.

## 🗂️ Dataset

The dataset consists of four classes:

| Class | Description |
|---|---|
| Glioma | Glioma brain tumor |
| Meningioma | Meningioma brain tumor |
| No Tumor | MRI scan without a detected tumor |
| Pituitary | Pituitary brain tumor |

**Dataset distribution:**
- Training: 1,400 images per class.
- Testing: 400 images per class.
- Total training images: 5,600.
- Total testing images: 1,600.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Deep Learning:** TensorFlow / Keras
- **Libraries:** NumPy, Pandas, Matplotlib
- **Image Processing:** OpenCV / PIL
- **Model:** Convolutional Neural Network (CNN)
- **Environment:** Jupyter Notebook / Google Colab

## ⚙️ Project Workflow

1. Dataset Collection
2. Image Preprocessing
3. Image Resizing to 224 × 224 pixels
4. Data Augmentation
5. CNN Model Development
6. Model Training
7. Model Evaluation
8. Brain Tumor Classification

## 🧠 CNN Architecture

The model uses a Convolutional Neural Network with:

- Convolutional Layers
- Batch Normalization
- ReLU Activation
- Max Pooling Layers
- Dropout Layers
- Fully Connected Layers
- Softmax Output Layer

**Input Image Size:** 224 × 224 × 3

**Output Classes:** 4

## 📊 Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Score

These metrics help evaluate the classification performance across all four categories.

## 📁 Project Structure

```text
MRI-Brain-Tumor-Detection/
│
├── dataset/
│   ├── Training/
│   └── Testing/
│
├── notebooks/
│   └── MRI_Brain_Tumor_CNN.ipynb
│
├── models/
│   └── model.h5
│
├── outputs/
│   ├── confusion_matrix.png
│   └── training_results.png
│
├── requirements.txt
├── README.md
└── .gitignore
```

*Adjust the folder names according to your actual project structure.*

## 🚀 Installation and Usage

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/MRI-Brain-Tumor-Detection.git
```

### 2. Navigate to the Project

```bash
cd MRI-Brain-Tumor-Detection
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Project

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Run the notebook cells to preprocess the MRI images, train the CNN model, and evaluate its performance.

## 🔮 Future Enhancements

- Improve model accuracy through hyperparameter tuning.
- Experiment with transfer learning architectures such as ResNet and EfficientNet.
- Develop a web application for MRI image classification.
- Integrate explainable AI techniques such as Grad-CAM.
- Optimize the model for faster predictions.

## ⚠️ Disclaimer

This project is developed for educational and research purposes only. It is not intended to replace professional medical diagnosis or clinical decision-making.

## 👩‍💻 Author

**Lalitha Velduti**

B.Tech – Computer Science and Engineering

**Interests:** Artificial Intelligence, Machine Learning, Deep Learning, and Natural Language Processing.

- GitHub: https://github.com/lalli1194
- LinkedIn: https://www.linkedin.com/in/lalithavelduti/

---

⭐ If you find this project interesting, consider giving this repository a star!
