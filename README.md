
# Thyroid Nodule Segmentation Using Deep Learning

### U-Net++ with EfficientNet-B5 for Ultrasound Image Segmentation

---

## 📌 Project Overview

This project focuses on **automated segmentation of thyroid nodules from ultrasound images using deep learning techniques**.

The objective is to identify thyroid nodule regions and generate corresponding binary segmentation masks. The project explores image preprocessing, deep learning-based segmentation, and quantitative evaluation to improve nodule delineation in ultrasound images.

The proposed approach combines advanced image enhancement techniques with an encoder-decoder segmentation architecture to investigate accurate and robust thyroid nodule segmentation.

---

## 📂 Dataset

The project explores the following thyroid ultrasound datasets:

- **TN3K:** Thyroid Nodule Segmentation Dataset.
- **DDTI:** Digital Database of Thyroid Images.
- **AIMI Thyroid Dataset.**

**Primary Training Dataset:** TN3K

The primary training experiments use the TN3K dataset. Exact dataset splits and additional dataset usage will be documented with the final experiments.

---

## 🧠 Model Architecture

**U-Net++ with EfficientNet-B5 Encoder**

The primary segmentation model uses an encoder-decoder architecture with the following configuration:

| Component | Configuration |
|---|---|
| Architecture | U-Net++ |
| Encoder | EfficientNet-B5 |
| Pretrained Weights | ImageNet |
| Input | Grayscale Ultrasound Images |
| Output | Binary Segmentation Masks |
| Framework | PyTorch |
| Model Library | Segmentation Models PyTorch (SMP) |

A separate **U-Net with ResNet34 encoder** implementation was also explored for preprocessing and entropy comparison experiments.

---

## 🖼️ Image Preprocessing

The preprocessing pipeline incorporates multiple image enhancement techniques:

- **Image Resizing and Normalization:** Standardizes image dimensions and intensity values.
- **Total Variation Denoising:** Reduces noise while preserving important structural information.
- **CLAHE:** Enhances local contrast and improves nodule visibility.
- **Gabor-Based Texture Enhancement:** Highlights texture variations and structural patterns.
- **Morphological Boundary Enhancement:** Enhances structural boundaries and nodule delineation.

**Data Augmentation:** Albumentations is used to improve training diversity and model generalization.

---

## ⚙️ Model Training

The training pipeline consists of the following stages:

1. Dataset loading and image-mask pairing.
2. Image preprocessing and augmentation.
3. U-Net++ model initialization with ImageNet-pretrained EfficientNet-B5 weights.
4. Model training using the AdamW optimizer.
5. Mixed-precision training using Automatic Mixed Precision (AMP).
6. Exponential Moving Average (EMA) for model weight optimization.
7. Flip-based Test-Time Augmentation (TTA).
8. Segmentation prediction and quantitative evaluation.

### Training Configuration

| Parameter | Configuration |
|---|---|
| Input Size | 480 × 480 |
| Batch Size | 4 |
| Epochs | 30 |
| Optimizer | AdamW |
| Learning Rate | 0.0003 |
| Loss Function | BCE + Dice-Based Loss |
| Mixed Precision | AMP |
| Model Optimization | EMA |
| Test-Time Augmentation | Flip-Based TTA |

---

## 📊 Evaluation Metrics

The segmentation model is evaluated using the following metrics:

- **Dice Similarity Coefficient (DSC):** Measures the overlap between predicted and ground-truth segmentation masks.
- **Intersection over Union (IoU):** Evaluates the spatial overlap between predicted and reference regions.
- **HD95 (95th Percentile Hausdorff Distance):** Planned for boundary-level segmentation evaluation.

### Initial Results

An initial Dice score of approximately **0.88** has been reported.

Further evaluation is required to document the corresponding test-set performance and boundary-level metrics.

---

## 💻 Technology Stack

- **Programming Language:** Python
- **Deep Learning Framework:** PyTorch
- **Segmentation Architecture:** U-Net++
- **Encoder:** EfficientNet-B5
- **Model Library:** Segmentation Models PyTorch
- **Image Processing:** OpenCV, Scikit-image
- **Data Augmentation:** Albumentations
- **Numerical Computing:** NumPy
- **Visualization:** Matplotlib
- **Development Environment:** Google Colab

---

## 🔄 Project Workflow

```text
       THYROID ULTRASOUND DATASET
                  |
                  ▼
        DATASET PREPARATION
                  |
                  ▼
         IMAGE PREPROCESSING
       Denoising | CLAHE | Gabor
                  |
                  ▼
          DATA AUGMENTATION
                  |
                  ▼
          U-NET++ MODEL
       EfficientNet-B5 Encoder
                  |
                  ▼
           MODEL TRAINING
          AdamW + AMP + EMA
                  |
                  ▼
        FLIP-BASED TTA
                  |
                  ▼
       BINARY SEGMENTATION
                MASKS
                  |
                  ▼
       PERFORMANCE EVALUATION
          Dice | IoU | HD95
```

---

## 🚧 Current Development

Current implementation and evaluation activities include:

- Thyroid ultrasound image preprocessing.
- U-Net++ with EfficientNet-B5 implementation.
- Transfer learning using ImageNet-pretrained weights.
- Model training with AMP and EMA.
- Flip-based Test-Time Augmentation.
- Initial segmentation performance evaluation.
- Exploration of alternative U-Net architectures.

---

## 🔭 Future Scope

- Comprehensive boundary evaluation using HD95.
- Post-processing and segmentation refinement.
- Quantitative nodule shape and texture feature extraction.
- Explainable AI-based visualization.
- Interactive medical image visualization interface.
- Further investigation of generalization across thyroid ultrasound datasets.

---

## 🏷️ Project Focus

`Deep Learning` `Medical Image Segmentation` `Thyroid Ultrasound` `U-Net++` `EfficientNet-B5` `PyTorch` `Image Processing` `Transfer Learning` `Medical AI`

---

## ⚠️ Disclaimer

This is an academic research project and is not a clinically validated diagnostic system. It is not intended to replace professional medical assessment.
