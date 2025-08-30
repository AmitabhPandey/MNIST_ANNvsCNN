# MNIST Digit Classification (ANN vs CNN)

## 📌 Overview
This project implements and compares two neural network architectures on the MNIST dataset of handwritten digits:
1. **Artificial Neural Network (ANN)** – a fully connected baseline model.
2. **Convolutional Neural Network (CNN)** – a convolution-based model that better captures spatial features.

The goal is to highlight how CNNs significantly outperform ANNs on image classification tasks.

---

## 📊 Dataset
- **MNIST** dataset  
- 60,000 training images, 10,000 test images  
- Each image: 28x28 grayscale, labeled 0–9  

---

## 🏗️ Models
- **ANN**: 5 dense layers with ReLU activations.  
- **CNN**: 2 convolutional + pooling layers, followed by fully connected layers.  

Both models are trained with cross-entropy loss and the Adam optimizer.

---

## ⚙️ Training & Evaluation
- Accuracy and loss are tracked during training.  
- Evaluation performed on the held-out test set.  
- Results show CNN achieves significantly higher test accuracy than the ANN baseline.  

---

## 📈 Results (Typical Ranges)
- **ANN Test Accuracy**: ~92–95%  
- **CNN Test Accuracy**: ~97–99%  

---

## ▶️ How to Run
1. Clone the repo:
   ```bash
   git clone <repo_url>
   cd mnist-ann-vs-cnn
   jupyter notebook notebooks/mnist_ann.ipynb
   jupyter notebook notebooks/mnist_cnn.ipynb
   
Launch Jupyter and run the notebooks:
