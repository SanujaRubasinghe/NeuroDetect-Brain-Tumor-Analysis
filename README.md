# Brain Tumor Classification & Segmentation

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![Gradio](https://img.shields.io/badge/Gradio-Web%20Interface-orange)
![Accuracy](https://img.shields.io/badge/Classification%20Accuracy-88%25-brightgreen)

This project implements a Deep Learning pipeline for the detection, classification, and segmentation of brain tumors from MRI scans. It utilizes a two-stage approach: first classifying the MRI scan to detect the presence and type of tumor, and then performing segmentation to isolate the tumor region if one is detected. An interactive web interface is provided via Gradio.

## 🧠 Project Overview

The system is designed to assist in medical image analysis by automating:
1.  **Classification**: Identifying the type of brain tumor (Glioma, Meningioma, Pituitary) or confirming No Tumor.
2.  **Segmentation**: Generating a pixel-level mask highlighting the tumor area.

![Prediction Sample](prediction_sample.png)
*Sample output showing a segmented tumor region.*

## 📂 Datasets

The project uses two distinct datasets for training the respective models:

-   **Classification**: [Brain Tumor MRI Dataset (Kaggle)](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset)
    -   Classes: Glioma, Meningioma, No Tumor, Pituitary.
    -   Images are organized into Training and Testing sets.

-   **Segmentation**: [Brain Tumour Segmentation Dataset (Kaggle)](https://www.kaggle.com/datasets/rafi01001/brain-tumour-segmentation)
    -   Contains MRI images and corresponding binary masks.

## 🏗️ Model Architecture

### 1. Classification Model (`brain_tumour_classifier_train.ipynb`)
-   **Architecture**: **ResNet50** (Transfer Learning).
-   **Pretraining**: Weights initialized from `ResNet50_Weights.DEFAULT`.
-   **Custom Head**: Modified fully connected layers with Dropout and ReLU activations for 4-class classification.
-   **Performance**: Achieved **~88% Accuracy** on the validation set.

### 2. Segmentation Model (`brain_tumour_segmentation_train.ipynb`)
-   **Architecture**: **U-Net** (Custom implementation).
-   **Structure**: Encoder-Decoder architecture with skip connections to preserve spatial features.
-   **Loss Function**: BCEWithLogitsLoss.
-   **Performance**: Converged to a validation loss of **~0.03**, demonstrating precise segmentation capabilities.

## 🚀 Installation

Ensure you have Python 3.8+ installed.

1.  Clone the repository.
2.  Install the required dependencies using `requirements.txt`:

```bash
pip install -r requirements.txt
```

## 💻 Usage

### Inference Pipeline
To run the interactive detection and segmentation app:

1.  Open `brain_tumour_detection.ipynb` in Jupyter or VS Code.
2.  Run all cells.
3.  A Gradio interface will launch (typically at `http://127.0.0.1:7860`).
4.  Upload an MRI image to see the predicted class and segmented overlay (if a tumor is detected).

### Training
To retrain the models:
-   **Classification**: Run `brain_tumour_classifier_train.ipynb`. Ensure the dataset folders (`braTClassify`) are correctly placed.
-   **Segmentation**: Run `brain_tumour_segmentation_train.ipynb`. Ensure the dataset folders (`braTSegment`) are correctly placed.

## 📂 File Structure

-   `brain_tumour_classifier_train.ipynb`: Notebook for training the ResNet50 classifier.
-   `brain_tumour_segmentation_train.ipynb`: Notebook for training the U-Net segmentation model.
-   `brain_tumour_detection.ipynb`: Inference notebook featuring the Gradio web UI.
-   `best-brain-tumour-classifier.pth`: Saved weights for the classification model.
-   `brain_tumour_segmentation_model.pth`: Saved weights for the segmentation model.
-   `prediction_sample.png`: Sample visualization of model output.
-   `requirements.txt`: List of dependencies.

## 📊 Results Methodology
The application pipeline follows this logic:
1.  **Input**: MRI Image.
2.  **Step 1**: Classifier predicts label (Glioma, Meningioma, Pituitary, or No Tumor).
3.  **Step 2**: If the prediction is *not* "No Tumor", the Segmentation model is triggered to generate a tumor mask.
4.  **Output**: Display Predicted Label, Confidence Score, and the MRI with the segmentation overlay (Red).
