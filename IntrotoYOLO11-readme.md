# 🧠 YOLO11 – Image, Video & Pose Detection

This project demonstrates different computer vision tasks using the **YOLO11 model** from the Ultralytics library. It performs object detection, human pose estimation, image classification, and video object detection using pretrained models.

## 📊 What This Project Does

- Detects objects in images using YOLO11.
- Performs human pose estimation using a pretrained pose model.
- Classifies images into different categories.
- Detects objects in videos and saves the output video.
- Displays prediction results with bounding boxes, labels, and keypoints.

## 🔄 Computer Vision Workflow

Install Ultralytics Library  
⬇️  
Import YOLO Model  
⬇️  
Load Pretrained YOLO11 Models  
⬇️  
Provide Image or Video Input  
⬇️  
Perform Prediction  
⬇️  
Display Detection Results  
⬇️  
Save Video Output (for video detection)

## 📊 Dataset Information

This project uses sample images and videos instead of a custom training dataset.

**Input Images:**
- `fruits.jpg`
- `image.jpg`
- `bus.jpg`
- `runner.jpg`
- `butterfly.jpg`

**Input Video:**
- `child-father.mp4`

**Model Weights Used:**
- `yolo11n.pt` – Object Detection
- `yolo11n-pose.pt` – Human Pose Estimation
- `yolo11n-cls.pt` – Image Classification

## 🧠 Key Concepts Covered

### 1. YOLO11 (You Only Look Once)
- YOLO11 is a real-time computer vision model developed by Ultralytics.
- It supports object detection, image classification, pose estimation, and other vision tasks.
- It uses pretrained weights to make predictions without training a model from scratch.

### 2. Object Detection
- Identifies and locates multiple objects in an image or video.
- Uses bounding boxes and class labels to highlight detected objects.
- Implemented using `yolo11n.pt`.

### 3. Pose Estimation
- Detects human body keypoints such as shoulders, elbows, wrists, hips, knees, and ankles.
- Helps understand human body positions and movements.
- Implemented using `yolo11n-pose.pt`.

### 4. Image Classification
- Predicts the category or class of an input image.
- Identifies the most likely class based on the image content.
- Implemented using `yolo11n-cls.pt`.

### 5. Video Object Detection
- Performs object detection frame by frame in a video.
- Identifies objects throughout the video.
- Uses `save=True` to save the processed video output.

### 6. Pretrained Models
- Uses pretrained YOLO11 model weights.
- Avoids training from scratch.
- Makes it easier to perform predictions on new images and videos.

## 🛠️ Tech Stack

- **Python** – Programming language
- **Ultralytics** – YOLO11 implementation
- **YOLO11** – Computer vision models
- **OpenCV** – Image and video processing support

## 📈 Machine Learning Operations Performed

| Operation | Function / Class | Purpose |
|---|---|---|
| Library Installation | `pip install ultralytics` | Installs the Ultralytics package |
| Model Import | `from ultralytics import YOLO` | Imports the YOLO class |
| Object Detection Model | `YOLO("yolo11n.pt")` | Loads pretrained object detection model |
| Pose Estimation Model | `YOLO("yolo11n-pose.pt")` | Loads pretrained pose estimation model |
| Classification Model | `YOLO("yolo11n-cls.pt")` | Loads pretrained classification model |
| Image Prediction | `model("image.jpg")` | Performs prediction on an image |
| Video Prediction | `model("video.mp4", save=True)` | Performs detection on a video and saves output |
| Result Display | `results[0].show()` | Displays prediction results |

## 💡 Key Learnings

1. Understanding YOLO11 architecture and pretrained models.
2. Performing object detection on images and videos.
3. Understanding human pose estimation and body keypoints.
4. Performing image classification using YOLO11.
5. Loading different pretrained models for different computer vision tasks.
6. Displaying and saving prediction results.

## 📁 Project Structure

```text
YOLO11-Computer-Vision/
│
├── images/
│   ├── fruits.jpg
│   ├── image.jpg
│   ├── bus.jpg
│   ├── runner.jpg
│   └── butterfly.jpg
│
├── videos/
│   └── child-father.mp4
│
├── YOLO11.ipynb
│
└── README.md
```

## 🚀 Future Improvements

- Train YOLO11 on a custom dataset.
- Perform real-time object detection using a webcam.
- Detect and track multiple objects in videos.
- Explore advanced pose estimation applications.
- Evaluate model performance using precision, recall, and mAP.
- Build a real-time computer vision application.