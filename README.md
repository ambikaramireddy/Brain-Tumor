# 🧠 Brain Tumor Detection using CNN

A Deep Learning-based Brain Tumor Detection System using **Python, TensorFlow, and CNN** that predicts whether a brain MRI scan contains a tumor or not.
The system also provides **health precautions and suggestions** based on the prediction result.

---

## 📌 Project Overview

This project uses a **Convolutional Neural Network (CNN)** to classify MRI brain scan images into:

* ✅ **No Tumor**
* ❌ **Tumor Detected**

The model is trained using MRI image datasets and performs image preprocessing, training, prediction, and visualization.

---

## 🚀 Features

* MRI Image Classification using CNN
* Image Preprocessing & Augmentation
* Tumor / No Tumor Prediction
* Health Suggestions & Precautions
* Accuracy & Loss Graph Visualization
* Confusion Matrix & Classification Report
* TensorFlow + OpenCV Implementation

---

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* OpenCV
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 📂 Dataset Structure

```bash
Brain-Tumor-Detection-master/
│
├── train/
│   ├── yes/
│   └── no/
│
├── test/
│   ├── yes/
│   └── no/
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/brain-tumor-detection.git
cd brain-tumor-detection
```

---

### 2️⃣ Create Conda Environment

```bash
conda create -n tumor_env python=3.10
conda activate tumor_env
```

---

### 3️⃣ Install Required Packages

```bash
pip install tensorflow numpy matplotlib seaborn scikit-learn opencv-python
```

---

## ▶️ Run the Project

Open Jupyter Notebook:

```bash
jupyter notebook
```

Run the Python notebook or script.

---

## 🧠 CNN Architecture

The CNN model contains:

* Conv2D Layers
* MaxPooling Layers
* Flatten Layer
* Dense Layers
* Dropout Layer

The output layer uses:

```python
Dense(1, activation='sigmoid')
```

for binary classification.

---

## 📊 Model Evaluation

The model displays:

* Training Accuracy
* Validation Accuracy
* Training Loss
* Validation Loss
* Confusion Matrix
* Classification Report

---

## 🔍 Prediction Output

### ✅ No Tumor

```text
Prediction: No Tumor

✅ Stay Healthy:
1. Maintain a balanced diet.
2. Get regular health check-ups.
3. Stay active and manage stress.
4. Avoid exposure to harmful radiation.
```

---

### ❌ Tumor Detected

```text
Prediction: Tumor Detected

🧠 Precautions:
1. Consult a neurologist immediately.
2. Get an MRI scan.
3. Avoid stress and get proper sleep.
4. Follow up regularly with your doctor.
```

---

## 📸 Output Screens

* Dataset Loading
* Model Training
* Accuracy Graph
* Loss Graph
* Confusion Matrix
* MRI Prediction Result

---

## 📈 Future Enhancements

* Add GUI using Streamlit
* Real-time MRI Upload
* Multi-class Tumor Classification
* Deploy using Flask / Streamlit
* Add Medical Report Generation

---

## 🤝 Contributing

Contributions are welcome!
Feel free to fork the repository and submit pull requests.

---

## 📄 License

This project is developed for educational and research purposes.

---

## 👩‍💻 Author

**Ambika Ramireddy**
B.Tech CSE (Data Science)

GitHub: [https://github.com/your-username](https://github.com/your-username)
