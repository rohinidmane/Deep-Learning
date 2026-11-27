# 🦺 PPE Detection using YOLO11

This project demonstrates **Personal Protective Equipment (PPE) Detection** using the YOLO11 object detection model. It uses a custom PPE dataset downloaded from Roboflow and fine-tunes a pretrained YOLO11n model to detect safety equipment in images and videos.

## 📊 What This Project Does

- Downloads a custom PPE detection dataset from Roboflow.
- Loads a pretrained YOLO11n model.
- Trains the model on a custom PPE dataset.
- Evaluates model performance using validation metrics.
- Analyzes confusion matrices and training results.
- Detects PPE objects in images and videos.
- Uses a confidence threshold to filter predictions.
- Saves detection results and processed videos.
- Displays predicted bounding boxes and labels.

## 🔄 Machine Learning Workflow

Install Required Libraries  
⬇️  
Import YOLO and Supporting Libraries  
⬇️  
Download PPE Dataset from Roboflow  
⬇️  
Explore Dataset and Labels  
⬇️  
Load Pretrained YOLO11n Model  
⬇️  
Train Model on Custom Dataset  
⬇️  
Analyze Training Results  
⬇️  
Evaluate Model using Validation Dataset  
⬇️  
Perform Object Detection on Images  
⬇️  
Perform Object Detection on Videos  
⬇️  
Save and Visualize Prediction Results

## 📊 Dataset Information

**Dataset:** PPE Detection Dataset

**Source:** Roboflow Universe

**Dataset Link:** https://universe.roboflow.com/project-uyrxf/ppe_detection-v1x3l/dataset/1

**Dataset Format:** YOLO11

**Dataset Structure:**
- Training images and labels.
- Validation images and labels.
- Testing images and labels.
- `data.yaml` configuration file containing dataset paths and class names.

**Dataset Preparation:**
- Downloads dataset version 1 from Roboflow.
- Uses YOLO11-compatible annotation format.
- Organizes data into train, validation, and test folders.
- Uses bounding box annotations for object detection.

## 🧠 Key Concepts Covered

### 1. YOLO11 (You Only Look Once)
- YOLO11 is a real-time object detection model developed by Ultralytics.
- Detects and classifies multiple objects in images and videos.
- Uses bounding boxes to identify object locations.
- Supports pretrained models and custom dataset training.

### 2. Custom Dataset Preparation using Roboflow
- Roboflow is a platform used for managing and preparing computer vision datasets.
- Downloads the PPE detection dataset in YOLO11 format.
- Provides training, validation, and testing image folders.
- The `data.yaml` file contains dataset paths and class names.

### 3. Pretrained YOLO11n Model
- Uses `yolo11n.pt`, the nano version of YOLO11.
- Starts with pretrained weights instead of training from scratch.
- Fine-tunes the model on the custom PPE dataset.
- The nano model is lightweight and suitable for faster inference.

### 4. Model Training
- Trains YOLO11 using the custom PPE dataset.
- Uses `mode=train` to start the training process.
- Uses 5 epochs for training.
- Uses `imgsz=640` for image resizing.
- Saves trained model weights and training results.

### 5. Model Evaluation
- Evaluates the trained model using validation data.
- Uses precision, recall, and mean Average Precision (mAP).
- Generates confusion matrices and training result plots.
- Helps understand how well the model detects different PPE classes.

### 6. Mean Average Precision (mAP)
- mAP measures object detection performance across different classes.
- It is calculated using precision-recall information.
- `mAP@0.5` evaluates detections at an IoU threshold of 0.5.
- `mAP@0.5:0.95` evaluates performance across multiple IoU thresholds.
- Higher mAP generally indicates better detection performance.

### 7. Confidence Threshold
- Uses `conf=0.25` to filter predictions.
- Predictions below the confidence threshold are ignored.
- Increasing the threshold makes detection more selective.
- Helps control false-positive predictions.

### 8. Object Detection on Images
- Uses the trained `best.pt` model for image prediction.
- Detects PPE objects in custom images.
- Displays bounding boxes and predicted class labels.
- Saves prediction results for further analysis.

