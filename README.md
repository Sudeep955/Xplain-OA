# 🦴 Automated Knee Arthritis Detection Using X-Ray Imaging and Explainable AI

> A deep learning-based framework for automatic detection and grading of knee osteoarthritis (OA) using X-ray images, with real-time mobile deployment and integrated explainability using Grad-CAM.

## 📜 Abstract

Osteoarthritis is a chronic joint condition that often goes undetected until advanced stages due to the subjective nature of clinical assessment. This project introduces **Xplain-OA**, a deep learning pipeline that classifies knee X-ray images into Kellgren-Lawrence grades (0–4) using a fine-tuned Xception model. The model incorporates **Grad-CAM** for explainability and is optimized for deployment on mobile devices using **TensorFlow Lite**.

## 🛠️ Tech Stack

- Python 3.8+
- TensorFlow & Keras
- OpenCV, NumPy, Matplotlib
- TensorFlow Lite (TFLite)
- Grad-CAM for visual explanations
- Flutter (for mobile app interface)

## 📁 Dataset

- **Source**: [Osteoarthritis Initiative (OAI)](https://nda.nih.gov/oai/)
- **Size**: 9,786 knee X-ray images
- **Labels**: Kellgren-Lawrence grades (0 to 4)

## 🎯 Features

- ✅ Multi-class classification (KL Grades 0–4)
- ✅ Explainable predictions with Grad-CAM
- ✅ Post-training quantization (75% model size reduction)
- ✅ Android mobile app with real-time inference
- ✅ Lightweight model optimized for edge devices

## 🧠 Model Architecture

🔗 **Access the model here**: [https://huggingface.co/Sujalts/Xplain-OA](https://huggingface.co/Sujalts/Xplain-OA)
- Backbone: **Xception**
- Optimizer: Adam
- Loss: Categorical Crossentropy
- Epochs: 100
- Augmentations: Brightness, width shift, zoom, flipping
- Accuracy: **71%** on test set
- Grad-CAM integrated for transparent decision-making

## 🖼️ Grad-CAM Visualizations

<img src="images/gradcam_example.png" alt="GradCAM" width="600"/>

> Shows heatmaps overlayed on X-rays to highlight discriminative regions used in classification.

## 📲 Mobile App Deployment

- Framework: **Flutter**
- Model Size:
  - Original: 48 MB
  - Quantized: 11.5 MB
- Inference Time:
  - Before: 120 ms
  - After: 84 ms
- TFLite model included for Android edge deployment

<img src="images/mobile_app.png" alt="Mobile UI" width="300"/>

## 🚀 Getting Started

### Clone the Repo
```bash
git clone https://github.com/yourusername/Xplain-OA.git
cd Xplain-OA
