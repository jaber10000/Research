# 🔬 Research & Academic Projects

Welcome to my **Research Repository**.

This repository contains my research projects, academic works, implementations, experiments, source code, research papers, and supporting materials in **Artificial Intelligence, Machine Learning, Deep Learning, Natural Language Processing, Computer Vision, Federated Learning, Privacy-Preserving AI, and Explainable AI**.

Each project is organized by research topic and includes its corresponding research paper/report, source code, notebooks, experiments, results, and documentation where available.

---

## 👨‍💻 About My Research

My research interests focus on developing practical, reliable, explainable, and responsible AI systems, particularly in areas where privacy, interpretability, distributed learning, and low-resource language processing are important.

### Major Research Interests

- 🤖 Artificial Intelligence & Machine Learning
- 🧠 Deep Learning
- 🏥 Medical Artificial Intelligence
- 🔐 Privacy-Preserving AI
- 🌐 Federated Learning
- 👁️ Computer Vision
- 📝 Natural Language Processing
- 🇧🇩 Bengali/Bangla NLP
- 🚨 Fake News & Misinformation Detection
- 🔍 Explainable AI (XAI)
- 🧩 Multi-Task Learning
- 🧬 Medical Image Analysis

---

# 📚 Research Projects

## 1. 🧠 Privacy-Preserving Explainable Federated Transfer Learning Framework for Brain Tumor Segmentation in Distributed Healthcare Systems

### Research Area
**Federated Learning · Medical Imaging · Computer Vision · Privacy-Preserving AI · Deep Learning**

### Overview
Investigates a privacy-preserving federated learning framework for brain tumor segmentation from MRI images in distributed healthcare environments.

The research explores collaborative model training without centralizing sensitive healthcare data and compares centralized and federated learning under IID and Non-IID data distributions.

### Key Objectives
- Develop a deep learning framework for brain tumor segmentation.
- Investigate federated learning for distributed medical image analysis.
- Compare centralized and federated learning approaches.
- Study model performance under IID and Non-IID data distributions.
- Investigate privacy-preserving collaborative healthcare learning.

### Models & Techniques
- CNN-based U-Net
- Transformer-based U-Net
- Federated Learning
- FedAvg
- Centralized Learning
- IID / Non-IID Learning
- MRI Image Processing
- Medical Image Segmentation

### Data Processing
- Image resizing and normalization
- Duplicate removal
- Binary mask preparation
- Dataset partitioning
- Client-based data distribution

### Evaluation Metrics
- Dice Score
- Intersection over Union (IoU)
- Precision
- Recall
- F1-Score

### Technologies
`Python` `TensorFlow/Keras` `CNN` `U-Net` `Transformer` `Federated Learning`

---

## 2. 📰 An Explainable Hybrid Deep Learning Framework for Bangla Fake News Detection Using Transformer-Based Language Models

### Research Area
**Natural Language Processing · Bangla NLP · Fake News Detection · Transformer Models · Explainable AI**

### Overview
Focuses on developing an explainable Bangla fake news detection framework using transformer-based language models and hybrid machine learning approaches.

The research investigates contextual language representations and incorporates Explainable AI to understand why a particular news article is classified as fake or authentic.

### Research Objectives
- Develop a Bangla fake news detection system.
- Investigate transformer-based language models for Bangla NLP.
- Compare transformers with traditional machine learning approaches.
- Improve classification using hybrid approaches.
- Incorporate Explainable AI into fake news detection.

### Dataset
**BanFakeNews Dataset**

Includes:
- Article ID
- News domain
- Publication date
- Category
- Headline
- Content
- Fake/Authentic label

### Models & Techniques

**Traditional Machine Learning**
- Logistic Regression
- Linear SVM
- Random Forest
- LightGBM
- XGBoost
- Multinomial Naive Bayes

**Transformer Models**
- Bangla-BERT
- XLM-RoBERTa

**Explainable AI**
- LIME (Local Interpretable Model-Agnostic Explanations)

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- ROC Curve