### 9. Object Detection on Videos
- Performs object detection frame by frame.
- Detects PPE objects throughout the video.
- Saves processed video output using `save=True`.
- Uses FFmpeg to convert videos into MP4 format.

### 10. Model Visualization
- Displays training batch images and validation predictions.
- Visualizes confusion matrices and training metrics.
- Uses IPython display functions to show images and videos inside Google Colab.

## 🛠️ Tech Stack

- **Python** – Programming language
- **YOLO11** – Object detection model
- **Ultralytics** – YOLO implementation and training
- **Roboflow** – Dataset downloading and management
- **PyTorch** – Deep learning framework used by Ultralytics
- **NumPy** – Numerical operations
- **OpenCV** – Image and video processing
- **Matplotlib** – Visualization
- **FFmpeg** – Video compression and conversion
- **Google Colab** – Cloud-based development environment
- **GPU / NVIDIA CUDA** – Accelerated model training

## 📈 Machine Learning Operations Performed

| Operation | Function / Class | Purpose |
|---|---|---|
| GPU Information | `!nvidia-smi` | Checks GPU availability |
| Library Installation | `pip install ultralytics` | Installs Ultralytics |
| Roboflow Installation | `pip install roboflow` | Installs Roboflow package |
| Library Check | `ultralytics.checks()` | Checks Ultralytics environment |
| Dataset Download | `version.download("yolov11")` | Downloads PPE dataset |
| Dataset Configuration | `data.yaml` | Provides dataset paths and class names |
| Model Loading | `YOLO("yolo11n.pt")` | Loads pretrained YOLO11n model |
| Model Training | `mode=train` | Trains model on custom PPE dataset |
| Training Epochs | `epochs=5` | Sets number of training iterations |
| Image Size | `imgsz=640` | Sets training image resolution |
| Model Evaluation | `mode=val` | Evaluates model on validation data |
| Model Summary | `results.png` | Visualizes training performance |
| Confusion Matrix | `confusion_matrix.png` | Displays classification results |
| Prediction on Images | `mode=predict` | Detects objects in images |
| Prediction on Videos | `mode=predict` | Detects objects in video frames |
| Confidence Threshold | `conf=0.25` | Filters low-confidence predictions |
| Save Predictions | `save=True` | Saves prediction outputs |
| Image Display | `IPyImage()` | Displays detection images |
| File Searching | `glob.glob()` | Finds generated prediction files |
| Video Compression | `ffmpeg` | Converts video to MP4 format |
| Video Encoding | `b64encode()` | Encodes video for notebook display |
| HTML Video Display | `HTML()` | Displays video inside notebook |

## 💡 Key Learnings

1. Understanding YOLO11 object detection architecture.
2. Downloading and preparing custom datasets using Roboflow.
3. Training pretrained YOLO models on custom datasets.
4. Understanding training epochs and image size.
5. Evaluating object detection models using precision, recall, and mAP.
6. Analyzing confusion matrices and training visualizations.
7. Performing object detection on images and videos.
8. Understanding confidence thresholds in object detection.
9. Saving and displaying prediction results.
10. Processing and embedding videos in Google Colab.

## 📁 Project Structure

```text
PPE-Detection-YOLO11/
│
├── dataset/
│   ├── train/
│   │   ├── images/
│   │   └── labels/
│   │
│   ├── valid/
│   │   ├── images/
│   │   └── labels/
│   │
│   ├── test/
│   │   ├── images/
│   │   └── labels/
│   │
│   └── data.yaml
│
├── runs/
│   └── detect/
│       ├── train/
│       │   ├── weights/
│       │   │   ├── best.pt
│       │   │   └── last.pt
│       │   ├── results.png
│       │   └── confusion_matrix.png
│       │
│       └── predict/
│
├── PPE_Detection.ipynb
│
└── README.md
```

## 🚀 Future Improvements

- Train the model for more epochs to improve detection performance.
- Experiment with YOLO11s, YOLO11m, and larger model versions.
- Increase dataset size and diversity.
- Apply data augmentation techniques.
- Improve detection accuracy for different PPE classes.
- Perform real-time PPE detection using a webcam.
- Deploy the trained model in workplace safety monitoring systems.
- Build a dashboard for monitoring PPE compliance.