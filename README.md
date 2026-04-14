# Predicting Entrepreneurial Tendencies in University Students of Bangladesh: A Machine Learning Approach

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Conference](https://img.shields.io/badge/Conference-ECCE%202025-red)](https://ieeexplore.ieee.org/abstract/document/11014042)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0%2B-orange)](https://scikit-learn.org)

## 📋 Overview

This repository contains the implementation and documentation for a machine learning framework designed to predict entrepreneurial tendencies among university students in Bangladesh. The project leverages academic, demographic, and behavioral data to build and compare multiple classification models, with integrated explainable AI techniques (LIME) to interpret key factors influencing entrepreneurial intention.

This research was presented at the **International Conference on Electrical, Computer and Communication Engineering (ECCE 2025)** and published in IEEE proceedings.

### 🎯 Key Contributions

- **Comprehensive ML Framework**: Comparative analysis of 6+ classification algorithms
- **Explainable AI Integration**: LIME-based interpretation for model transparency
- **Survey-Based Dataset**: Real data from Bangladesh university students (5048 responses)
- **High Performance**: Achieved optimal accuracy with multiple models
- **Reproducible Research**: Complete pipeline from preprocessing to evaluation

**Published Paper**: [IEEE Xplore - ECCE 2025](https://ieeexplore.ieee.org/abstract/document/11014042)

---

## 📊 Methodology

### 1. Data Preprocessing
- Survey data cleaning and normalization
- Handling missing values and outliers
- Feature engineering from academic, demographic, and behavioral data
- Balanced data splitting (70% training, 30% testing with stratification)

### 2. Model Development & Comparison
Multiple classification algorithms evaluated:
- **Logistic Regression** - Baseline linear classifier
- **Decision Trees** - Interpretable tree-based model
- **Random Forest** - Ensemble method
- **Support Vector Machines (SVM)** - Non-linear classification
- **Gradient Boosting (XGBoost)** - Advanced ensemble method
- **Neural Networks** - Deep learning approach

### 3. Model Evaluation
Comprehensive evaluation metrics:
- **Classification Metrics**: Accuracy, Precision, Recall, F1-Score
- **Probabilistic Metrics**: ROC-AUC, Log Loss
- **Cross-Validation**: 5-Fold cross-validation for robustness
- **Performance Analysis**: Confusion matrices, classification reports

### 4. Explainability & Interpretability
- **LIME (Local Interpretable Model-agnostic Explanations)**: Feature-level explanations
- **Feature Importance Analysis**: Global model interpretability
- **Decision Boundary Visualization**: Understanding model decisions

---

## 🛠️ Technologies & Tools

| Category | Tools & Libraries |
|----------|-------------------|
| **Programming Language** | Python 3.8+ |
| **Data Processing** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Machine Learning** | scikit-learn, XGBoost |
| **Explainability** | LIME |
| **Jupyter Environment** | Jupyter Notebook, Google Colab |
| **Version Control** | Git, GitHub |

---

## 📁 Repository Structure

```
entrepreneurial-tendencies-prediction-ml/
│
├── data/                                    # Dataset files
│   ├── 5048_Dataset.csv                   # Raw survey data (5048 samples)
│   └── README.md                          # Data documentation
│
├── notebooks/                              # Analysis & experimentation
│   ├── 01_data_exploration.ipynb          # EDA and descriptive statistics
│   ├── 02_data_preprocessing.ipynb        # Cleaning, encoding, scaling
│   ├── 03_model_training.ipynb            # Model development & tuning
│   ├── 04_model_evaluation.ipynb          # Performance metrics & comparison
│   └── 05_explainability_analysis.ipynb   # LIME & feature importance
│
├── src/                                    # Reusable source code
│   ├── __init__.py                        # Package initialization
│   ├── preprocessing.py                   # Data preprocessing utilities
│   ├── models.py                          # Model training functions
│   ├── evaluation.py                      # Evaluation metrics & visualization
│   └── utils.py                           # General utility functions
│
├── models/                                 # Trained model artifacts
│   ├── logistic_regression.pkl            # Saved models
│   ├── random_forest.pkl
│   ├── svm.pkl
│   ├── xgboost.pkl
│   └── best_model.pkl                     # Best performing model
│
├── results/                                # Output & visualizations
│   ├── confusion_matrices/                # Confusion matrix plots
│   ├── roc_curves/                        # ROC-AUC curves
│   ├── feature_importance/                # Feature importance visualizations
│   ├── lime_explanations/                 # LIME-based explanations
│   └── model_comparison.csv               # Performance metrics summary
│
├── README.md                              # This file
├── requirements.txt                       # Python dependencies
├── .gitignore                            # Git ignore rules
└── LICENSE                               # MIT License
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Git
- Jupyter Notebook or Google Colab access

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/garodiaa/entrepreneurial-tendencies-prediction-ml.git
   cd entrepreneurial-tendencies-prediction-ml
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   # On Windows
   python -m venv venv
   venv\Scripts\activate
   
   # On macOS/Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

### Running the Project

#### Option 1: Local Jupyter Notebook

```bash
jupyter notebook
```

Then open the notebooks in the `notebooks/` folder in this sequence:

1. `01_data_exploration.ipynb` - Explore and understand the dataset
2. `02_data_preprocessing.ipynb` - Clean and prepare data
3. `03_model_training.ipynb` - Train all models
4. `04_model_evaluation.ipynb` - Evaluate and compare performance
5. `05_explainability_analysis.ipynb` - Interpret model decisions

#### Option 2: Google Colab

1. Upload the repository to your Google Drive
2. Open Google Colab: https://colab.research.google.com
3. Upload each notebook
4. Mount Google Drive and set up the path:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```
5. Run cells sequentially

---


## 📖 Citation

If you use this project or findings in your research, please cite it as:

```bibtex
@INPROCEEDINGS{11014042,
  author={Garodia, Sourav and Raiyan, Imran Forhad and Khan Mojlish, Nafian and Hasan, Md. Firoz},
  booktitle={2025 International Conference on Electrical, Computer and Communication Engineering (ECCE)}, 
  title={Predicting Entrepreneurial Tendencies in University Students of Bangladesh: A Machine Learning Approach}, 
  year={2025},
  volume={},
  number={},
  pages={1-6},
  keywords={Electric potential;Accuracy;Machine learning algorithms;Explainable AI;Decision making;Supervised learning;Entrepreneurship;Predictive models;Prediction algorithms;Random forests;Entrepreneurial Tendencies;Cross Validation;Machine learning;Classification Models;Explainable AI},
  doi={10.1109/ECCE64574.2025.11014042}}
```

**Paper Link**: [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11014042)

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for full details.

**Summary**: You are free to use, modify, and distribute this project for personal or commercial purposes, provided proper attribution is given.

---

## 🤝 Contributing

We welcome contributions! Whether it's bug fixes, feature enhancements, or improvements to documentation:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📧 Contact & Support

For questions, suggestions, or collaboration inquiries:
- Open an **Issue** in this repository
- Reach out to the authors directly
- Check the paper for author contact information