### Technologies
`Python` `Scikit-learn` `Transformers` `Bangla-BERT` `XLM-RoBERTa` `NLP` `LIME`

---

## 3. 🇧🇩 Category-Guided Intelligence: An Explainable Multi-Task Framework for Bengali Fake News Detection

### Research Area
**Bengali NLP · Fake News Detection · Multi-Task Learning · Transformer Models · Explainable AI**

### Overview
Investigates an explainable, category-aware framework for Bengali fake news detection.

The proposed framework combines contextual language representations, sequential modeling, attention mechanisms, and category-aware multi-task learning to improve misinformation classification.

### Dataset
A Bengali fake-news dataset containing:
- Original records: **11,839**
- Retained instances after preprocessing: **10,436**

Dataset features:
- Category
- Headline
- Location
- Content
- Label

### Research Objectives
- Develop a Bengali misinformation detection framework.
- Establish traditional machine learning baselines.
- Evaluate BanglaBERT as a contextual baseline.
- Develop a Category-Aware Hybrid Transformer.
- Integrate category information through multi-task learning.
- Perform hyperparameter optimization and ablation studies.
- Apply Explainable AI techniques.
- Conduct detailed error analysis.

### Baseline Models
- Logistic Regression
- Linear SVM
- XGBoost
- BanglaBERT

### Proposed Framework
- BanglaBERT
- BiLSTM
- Attention Mechanism
- Category-Aware Learning
- Multi-Task Learning

### Explainable AI
- LIME
- SHAP
- Attention Visualization

### Experimental Analysis
- Accuracy, Precision, Recall and F1-Score
- AUC
- Five-fold Cross-Validation
- Ablation Study
- Error Analysis
- False Positive / False Negative Analysis
- Category-wise Error Analysis

### Technologies
`Python` `PyTorch/TensorFlow` `BanglaBERT` `BiLSTM` `Transformers` `LIME` `SHAP`

---

## 4. 🏥 Privacy-Preserving Colorectal Cancer Detection

### Research Area
**Federated Learning · Medical AI · Deep Learning · Privacy-Preserving AI**

### Overview
Explores the application of federated learning for colorectal cancer detection in privacy-preserving healthcare environments.

The research investigates collaborative machine learning across distributed healthcare institutions without requiring sensitive patient data to be centralized.

### Key Concepts
- Federated Learning
- Privacy-Preserving Machine Learning
- Medical AI
- Deep Learning
- Distributed Healthcare Data
- FedAvg

### Research Direction

```text
Healthcare Institution A ──┐
Healthcare Institution B ──┼──→ Federated Server
Healthcare Institution C ──┘          ↓
                                  Global Model
                                       ↓
                                Updated Model
```

---

## 5. 🏥 Privacy-Preserving Federated Learning Framework for Primary Pancreatic Malignancy Detection

### Research Area
**Federated Learning · Medical AI · Privacy-Preserving Machine Learning**

### Overview
Investigates a privacy-preserving federated learning framework for primary pancreatic malignancy detection using structured clinical data from the **SEER dataset**.

The framework enables multiple healthcare institutions to collaboratively train deep learning models without sharing sensitive patient records.

### Research Objectives
- Develop a pancreatic malignancy detection framework.
- Enable collaborative learning across healthcare institutions.
- Preserve patient confidentiality during model training.
- Compare centralized and federated learning performance.
- Evaluate effectiveness in distributed healthcare environments.

### Models & Techniques
- Artificial Neural Network (ANN)
- Federated Learning
- FedAvg Aggregation
- Flower Framework
- Centralized Learning
- Distributed Healthcare AI
- Binary Classification

### Data Processing
- Missing Value Handling
- Label Encoding
- Feature Selection
- Data Normalization
- Class Balancing
- SEER Clinical Data Processing
- Client-wise Data Distribution
- Train/Test Splitting

### Federated Learning Workflow

```text
Global Model
     ↓
Distribute to Clients
     ↓
Local Model Training
     ↓
Model Weight Updates
     ↓
FedAvg Aggregation
     ↓
Updated Global Model
     ↓
Repeat
```

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- Confusion Matrix
- Loss Analysis

