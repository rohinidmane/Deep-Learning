# 🔢 Handwritten Digit Recognition using CNN – MNIST Dataset

This project demonstrates **Convolutional Neural Networks (CNN)** using TensorFlow and Keras to recognize handwritten digits from images. It uses the MNIST dataset, which contains grayscale images of handwritten digits from 0 to 9.

The project covers image preprocessing, normalization, reshaping, CNN model building, model training, evaluation, and predicting digits from custom images.

## 📊 What This Project Does

- Loads the MNIST handwritten digit dataset.
- Displays sample handwritten digit images.
- Normalizes pixel values between 0 and 1.
- Reshapes images into the required CNN input format.
- Builds a Convolutional Neural Network using Keras.
- Trains the CNN model for digit classification.
- Evaluates model performance using test accuracy.
- Loads custom handwritten digit images.
- Preprocesses custom images for prediction.
- Predicts handwritten digits from custom images using the trained model.

## 🔄 Machine Learning Workflow

Load MNIST Dataset  
⬇️  
Explore Sample Images  
⬇️  
Normalize Pixel Values (0–255 to 0–1)  
⬇️  
Reshape Images into CNN Input Format  
⬇️  
Build CNN Model  
⬇️  
Compile the Model  
⬇️  
Train the Model  
⬇️  
Evaluate Model Performance  
⬇️  
Load Custom Handwritten Images  
⬇️  
Resize and Convert Images to Grayscale  
⬇️  
Normalize and Reshape Custom Images  
⬇️  
Predict Handwritten Digits  
⬇️  
Display Predicted Digit using `argmax()`

## 📊 Dataset Information

**Dataset:** MNIST Handwritten Digit Dataset

**Source:** TensorFlow Keras built-in dataset.

- **Training Images:** 60,000
- **Testing Images:** 10,000
- **Image Size:** 28 × 28 pixels
- **Color Format:** Grayscale
- **Number of Classes:** 10

### Target Classes

The dataset contains handwritten digits from:

- 0 – Zero
- 1 – One
- 2 – Two
- 3 – Three
- 4 – Four
- 5 – Five
- 6 – Six
- 7 – Seven
- 8 – Eight
- 9 – Nine

**Machine Learning Task:** Multi-Class Classification

**Goal:** Recognize and classify handwritten digit images into one of the ten classes (0–9).

## 🧠 Key Concepts Covered

### 1. MNIST Dataset Loading

- Used `tf.keras.datasets.mnist.load_data()` to load the MNIST dataset.
- Dataset contains 28 × 28 grayscale images.
- Each image represents a handwritten digit from 0 to 9.
- Divided into training and testing datasets.

### 2. Image Visualization

- Used `plt.matshow()` to display sample handwritten digit images.
- Helps understand the image structure and pixel representation.

### 3. Image Normalization

- Divided pixel values by 255.0.
- Original pixel values range from 0 to 255.
- Converted pixel values into the range 0 to 1.
- Helps improve neural network training.

### 4. Image Reshaping

- Used `reshape()` to convert image dimensions into the required CNN format.
- Original image shape: `(28, 28)`.
- Reshaped image format: `(28, 28, 1)`.
- The last dimension represents one grayscale channel.
- `-1` automatically determines the number of images.

### 5. Convolutional Neural Network (CNN)

- CNN is a deep learning algorithm mainly used for image recognition and computer vision.
- It automatically learns important image features such as edges, shapes, and patterns.
- Uses convolution and pooling layers to extract image features.

### 6. Conv2D Layer

- Used `Conv2D()` to extract image features.
- First convolutional layer uses 32 filters of size 3 × 3.
- Second convolutional layer uses 64 filters of size 3 × 3.
- ReLU activation introduces non-linearity.
- Helps the model learn different patterns from handwritten images.

### 7. MaxPooling2D Layer

- Used `MaxPooling2D((2,2))` to reduce feature map dimensions.
- Selects the maximum value from each 2 × 2 region.
- Reduces computational complexity.
- Helps retain important image features.

### 8. Flatten Layer

- Used `Flatten()` to convert 2D feature maps into a one-dimensional vector.
- Makes the extracted features suitable for fully connected Dense layers.

### 9. Dense Layer

- Used `Dense(64, activation='relu')` to learn complex patterns from extracted features.
- Used `Dense(10, activation='softmax')` as the output layer.
- Produces probabilities for all ten digit classes.

### 10. Model Architecture

Built a CNN model using `models.Sequential()`.

**CNN Architecture:**

