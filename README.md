# ✍️ Handwritten Digit Recognition Using KNN

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-KNN-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Test Accuracy](https://img.shields.io/badge/Test%20Accuracy-97%25-brightgreen)

A machine learning project that recognizes handwritten digits (0–9) from the **MNIST** dataset using the **K-Nearest Neighbors (KNN)** algorithm. It covers the full workflow: data exploration, preprocessing, hyperparameter selection, and final evaluation.

![Sample digits from the dataset](images/sample_digits.png)

## 📑 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Methodology](#-methodology)
- [Results](#-results)
- [Future Improvements](#-future-improvements)
- [Contributing](#-contributing)
- [Author](#-author)

## 🔍 Overview

Given a 28 × 28 grayscale image of a handwritten digit, the model predicts which digit it is. This is a **multiclass classification** problem with 10 classes.

The final model reaches about **97% accuracy** on a test set that was not used for training or model selection.

## ✨ Features

- Exploratory data analysis: class balance, sample images, and pixel value distribution
- Data quality checks for missing and duplicate values
- Stratified train / validation / test split
- Comparison of K values from 1 to 19
- Euclidean vs. Manhattan distance comparison
- Analysis of how training set size affects accuracy and prediction time
- Evaluation with a classification report and a confusion matrix

## 📊 Dataset

[MNIST (`mnist_784`)](https://www.openml.org/d/554), loaded from OpenML.

| Property | Value |
|:---|:---|
| Total images | 70,000 |
| Image size | 28 × 28 pixels |
| Features | 784 |
| Classes | 10 (digits 0–9) |
| Pixel range | 0–255 |

The dataset file is not included in the repository because of its size. The notebook downloads it automatically on the first run.

## 🛠 Tech Stack

| Tool | Purpose |
|:---|:---|
| Python | Programming language |
| NumPy, pandas | Data handling |
| Matplotlib, Seaborn | Visualization |
| scikit-learn | Modeling and evaluation |
| Jupyter Notebook | Development environment |

## 📁 Project Structure

```text
handwritten_digit_recognition_using_knn/
├── dataset/              # Created on first run (ignored by Git)
├── images/               # Figures used in this README
├── model/
│   └── Handwritten Digit Recognition Using KNN.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3
- Git
- An internet connection for the first dataset download

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Mahdishahsavany/handwritten_digit_recognition_using_knn.git
cd handwritten_digit_recognition_using_knn

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
```

## 💻 Usage

```bash
jupyter notebook "model/Handwritten Digit Recognition Using KNN.ipynb"
```

Then select **Run → Run All Cells**. A full run takes several minutes, since KNN prediction is computationally expensive. The explanations inside the notebook are written in Persian.

## 🧠 Methodology

1. **Load and inspect** the data.
2. **Explore** class distribution and pixel values.
3. **Normalize** pixel values from 0–255 to 0–1.
4. **Split** the data: 70% train (49,000), 15% validation (10,500), 15% test (10,500).
5. **Select K** and the **distance metric** using the validation set.
6. **Evaluate** the final model on the test set.

## 🏆 Results

**Final model:** `KNeighborsClassifier(n_neighbors=3, metric="euclidean")`

| Metric (Test Set) | Score |
|:---|:---:|
| Accuracy | 0.97 |
| Macro Precision | 0.97 |
| Macro Recall | 0.97 |
| Macro F1-Score | 0.97 |

### Choosing K

K = 3 gave the best validation accuracy (97.0%).

![Model performance for different K values](images/k_values.png)

### Distance Metric (Validation Set)

| Metric | Accuracy |
|:---|:---:|
| **Euclidean** | **97.0%** |
| Manhattan | 96.3% |

### Training Set Size (Validation Set)

| Training samples | Accuracy |
|:---|:---:|
| 7,000 | 93.9% |
| 9,800 | 94.7% |
| 16,333 | 95.4% |
| 49,000 | 97.0% |

More training data improves accuracy, but makes prediction slower.

### Confusion Matrix (Test Set)

![Confusion matrix on the test set](images/confusion_matrix.png)

The most frequent mistakes are predicting **4 as 9** (29 cases) and **2 as 7** (20 cases).

## 🔮 Future Improvements

- Apply PCA to speed up prediction
- Compare with SVM, Random Forest, and CNN models
- Build a simple UI where users can draw a digit and get a prediction

## 🤝 Contributing

Contributions and suggestions are welcome. Fork the repository, create a branch, commit your changes, and open a pull request.

## 👤 Author

**Mahdi Shahsavani**

- 💼 LinkedIn: [linkedin.com/in/Mahdishahsavany](https://www.linkedin.com/in/Mahdishahsavany)
- 🐙 GitHub: [github.com/Mahdishahsavany](https://github.com/Mahdishahsavany)
- 📧 Email: [mahdishahsavany@gmail.com](mailto:mahdishahsavany@gmail.com)

⭐ If you found this project useful, please consider giving it a star!