### Technologies
`Python` `TensorFlow` `Keras` `Federated Learning` `Flower` `ANN` `FedAvg` `Scikit-Learn`

---

## 6. 🔬 Ensemble Deep Learning Approach for Leukemia Stage Classification

### Research Area
**Medical Image Analysis · Deep Learning · Computer Vision · Ensemble Learning · Explainable AI**

### Overview
Investigates an ensemble deep learning framework for leukemia stage classification from microscopic Peripheral Blood Smear (PBS) images.

The framework combines **ResNet18 and VGG16** through an ensemble learning strategy to classify four leukemia stages.

### Classification Categories
- Benign
- Early Pre-B
- Pre-B
- Pro-B

### Research Objectives
- Develop an ensemble deep learning framework for leukemia staging.
- Classify four leukemia stages from PBS images.
- Improve performance through model fusion.
- Address class imbalance.
- Enhance interpretability using Explainable AI.
- Compare against CNN baseline architectures.

### Models & Techniques
- ResNet18
- VGG16
- Ensemble Learning
- Soft Voting
- Guided Backpropagation
- Data Augmentation
- Weighted Random Sampling

### Data Processing
- Image Resizing (224×224)
- Image Normalization
- Data Augmentation
- Class Balancing
- Oversampling
- WeightedRandomSampler
- Noise Reduction
- Train / Validation / Test Splitting

### Explainable AI
**Guided Backpropagation (GBP)** is used to generate saliency maps highlighting influential cellular regions contributing to model predictions.

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

### Technologies
`Python` `PyTorch` `ResNet18` `VGG16` `Ensemble Learning` `Computer Vision` `Guided Backpropagation`

---

## 7. 🩺 Reliability-Aware Hybrid Deep Learning Framework for Breast Ultrasound Image Classification

### Research Area
**Medical AI · Breast Ultrasound Analysis · Computer Vision · Deep Learning · Model Calibration · Uncertainty Estimation**

### Overview

This research investigates a reliability-aware deep learning framework for automated breast ultrasound image classification using the **BUSI (Breast Ultrasound Images) dataset**.

The framework explores transfer learning with EfficientNetB0 and MobileNetV3Small to classify ultrasound images into three categories: Benign, Malignant, and Normal.

Beyond conventional classification, the research focuses on model reliability through probability calibration, predictive uncertainty estimation, selective prediction, and robustness evaluation under different image-quality conditions.

### Research Objectives
- Develop an automated breast ultrasound classification framework.
- Investigate transfer learning using modern CNN architectures.
- Address class imbalance through training-only oversampling.
- Improve prediction reliability through temperature scaling.
- Estimate predictive uncertainty using entropy.
- Investigate confidence-based selective prediction.
- Evaluate robustness against image-quality variations.
- Compare individual model performance and ensemble configurations.

### Dataset

**BUSI Breast Ultrasound Dataset**

Classification categories:
- Benign
- Malignant
- Normal

### Models & Techniques

**Deep Learning Architectures**
- EfficientNetB0
- MobileNetV3Small
- Transfer Learning
- Fine-Tuning
- Global Average Pooling
- Softmax Classification

**Data Processing**
- Image Resizing (256×256)
- Grayscale-to-RGB Conversion
- Black Border Cropping
- Duplicate Image Detection
- Perceptual Hashing (pHash)
- Stratified Group-wise Data Splitting
- Training-only Class Oversampling
- Data Augmentation

**Reliability & Uncertainty**
- Temperature Scaling
- Predictive Entropy
- Confidence-Based Selective Prediction
- Risk-Coverage Analysis
- Expected Calibration Error (ECE)
- Brier Score
- Negative Log-Likelihood (NLL)

### Robustness Evaluation

The framework evaluates classification reliability under different image-quality conditions:

- Gaussian Noise
- Speckle Noise
- Gaussian Blur
- Brightness Variations
- Contrast Variations

