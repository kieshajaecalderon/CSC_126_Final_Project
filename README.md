# 🌱 EcoVision

## Plastic Bottle and Can Detection and Counting for Recycling Collection Points Using YOLOv8

### CSC 126 — Final Project
**Option 2 | Object Detection Using an Existing Dataset**

---

## 👥 Group Members

| Name | Section |
|------|:-------:|
| Balbada, Elaine Mae M. | HXIJ1 |
| Calderon, Kiesha Jae T. | HXIJ1 |
| Manatad Jr., Peter Paul S. | HXIJ1 |

---

## 📖 Project Overview

EcoVision is a computer vision-based project designed to detect, classify, and count plastic bottles and aluminum cans at recycling collection points using the YOLOv8 object detection algorithm.

The project utilizes a pretrained YOLOv8n model fine-tuned on an annotated dataset obtained from Roboflow Universe. It explores the potential of artificial intelligence and deep learning in supporting recyclable waste identification and automated counting.

EcoVision demonstrates the complete object detection workflow, including dataset preparation, data augmentation, model training, performance evaluation, and testing on unseen images.

---

## 🎯 Project Objectives

- To develop an object detection model capable of identifying plastic bottles and aluminum cans.
- To prepare and analyze an existing annotated dataset.
- To apply data augmentation techniques to improve model generalization.
- To train a YOLOv8n model using transfer learning.
- To evaluate model performance using standard object detection metrics.
- To detect, classify, and count recyclable objects in unseen images.
- To identify model limitations under different real-world conditions.

---

## 🌍 Problem Statement

Recycling collection points often rely on manual identification and counting of recyclable materials. This process can be time-consuming, labor-intensive, and prone to human error.

Plastic bottles and aluminum cans are common recyclable materials that require proper identification and monitoring.

EcoVision explores how computer vision can assist in automating these tasks and support more efficient recyclable waste management.

---

## ✨ Key Features

- Plastic bottle detection
- Aluminum can detection
- Automatic object counting
- Multiple-object detection
- Bounding box visualization
- Confidence score display
- Custom image testing
- Model performance evaluation
- Detection results export in CSV format

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Primary programming language |
| YOLOv8n | Object detection model |
| Ultralytics | Model training and inference |
| PyTorch | Deep learning framework |
| Google Colab | Development and training environment |
| Roboflow Universe | Dataset source |
| Matplotlib | Data and performance visualization |
| Pandas | Data processing and analysis |
| NumPy | Numerical computations |
| Pillow | Image processing |
| PyYAML | Dataset configuration |
| NVIDIA Tesla T4 | GPU acceleration |

---

## 📂 Dataset Information

The project uses an existing annotated dataset from Roboflow Universe containing images of plastic bottles and cans.

| Specification | Description |
|---------------|-------------|
| Dataset Name | Plastic Can |
| Dataset Version | Version 3 |
| Dataset Source | Roboflow Universe |
| Dataset Format | YOLOv8 |
| Total Images | 416 |
| Number of Classes | 2 |
| Annotation Type | Bounding Boxes |

### Target Classes

| Class ID | Class Name | Description |
|:--------:|------------|-------------|
| 0 | can | Aluminum Can |
| 1 | plastic | Plastic Bottle |

### Dataset Distribution

| Dataset Split | Images | Can Annotations | Plastic Annotations |
|---------------|-------:|----------------:|--------------------:|
| Training | 384 | 1,140 | 1,123 |
| Validation | 16 | 47 | 46 |
| Testing | 16 | 48 | 46 |
| **Total** | **416** | **1,235** | **1,215** |

