# Crack Detection System

## Overview

This project presents a complete Computer Vision and Deep Learning system designed for detecting and analyzing road and concrete cracks.
The system is capable of:
* Detecting cracks in road surfaces
* Measuring crack width
* Estimating crack severity
* Classifying images as Crack / No Crack

To achieve this, the project combines both Classical Image Processing techniques and Deep Learning models, including a custom CNN and Transfer Learning with MobileNetV2.
The implementation was developed using concepts covered throughout several computer vision and deep learning labs.
---
# Dataset
### Surface Crack Detection Dataset
Dataset Source:
https://www.kaggle.com/datasets/arunrk7/surface-crack-detection
The dataset contains two categories:
* Positive images (crack images)
* Negative images (non-crack images)
## Dataset Statistics
| Class    | Images |
| -------- | ------ |
| Crack    | 20,000 |
| No Crack | 20,000 |
| Total    | 40,000 |
### Image Information
* Resolution: 227 × 227
* Color Mode: RGB
---
# Project Workflow
```text id="xck64e"
Input Image
   ↓
Preprocessing
   ↓
Thresholding & Edge Detection
   ↓
Contour Extraction
   ↓
Crack Width Measurement
   ↓
Severity Estimation
   ↓
Deep Learning Classification
   ↓
Final Prediction
```
# Image Preprocessing
Several preprocessing techniques were applied to improve crack visibility and reduce noise before analysis.
## 1. Grayscale Conversion
RGB images are converted to grayscale to simplify image processing operations.
## 2. Gamma Correction
Gamma correction is applied to enhance crack visibility in darker regions.
Gamma = 0.95
## 3. Gaussian Blur
Gaussian filtering helps reduce noise and smooth the image before thresholding.
cv2.GaussianBlur(image, (5,5), 0)
## 4. Thresholding

Otsu Thresholding is used to separate crack regions from the background automatically.
cv2.THRESH_OTSU | cv2.THRESH_BINARY

## 5. Edge Detection
Canny Edge Detection is used to extract crack edges and boundaries.
cv2.Canny(image, 50, 150)
---
# Deep Learning Models
## 1. CNN Built From Scratch
A custom Convolutional Neural Network was implemented manually using TensorFlow/Keras.
### Architecture
```text id="bsjwnm"
Input
↓
Conv2D
↓
MaxPooling
↓
BatchNormalization
↓
Conv2D
↓
MaxPooling
↓
BatchNormalization
↓
Flatten
↓
Dense
↓
Dropout
↓
Sigmoid Output
```
### Result
| Metric        | Score  |
| ------------- | ------ |
| Test Accuracy | 97.88% |
---
## 2. Transfer Learning with MobileNetV2
Transfer Learning was implemented using MobileNetV2 as a pretrained backbone model.
### Training Pipeline
* Load pretrained MobileNetV2
* Remove top classification layers
* Freeze feature extraction layers
* Add custom classification head
* Train on crack dataset
### Result
| Metric              | Score |
| ------------------- | ----- |
| Validation Accuracy | ~99%  |
---
# Model Comparison
| Feature        | CNN From Scratch | MobileNetV2 |
| -------------- | ---------------- | ----------- |
| Accuracy       | 97.88%           | ~99%        |
| Training Speed | Slower           | Faster      |
| Convergence    | Moderate         | Fast        |
| Generalization | Good             | Excellent   |
---
# Evaluation Metrics
The models were evaluated using several performance metrics:
* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* Accuracy Curves
* Loss Curves
---
# Technologies Used
## Main Libraries
* Python
* OpenCV
* NumPy
* Pandas
* Matplotlib
* TensorFlow / Keras
* Scikit-learn
---
# Project Structure
```text id="olzw4n"
Crack-Detection-System/
│
├── data/
├── processed_dataset/
│   ├── Positive/
│   └── Negative/
│
├── models/
├── notebooks/
├── results/
├── README.md
└── requirements.txt
```
---
# How to Run the Project
## 1. Clone the Repository
```bash id="4i9j9z"
git clone <repository_link>
```
## 2. Install Required Libraries
```bash id="q7cljl"
pip install -r requirements.txt
```
## 3. Run the Notebook
Then run all cells sequentially.
---
# Future Improvements
Possible future enhancements include:
* Real-time crack detection
* Crack segmentation
* Crack length estimation
* Deployment using Flask or Streamlit
* Mobile application integration
* GPS-based road condition monitoring
---
# Conclusion
This project demonstrates a complete end-to-end Computer Vision pipeline for crack analysis.
By combining traditional image processing techniques with Deep Learning approaches, the system achieves highly accurate crack classification and analysis.
The preprocessing pipeline significantly improved crack visibility, while Transfer Learning with MobileNetV2 achieved excellent performance with approximately 99% validation accuracy.
Overall, the project highlights how Computer Vision and AI can be applied to automate infrastructure inspection and damage analysis efficiently.