Input Image (28 × 28 × 1)  
⬇️  
Conv2D (32 Filters, 3 × 3, ReLU)  
⬇️  
MaxPooling2D (2 × 2)  
⬇️  
Conv2D (64 Filters, 3 × 3, ReLU)  
⬇️  
MaxPooling2D (2 × 2)  
⬇️  
Flatten  
⬇️  
Dense (64 Neurons, ReLU)  
⬇️  
Dense (10 Neurons, Softmax)

### 11. Model Compilation

Used `model.compile()` to configure the CNN model.

- **Optimizer:** `adam` – Updates model weights during training.
- **Loss Function:** `sparse_categorical_crossentropy` – Used for multi-class classification with integer class labels.
- **Metric:** `accuracy` – Measures the percentage of correctly classified images.

### 12. Model Training

- Used `model.fit()` to train the CNN model.
- `epochs=5` – Trains the model for five complete passes through the training dataset.
- `validation_data=(x_test, y_test)` – Uses test data to monitor validation performance during training.

### 13. Model Evaluation

- Used `model.evaluate()` to evaluate the trained model on test data.
- Returns test loss and test accuracy.
- Helps measure how well the model recognizes unseen handwritten digits.

### 14. Custom Image Prediction

- Used PIL (`Image`) to load custom handwritten digit images.
- Converted images into grayscale using `convert('L')`.
- Resized images to 28 × 28 pixels.
- Converted images into NumPy arrays.
- Normalized pixel values.
- Reshaped images into `(1, 28, 28, 1)` format.
- Used `model.predict()` to generate class probabilities.
- Used `np.argmax()` to identify the digit with the highest predicted probability.

**Prediction Workflow:**

Custom Image  
⬇️  
Resize to 28 × 28  
⬇️  
Convert to Grayscale  
⬇️  
Normalize Pixel Values  
⬇️  
Reshape to CNN Input Format  
⬇️  
CNN Model Prediction  
⬇️  
`np.argmax()`  
⬇️  
Predicted Digit (0–9)

## 🛠️ Tech Stack

- **Python** – Programming language.
- **NumPy** – Numerical operations and image array conversion.
- **Matplotlib** – Image visualization.
- **TensorFlow** – Deep learning framework.
- **Keras** – CNN model building and training.
- **PIL (Pillow)** – Loading, resizing, and processing custom images.

## 📈 Machine Learning Operations Performed

| Operation | Function / Class | Purpose |
|---|---|---|
| Dataset Loading | `tf.keras.datasets.mnist.load_data()` | Loads MNIST handwritten digit images |
| Image Visualization | `plt.matshow()` | Displays sample digit images |
| Normalization | `/ 255.0` | Scales pixel values between 0 and 1 |
| Image Reshaping | `reshape()` | Converts images into CNN input format |
| Model Creation | `models.Sequential()` | Creates a sequential CNN model |
| Convolution | `layers.Conv2D()` | Extracts image features |
| Pooling | `layers.MaxPooling2D()` | Reduces feature map dimensions |
| Flattening | `layers.Flatten()` | Converts feature maps into a 1D vector |
| Dense Layer | `layers.Dense()` | Learns patterns and classifies digits |
| Model Compilation | `model.compile()` | Configures optimizer, loss, and metrics |
| Model Training | `model.fit()` | Trains the CNN model |
| Model Evaluation | `model.evaluate()` | Evaluates test performance |
| Image Loading | `Image.open()` | Loads custom handwritten images |
| Grayscale Conversion | `convert('L')` | Converts images into grayscale |
| Image Resizing | `resize()` | Resizes images to 28 × 28 |
| Prediction | `model.predict()` | Predicts digit class probabilities |
| Class Identification | `np.argmax()` | Returns the digit with the highest probability |

## 💡 Key Learnings

1. Understood the fundamentals of Convolutional Neural Networks.
2. Learned to load and explore the MNIST dataset.
3. Practiced image normalization and reshaping.
4. Understood convolution and pooling operations.
5. Learned the purpose of Conv2D, MaxPooling2D, Flatten, and Dense layers.
6. Built a CNN model using TensorFlow and Keras.
7. Understood softmax activation and sparse categorical cross-entropy.
8. Trained and evaluated a deep learning model.
9. Learned to preprocess custom images using PIL.
10. Practiced predicting handwritten digits using a trained CNN model.

## 📁 Project Structure

```text
Handwritten-Digit-Recognition-CNN/
│
├── Handwritten_Digit_CNN.ipynb
│
├── imgof3.png
├── imgof7.png
│
└── README.md
```

## 🚀 Future Improvements

- Train the CNN model for more epochs and experiment with different architectures.
- Add Dropout layers to reduce overfitting.
- Experiment with different optimizers and learning rates.
- Display prediction probabilities for all ten digit classes.
- Test the model with more handwritten digit images.
- Save the trained CNN model for future predictions.
- Build an interactive handwritten digit recognition application using Streamlit or Flask.