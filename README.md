# 🌿 Plant Disease Classification using Deep Learning

## Overview
This project builds an end-to-end image classification system to identify plant leaf diseases using the PlantVillage dataset (~54,000 images across 38 classes).

The goal is to compare:
- A custom CNN (baseline)
- A transfer learning model (MobileNetV2)
- A fine-tuned version for improved accuracy

---

## Dataset
- Source: PlantVillage Dataset
- Classes: 38 (healthy + diseased leaves)
- Total Images: ~54,000

---

## Pipeline

### 1. Data Preprocessing
- Image resizing: 128 × 128
- Normalization: Pixel values scaled to [0,1]
- Data augmentation:
  - Random flip
  - Rotation
  - Zoom

---

### 2. Models

#### 🔹 Baseline CNN
- 3 Conv + MaxPool blocks
- Dense (128) + Dropout
- Softmax output (38 classes)

#### 🔹 MobileNetV2 (Transfer Learning)
- Pretrained on ImageNet
- Frozen base + custom classification head

#### 🔹 Fine-Tuned MobileNetV2
- Top layers unfrozen
- Low learning rate for refinement

---

## Results

| Model | Accuracy |
|------|----------|
| Baseline CNN | XX% |
| MobileNetV2 (Transfer) | XX% |
| MobileNetV2 (Fine-tuned) | XX% |

---

## Key Insights
- Transfer learning significantly improves performance over a basic CNN
- Fine-tuning further boosts accuracy
- Data augmentation helps reduce overfitting

---

## Sample Outputs

### Confusion Matrix
- Baseline vs Transfer Learning comparison included

### Training Curves
- Accuracy and loss plotted for both models

---

## Model Weights

Due to GitHub file size limits, models are hosted on Google Drive:

- Baseline CNN: <PASTE LINK HERE>
- MobileNetV2 (Fine-tuned): <PASTE LINK HERE>

---

## How to Run

1. Open the Colab notebook:
   👉 <PASTE COLAB LINK HERE>

2. Run all cells:
   Runtime → Run all

3. The notebook will:
   - Download dataset
   - Train models
   - Evaluate performance
   - Save outputs

---

## Tech Stack
- Python
- TensorFlow / Keras
- Google Colab
- Matplotlib

---

## Project Structure

---

## Conclusion
This project demonstrates a complete deep learning workflow:
- Data preprocessing
- Model building
- Performance comparison
- Optimization using transfer learning

---

## Future Improvements
- Use EfficientNet / ConvNeXt
- Hyperparameter tuning
- Deploy using TensorFlow Lite / Flask API

- ## Model Weights (Download)

Due to GitHub file size limitations, the trained models are hosted on Google Drive.

- Baseline CNN (.h5): https://drive.google.com/file/d/118-UmDT25w_4xmFlsKvE8d0Wg40aQh_E/view?usp=sharing
- MobileNetV2 Fine-tuned (.h5): https://drive.google.com/file/d/1n8jgVJw85C-Es-1PT-KWiHM4f5ux2GGd/view?usp=sharing
