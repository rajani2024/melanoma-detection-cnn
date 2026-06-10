# Melanoma Detection using Convolutional Neural Networks

![Python](https://img.shields.io/badge/Python-3.x-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-orange)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-CNN-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## Project Overview

Melanoma is one of the most dangerous forms of skin cancer and accounts for approximately 75% of skin cancer-related deaths. Early detection significantly improves treatment outcomes and survival rates.

This project develops a custom Convolutional Neural Network (CNN) using TensorFlow and Keras to classify skin lesion images into multiple diagnostic categories. The solution aims to assist dermatologists by automatically identifying suspicious skin lesions and prioritizing high-risk cases for further examination.

The project also explores image augmentation and class balancing techniques to improve model generalization and address dataset limitations.

---

## Business Problem

Dermatologists often review large volumes of dermatoscopic images to identify potentially malignant lesions. Manual review can be time-consuming and subject to variability.

The objective of this project is to build an image classification model capable of categorizing skin lesions into clinically relevant categories and supporting early melanoma detection.

Such systems can serve as clinical decision-support tools and help reduce the manual effort involved in large-scale screening programs.

---

## Dataset Description

The dataset consists of **2,357 dermatoscopic images** obtained from the **International Skin Imaging Collaboration (ISIC)** dataset.

The images represent various benign and malignant skin conditions.

### Diagnostic Categories

| Class |
|---------|
| Actinic Keratosis |
| Basal Cell Carcinoma |
| Dermatofibroma |
| Melanoma |
| Nevus |
| Pigmented Benign Keratosis |
| Seborrheic Keratosis |
| Squamous Cell Carcinoma |
| Vascular Lesion |

---

## Project Objectives

1. Build a custom CNN architecture for multiclass skin lesion classification.
2. Identify and address overfitting issues.
3. Apply image augmentation techniques to improve generalization.
4. Handle class imbalance using image generation techniques.
5. Compare model performance before and after improvements.
6. Develop a robust image classification pipeline for melanoma detection support.

---

## Methodology

### Step 1: Data Exploration

The dataset was analyzed to:

- Understand class distribution
- Identify class imbalance
- Visualize representative lesion images
- Verify image quality and consistency

---

### Step 2: Data Preprocessing

Image preprocessing included:

- Image resizing
- Batch generation
- Pixel normalization
- Training-validation split

---

### Step 3: Baseline CNN Model

A custom Convolutional Neural Network was developed using:

- Convolution Layers
- Max Pooling Layers
- Dense Layers
- ReLU Activation
- Softmax Output Layer

The initial model demonstrated overfitting, indicating a need for improved generalization.

---

### Step 4: Image Augmentation

To increase dataset diversity, image augmentation techniques were applied:

- Random Rotation
- Horizontal Flip
- Vertical Flip
- Zoom
- Translation

Benefits:

- Improved model robustness
- Reduced overfitting
- Better generalization on unseen images

---

### Step 5: Class Imbalance Handling

Dataset analysis revealed imbalance among skin lesion categories.

To address this issue:

- Additional samples were generated using the Augmentor library.
- Underrepresented classes were augmented.
- The training dataset became more balanced.

---

### Step 6: Final CNN Model Training

The balanced dataset was used to train the final CNN model.

Model improvements included:

- Augmented training data
- Improved class representation
- Better generalization performance

---

## Model Performance

### Final Model Performance

| Metric | Value |
|----------|----------|
| Training Accuracy | ~86% |
| Validation Accuracy | ~81% |

### Performance Interpretation

The final model demonstrated strong generalization performance after applying:

- Image Augmentation
- Class Balancing
- CNN Architecture Optimization

The gap between training and validation accuracy was significantly reduced compared to the baseline model, indicating improved robustness.

---

## Key Challenges Addressed

### Overfitting

The baseline CNN exhibited overfitting.

Mitigation techniques:

- Data Augmentation
- Dropout Layers
- Additional Training Data

---

### Class Imbalance

Certain lesion categories contained substantially fewer samples.

Mitigation techniques:

- Synthetic image generation using Augmentor
- Dataset balancing

---

## Workflow

```text
Skin Lesion Images
          ↓
Image Preprocessing
          ↓
Dataset Analysis
          ↓
Baseline CNN
          ↓
Overfitting Detection
          ↓
Image Augmentation
          ↓
Class Balancing
          ↓
Final CNN Training
          ↓
Multiclass Skin Lesion Classification
```

---

## Visualizations

### Dataset Class Distribution

![Class Distribution](reports/figures/class_distribution.png)

---

### Sample Skin Lesions

![Sample Images](reports/figures/sample_images.png)

---

### Training vs Validation Accuracy

![Accuracy Curve](reports/figures/accuracy_curve.png)

---

### Training vs Validation Loss

![Loss Curve](reports/figures/loss_curve.png)

---

## Key Insights

### Data Quality Matters

Model performance improved significantly after balancing the dataset and increasing training diversity.

### Augmentation Reduced Overfitting

Image augmentation helped expose the CNN to more varied examples and improved generalization.

### Class Imbalance Can Affect Medical Models

Rare disease classes are often underrepresented in healthcare datasets.

Balancing these classes is critical to avoid biased predictions.

### CNNs Learn Visual Patterns Automatically

Unlike traditional machine learning models, CNNs learn discriminative image features directly from pixel data without manual feature engineering.

---

## Deep Learning Concepts Demonstrated

This project demonstrates practical application of:

- Convolutional Neural Networks (CNN)
- Computer Vision
- Image Classification
- TensorFlow
- Keras
- ReLU Activation
- Softmax Classification
- Dropout Regularization
- Data Augmentation
- Class Imbalance Handling
- Medical Image Analysis

---

## Business Applications

Potential real-world applications include:

- Skin Cancer Screening
- Dermatology Decision Support Systems
- Telemedicine Platforms
- AI-Assisted Medical Diagnosis
- Medical Imaging Analytics
- Preventive Healthcare Programs

---

## Limitations

- The model is trained on a limited dataset.
- Clinical diagnosis should not rely solely on model predictions.
- External validation on independent datasets was not performed.
- Explainability techniques were not included.

---

## Future Enhancements

Potential future improvements include:

- Transfer Learning using ResNet50
- EfficientNet-based architectures
- Grad-CAM Explainability
- Ensemble CNN Models
- Hyperparameter Optimization
- Clinical Deployment Pipeline
- Mobile-based Screening Applications

---

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Augmentor
- Jupyter Notebook

---

## Repository Structure

```text
melanoma-detection-cnn/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   └── Test/
│   └── Train/
│
├── notebooks/
│   └── melanoma_detection_cnn.ipynb
│
└── reports/
    └── figures/
```

---

## How to Run

### Clone Repository

```bash
git clone https://github.com/rajani2024/melanoma-detection-cnn.git
```

### Navigate to Project Directory

```bash
cd melanoma-detection-cnn
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Notebook

```bash
jupyter notebook notebooks/melanoma_detection_cnn.ipynb
```

---

## Author

This project was completed as part of an advanced Machine Learning and Deep Learning learning journey focused on medical image classification and AI-assisted healthcare solutions.