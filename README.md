# Artifact Detection in Generated Portraits

This project was developed as an assignment for the **GenAI Course** hosted by **IT-Jim**. The objective is to detect generative anomalies in AI-generated images of people. 

## 🎯 Problem Statement
Generative models often produce specific structural or textural artifacts. In this dataset, anomalies typically overlap facial areas and include:
- **Structural errors:** Extra fingers, misplaced hands, distorted facial features.
- **Overlays:** Text, pieces of face masks, or tattoos.
- **Subtle defects:** Eyes not looking at the camera (gaze misalignment).

## 🔍 Data Insights & Strategy
Based on an Exploratory Data Analysis (EDA), several key observations were made:
1. **Centricity:** All faces are positioned in the center of the image.
2. **Local Focus:** Artifacts are almost exclusively located on or around the face.
3. **Feature Clarity:** Anomalies often have distinct edges or unusual textures.

**My Approach:**
- **Architecture:** Fine-tuned **EfficientNet-B0** (pre-trained on ImageNet-1K).
- **Spatial Focus:** Implemented **CenterCrop** to isolate the face and ignore irrelevant background noise.
- **Feature Enhancement:** Increased **Sharpness** and **Contrast** in the augmentation pipeline to make artifacts more visually distinct for the model.
- **Normalization:** Used ImageNet-specific mean and standard deviation for optimal transfer learning performance.

## 📊 Results & Performance

The model achieved high stability in distinguishing between clearly clean and obviously defective samples.

| Metric                  | Value |
|:------------------------| :--- |
| **Test Micro F1-score** | **0.9350** |
| **Test Macro F1-score** | **0.8372** |
| **Test Weighted F1-score** | **0.9382** |

### Confusion Matrix:

| Actual \ Pred | Defect (0) | Clean (1) |
| --------------|------------|-----------|
| Defect (0)    |     16     |     4     |
| Clean (1)     |      9     |    171    |


### Qualitative Analysis

#### Successful Detections 
The model correctly and confidently classified samples where the defect or "cleanliness" was distinct.

| **True Positive** | **True Negative** |
| :---: | :---: |
| <img src="assets/example_1_1.png" width="300"> | <img src="assets/example_45_0.png" width="300"> |
| <img src="assets/example_2_1.png" width="300"> | <img src="assets/example_50_0.png" width="300"> |
| <img src="assets/example_89_1.png" width="300"> | <img src="assets/example_74_0.png" width="300"> |

**Observation:** These images had either perfect anatomical features or very obvious generative noise, which the model captured effectively.

#### Error Analysis 
A deep dive into the failures revealed specific limitations of the current architecture:

|               **False Negative**                |               **False Positive**                |
|:-----------------------------------------------:|:-----------------------------------------------:|
| <img src="assets/example_14_1.png" width="300"> | <img src="assets/example_87_0.png" width="300"> |

**1. False Negative**
* **Context:** Hair overlapping the face.
* **Analysis:** The model flagged this as a "defect" because it perceived the hair texture over facial skin as an external artifact/overlay.

**2. False Positive**
* **Context:** Gaze misalignment (eyes not looking at the camera).
* **Analysis:** Detecting "gaze" is a high-level semantic feature. Without specific eye-tracking or gaze-estimation layers, the model struggled to identify this as a "defect" based purely on texture and shape.