### Experimental Results

**Held-Out Test Performance**

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 84.82% |
| Macro Precision | 81.86% |
| Macro Recall | 87.94% |
| Macro F1-Score | 83.91% |
| Macro ROC-AUC (OVR) | 95.93% |
| Malignant Recall | 88.89% |

**Additional Reliability Analysis**
- Temperature scaling for probability calibration.
- Predictive entropy for uncertainty estimation.
- Confidence-based selective prediction.
- Risk-coverage evaluation.
- Image-quality robustness experiments.
- Model comparison and ablation analysis.

### Technologies
`Python` `TensorFlow` `Keras` `EfficientNetB0` `MobileNetV3Small` `OpenCV` `NumPy` `Pandas` `Scikit-learn` `Matplotlib`

### Live Demo

[🔗 Breast Ultrasound AI Classification System](https://breastcancerai-kloj.onrender.com/)

**Research Note:** This is a research prototype, not a standalone clinical diagnostic system. The implemented notebook uses segmentation-free image classification and does not use segmentation masks.

---

# 🧪 Research Methodology

Across my research projects, I follow a structured experimental workflow:

```text
Research Problem
       ↓
Literature Review
       ↓
Dataset Collection
       ↓
Data Quality Assessment
       ↓
Data Preprocessing
       ↓
Baseline Development
       ↓
Model Development
       ↓
Hyperparameter Optimization
       ↓
Experimental Evaluation
       ↓
Explainability / Reliability Analysis
       ↓
Ablation & Error Analysis
       ↓
Results & Discussion
       ↓
Research Documentation
```

---

# 🛠️ Technologies & Tools

### Programming Languages
- Python
- SQL
- C

### Machine Learning
- Scikit-learn
- Pandas
- NumPy

### Deep Learning
- TensorFlow
- Keras
- PyTorch

### Natural Language Processing
- Transformers
- BanglaBERT
- XLM-RoBERTa
- LangChain

### Computer Vision
- OpenCV
- CNN
- U-Net
- Medical Image Classification
- Medical Image Segmentation

### Federated Learning
- FedAvg
- Flower Framework
- Distributed Training
- IID / Non-IID Learning

### Explainable AI & Model Reliability
- LIME
- SHAP
- Attention Visualization
- Guided Backpropagation
- Temperature Scaling
- Uncertainty Estimation

### Data Analysis & Visualization
- Matplotlib
- Seaborn
- Jupyter Notebook
- Excel
- Power BI

### Development Tools
- Git
- GitHub
- VS Code
- Jupyter Notebook

---

## 📌 Repository Structure

```text
Research-Repository/
│
├── Brain-Tumor-Federated-Segmentation/
│   ├── notebooks/
│   ├── source-code/
│   ├── results/
│   └── documentation/
│
├── Bangla-Fake-News-Detection/
│   ├── notebooks/
│   ├── models/
│   ├── results/
│   └── documentation/
│
├── Category-Guided-Bengali-Fake-News/
│   ├── notebooks/
│   ├── experiments/
│   └── documentation/
│
├── Colorectal-Cancer-Federated-Learning/
│   ├── notebooks/
│   ├── models/
│   └── results/
│
├── Pancreatic-Cancer-Federated-Learning/
│   ├── notebooks/
│   ├── source-code/
│   └── results/
│
├── Leukemia-Stage-Classification/
│   ├── notebooks/
│   ├── models/
│   └── results/
│
├── Breast-Ultrasound-Classification/
│   ├── notebooks/
│   ├── models/
│   ├── results/
│   └── documentation/
│
└── README.md
```

*The structure represents the intended organization; individual folders and materials are included where available.*

---

## 📖 Research Philosophy

I believe effective AI research should go beyond predictive accuracy. Reliability, interpretability, privacy, robustness, and practical applicability are equally important for developing trustworthy intelligent systems.

My goal is to explore and develop AI solutions that address real-world challenges through systematic experimentation, continuous learning, and responsible innovation.

---

⭐ **Thank you for visiting my Research Repository!**
