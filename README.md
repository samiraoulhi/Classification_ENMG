# EMG Signal Classification Using Artificial Intelligence

### Final Year Project – Embedded Systems Engineering

**Automatic Classification of Electromyographic (EMG) Signals Using Machine Learning and Deep Learning**

---

## 📌 Project Overview

This project explores the application of Artificial Intelligence techniques for the automatic classification of Electromyographic (EMG) signals.

EMG signals provide valuable information about muscle electrical activity. However, their interpretation is challenging due to their non-stationary nature, variability, and susceptibility to noise.

The main objective is to investigate and implement machine learning and deep learning approaches to classify EMG-related data into four categories:

- **Normal**
- **Mild**
- **Moderate**
- **Severe**

Two classification approaches are implemented and studied:

- Support Vector Machine (SVM)
- Artificial Neural Network (ANN)

The project also includes a theoretical study of advanced classification architectures and an investigation of EMG signal acquisition using an Arduino-based system.

## 🎯 Objectives

- Study the characteristics and challenges of EMG signals.
- Investigate artificial intelligence techniques for EMG classification.
- Implement and evaluate SVM and ANN classifiers.
- Compare classification performance using appropriate evaluation metrics.
- Analyze confusion matrices and classification reports.
- Explore EMG acquisition using Arduino and surface electrodes.
- Study noise sources affecting EMG measurements.

## 🧠 Machine Learning Approaches

### 1. Support Vector Machine (SVM)

A linear Support Vector Machine classifier is implemented using Scikit-learn.

Main characteristics:
- Linear kernel.
- Balanced class weights.
- Regularization parameter optimization.
- Stratified train/test split.
- Cross-validation.
- Confusion matrix and classification report.

### 2. Artificial Neural Network (ANN)

A feedforward neural network is developed using TensorFlow/Keras.

**Network architecture:**

| Layer | Configuration |
|---|---|
| Input | Feature vector |
| Dense 1 | 64 neurons – ReLU |
| Batch Normalization | Enabled |
| Dropout | 0.3 |
| Dense 2 | 32 neurons – ReLU |
| Batch Normalization | Enabled |
| Dropout | 0.3 |
| Dense 3 | 16 neurons – ReLU |
| Output | 4 neurons – Softmax |

**Training configuration:**
- Optimizer: Adam.
- Learning rate: 0.001.
- Loss function: Categorical Cross-Entropy.
- Batch size: 16.
- Maximum epochs: 100.
- Early Stopping to prevent overfitting.

## 📊 Data Preprocessing

The implemented preprocessing steps include:

- Loading CSV datasets using Pandas.
- Handling missing values.
- Converting categorical labels into numerical classes.
- Feature normalization using MinMaxScaler.
- Splitting data into training, validation, and testing sets.

## 📈 Model Evaluation

The models are evaluated using:

- Accuracy.
- Precision.
- Recall.
- F1-score.
- Confusion Matrix.
- Cross-validation scores (SVM).
- Training and validation accuracy/loss curves (ANN).

These metrics help assess the classification performance and identify potential misclassifications between severity levels.

## 📚 Theoretical Study

In addition to the implemented models, the project investigates several approaches discussed in the literature:

**Deep Learning:**
- Deep Neural Networks (DNN).
- Convolutional Neural Networks (CNN).
- Recurrent Neural Networks (RNN).
- Long Short-Term Memory (LSTM).

**Classical Signal Processing:**
- Wavelet Transform (WT).
- Autoregressive Models (AR).
- Time-frequency analysis.

The study also addresses EMG acquisition techniques and noise sources, including electronic noise, motion artifacts, electromagnetic interference, and ECG interference.

## 🔌 Embedded System – EMG Acquisition

An experimental acquisition setup based on Arduino UNO is investigated.

**Hardware components:**
- Arduino UNO.
- EMG sensor based on AD8226.
- Surface electrodes.
- Three-wire connection cable.
- Signal acquisition and visualization setup.

The objective is to investigate the acquisition of muscle electrical activity and the challenges associated with signal measurement.

## 🛠️ Technologies & Tools

| Category | Technologies |
|---|---|
| Programming | Python |
| Machine Learning | Scikit-learn |
| Deep Learning | TensorFlow / Keras |
| Data Processing | NumPy, Pandas |
| Visualization | Matplotlib |
| Development Environment | Google Colab, Jupyter Notebook |
| Embedded Systems | Arduino UNO |
| Hardware | EMG Sensor, Surface Electrodes |

## 📁 Project Structure

```text
EMG-Signal-Classification/
│
├── ANN.ipynb
│   └── Artificial Neural Network implementation
│
├── SVM.ipynb
│   └── Support Vector Machine implementation
│
├── CSV datasets
│
├── Docs/
│   └── Final Year Project Report(mfe & pfe)
│
└── README.md
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/EMG-Signal-Classification.git
cd EMG-Signal-Classification
```

### 2. Install dependencies

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow jupyter
```

### 3. Prepare the datasets

Place the CSV datasets in the `dataset/` directory.

Update the dataset paths in the notebooks according to your local environment.

**Note:** The original notebooks were developed using Google Colab and Google Drive. Dataset files are not included in this repository.

### 4. Run the notebooks

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open and execute:

- `SVM.ipynb`
- `ANN.ipynb`

## 👩‍💻 Author

**Samira OULHI**

Embedded Systems Engineering – ENSTA  
Academic Year: 2023–2024

## 📄 Project Report

The final year project report presents the theoretical background of EMG signal classification, the studied AI architectures, and the experimental investigation of Arduino-based EMG acquisition.

---

*Academic project – Artificial Intelligence, Machine Learning, Deep Learning and Biomedical Signal Processing.*