**Dataset Link:**  
[Plastic Can Dataset — Roboflow Universe](https://universe.roboflow.com/1212-hquim/plastic-can/dataset/3)

---

## ⚙️ Methodology

### 1. Environment Setup

Installation and configuration of the required Python libraries and GPU environment using Google Colab.

### 2. Dataset Loading and Extraction

Loading and extracting the annotated dataset in YOLOv8 format.

### 3. Dataset Preparation and Augmentation

Checking dataset integrity, validating annotations, identifying duplicate images, and configuring data augmentation techniques.

The augmentation techniques include:

- Brightness adjustment
- Saturation adjustment
- Image translation
- Image scaling

### 4. Dataset Exploration

Visualizing sample images, bounding box annotations, class distributions, and dataset splits.

### 5. Model Training

Fine-tuning a pretrained YOLOv8n model using transfer learning.

### 6. Training Results and Visualization

Analyzing training and validation losses, performance graphs, and sample predictions.

### 7. Model Evaluation

Evaluating the trained model using validation and independent test datasets.

### 8. Testing on Unseen Images

Testing the trained model using original photographs collected by the group members.

### 9. Object Detection and Counting

Generating annotated images, displaying confidence scores, and calculating the total number of detected objects.

---

## 🧠 Model Configuration

| Parameter | Value |
|-----------|-------|
| Model Architecture | YOLOv8n |
| Pretrained Weights | yolov8n.pt |
| Epochs | 40 |
| Image Size | 640 × 640 |
| Batch Size | 8 |
| Random Seed | 126 |
| Confidence Threshold | 0.35 |
| Hardware Accelerator | NVIDIA Tesla T4 GPU |
| Training Method | Transfer Learning |
| Best Model Weights | best.pt |

---

## 📊 Model Performance

The trained model was evaluated using precision, recall, mean average precision, and inference speed.

### Evaluation Results

| Performance Metric | Validation | Testing |
|--------------------|-----------:|--------:|
| Precision | 95.20% | 98.17% |
| Recall | 94.61% | 98.73% |
| mAP@50 | 96.94% | 98.49% |
| Inference Speed | 6.02 ms/image | 5.98 ms/image |

### Evaluation Metrics

- **Precision** — Measures the proportion of correct detections among all predicted detections.
- **Recall** — Measures the proportion of actual objects successfully detected.
- **mAP@50** — Measures average detection performance across classes at an Intersection over Union threshold of 0.50.
- **Inference Speed** — Measures the time required by the model to perform inference on an image.

The model achieved strong detection performance on the held-out test dataset, obtaining an mAP@50 of 98.49%.

---

## 📷 Real-World Image Testing

The trained model was tested using 11 original photographs to evaluate its behavior under different environmental conditions.

### Detection Summary

| Description | Result |
|-------------|-------:|
| Total Images Tested | 11 |
| Predicted Aluminum Cans | 7 |
| Predicted Plastic Bottles | 11 |
| Total Object Detections | 18 |
| Images with No Detections | 1 |

Each processed image contains bounding boxes, predicted class labels, and confidence scores for detected objects.

The recorded counts represent model predictions. Manual verification is necessary to determine the actual counting accuracy and identify incorrect detections.

---

## 🚀 How to Run the Project

### Prerequisites

- Google account
- Google Colab
- Internet connection
- Plastic Can Version 3 dataset
- Trained model weights (optional when retraining)

### Step 1 — Open the Notebook

Open the project's `.ipynb` file using [Google Colab](https://colab.research.google.com/).

### Step 2 — Enable GPU Acceleration

1. Navigate to Runtime.
2. Select Change runtime type.
3. Select T4 GPU, if available.
4. Click Save.

### Step 3 — Install Dependencies

Run the dependency installation cell.

    %pip install -q "ultralytics>=8.3,<9" pyyaml matplotlib

### Step 4 — Upload the Dataset

Download the dataset from Roboflow Universe in YOLOv8 format and upload the ZIP file to Google Colab.

Expected file path:

    /content/plastic can.v3i.yolov8.zip

### Step 5 — Execute the Notebook

Run the notebook cells sequentially to perform dataset preparation, model training, visualization, and evaluation.

### Step 6 — Test Custom Images

Navigate to Section 8 of the notebook and ensure that the following setting is enabled.

    RUN_STUDENT_TEST = True

Upload the trained `best.pt` model when prompted, followed by the images to be tested.

### Step 7 — View Detection Results

Run Section 9 to display the object counting summary and download the generated prediction results.

---

## 📦 Generated Output Files

| File | Description |
|------|-------------|
| `best.pt` | Best trained model weights |
| `last.pt` | Final training checkpoint |
| `results.csv` | Training performance records |
| `results.png` | Training and validation graphs |
| `counts.csv` | Object detection and counting results |
| `EcoVision_evidence.zip` | Model training and evaluation outputs |
| `EcoVision_student_results.zip` | Custom image predictions and counting results |

---

## ⚠️ Project Limitations

- The model is trained to recognize only two object classes.
- Detection performance may decrease under poor lighting conditions.
- Partially hidden or overlapping objects may be missed.
- Visually similar objects may produce false-positive detections.
- Complex backgrounds may affect detection accuracy.
- The independent test dataset contains only 16 images.
- Object counting is performed independently for each image.

---

## 🔮 Future Improvements

- Expand the dataset with more diverse real-world images.
- Include additional recyclable materials such as glass, paper, and cardboard.
- Improve detection under challenging lighting conditions.
- Reduce false-positive and false-negative detections.
- Implement real-time object detection through a camera.
- Integrate object tracking to prevent duplicate counting in videos.
- Develop a web-based or mobile application for recycling collection points.

---

## 🌱 Sustainable Development Goals

EcoVision relates to the following United Nations Sustainable Development Goals:

- **SDG 11 — Sustainable Cities and Communities**
- **SDG 12 — Responsible Consumption and Production**
- **SDG 13 — Climate Action**

The project explores how artificial intelligence can contribute to recyclable waste identification and support environmentally responsible waste management practices.

---

## 📝 Conclusion

EcoVision demonstrates the application of YOLOv8 and deep learning in detecting and counting plastic bottles and aluminum cans.

The trained model achieved an mAP@50 of 98.49% on the independent test dataset. Additional testing using original photographs demonstrated its ability to detect recyclable objects under different conditions while revealing limitations involving incorrect and missed detections.

The project highlights the potential of computer vision as an assistive technology for recyclable waste management and provides a foundation for future improvements in automated recycling systems.

---

## 📚 References

- [Ultralytics YOLOv8](https://docs.ultralytics.com/models/yolov8/)
- [Roboflow Universe — Plastic Can Dataset](https://universe.roboflow.com/1212-hquim/plastic-can/dataset/3)
- [Google Colab](https://colab.research.google.com/)
- [PyTorch](https://pytorch.org/)
- [United Nations Sustainable Development Goals](https://sdgs.un.org/goals)

---

## 🎓 Academic Purpose

This project was developed in partial fulfillment of the final project requirements for CSC 126.

The dataset, pretrained model, and third-party libraries remain subject to their respective licenses and ownership.

---

**EcoVision | CSC 126 Final Project | HXIJ1**

*Applying computer vision to support smarter recycling and sustainable waste management.*
