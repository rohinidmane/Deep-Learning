# 🏦 Bank Term Deposit Prediction – Deep Learning (ANN)

This project demonstrates **Artificial Neural Networks (ANN)** using TensorFlow and Keras to predict whether a bank customer will subscribe to a term deposit. The project uses the Bank Marketing dataset and applies data preprocessing, categorical encoding, feature scaling, neural network training, and performance visualization.

## 📊 What This Project Does

- Loads the Bank Marketing dataset.
- Combines training and testing datasets for preprocessing.
- Removes the `duration` feature to avoid using information that may not be available before a marketing call.
- Encodes the target variable into binary values.
- Converts categorical features into numerical features using One-Hot Encoding.
- Applies feature scaling using StandardScaler.
- Builds a feed-forward Artificial Neural Network.
- Trains the model using TensorFlow and Keras.
- Tracks training and validation accuracy and loss.
- Visualizes model accuracy and loss over epochs.
- Predicts whether a customer is likely to subscribe to a term deposit.

## 🔄 Machine Learning Workflow

Load Bank Marketing Dataset  
            ⬇  
Combine Training and Testing Data  
            ⬇  
Remove Duration Feature  
            ⬇  
Encode Target Variable  
            ⬇  
Separate Input Features (X) and Target (y)  
            ⬇  
Encode Categorical Features using One-Hot Encoding  
            ⬇  
Feature Scaling using StandardScaler  
            ⬇  
Train-Test Split (80% Training, 20% Testing)  
            ⬇
Build Artificial Neural Network  
            ⬇ 
Compile the Model  
            ⬇  
Train the Model using `fit()`  
            ⬇ 
Evaluate Training and Validation Performance  
            ⬇ 
Visualize Accuracy and Loss  
            ⬇  
Predict Term Deposit Subscription

## 📊 Dataset Information

**Dataset:** Bank Term Deposit Predictions

**Source:** Kaggle – Bank Term Deposit Predictions

- **Input Features:** Customer demographic, financial, and marketing campaign information.
- **Target Variable:** `y`
- **Target Classes:** `yes` and `no`

### Input Features

1. `age` – Age of the customer.
2. `job` – Type of job.
3. `marital` – Marital status.
4. `education` – Education level.
5. `default` – Whether the customer has credit in default.
6. `balance` – Average yearly balance in euros.
7. `housing` – Whether the customer has a housing loan.
8. `loan` – Whether the customer has a personal loan.
9. `contact` – Communication type.
10. `day` – Last contact day of the month.
11. `month` – Last contact month.
12. `campaign` – Number of contacts during the current campaign.
13. `pdays` – Days since the customer was contacted in a previous campaign.
14. `previous` – Number of contacts before the current campaign.
15. `poutcome` – Outcome of the previous marketing campaign.

### Target Variable

- `y` – Whether the customer subscribed to a term deposit.
- `yes` → 1
- `no` → 0

**Machine Learning Task:** Binary Classification

**Goal:** Predict whether a customer will subscribe to a bank term deposit.

## 🧠 Key Concepts Covered

### 1. Artificial Neural Network (ANN)

- ANN is a deep learning model inspired by the structure of the human brain.
- It consists of interconnected neurons arranged in layers.
- Neural networks learn patterns from data by adjusting weights during training.
- Used for classification, regression, and other machine learning tasks.

### 2. Data Preprocessing

- Combined training and testing datasets using `pd.concat()`.
- Removed the `duration` column.
- Converted the target variable into numerical values.
- Separated input features and output target.

### 3. One-Hot Encoding

- Used `pd.get_dummies()` to convert categorical features into numerical columns.
- Applied `drop_first=True` to remove one category from each encoded feature group.
- Helps the neural network process categorical data.

### 4. Feature Scaling

- Used `StandardScaler()` to standardize numerical input features.
- Transforms features to have a mean of approximately 0 and standard deviation of approximately 1.
- Helps neural networks train more effectively.

### 5. Sequential Model

- Used `Sequential()` to create a feed-forward neural network.
- Layers are arranged in a sequential order.
- Data flows from the input layer through hidden layers to the output layer.

### 6. Dense Layer

Used `Dense()` to create fully connected neural network layers.

**Model Architecture:**

Input Layer  
    ⬇  
Hidden Layer – 32 Neurons, ReLU  
    ⬇  
Hidden Layer – 16 Neurons, ReLU  
    ⬇ 
Output Layer – 1 Neuron, Sigmoid

- `Dense(32)` – First hidden layer with 32 neurons.
- `Dense(16)` – Second hidden layer with 16 neurons.
- `Dense(1)` – Output layer with one neuron.

### 7. Activation Functions

- **ReLU:** Used in hidden layers to introduce non-linearity and help the network learn complex patterns.
- **Sigmoid:** Used in the output layer to produce a probability between 0 and 1 for binary classification.

### 8. Model Compilation

Used `model.compile()` to configure the learning process.

- **Loss Function:** `binary_crossentropy` – Measures the error for binary classification.
- **Optimizer:** `SGD` – Updates model weights during training using Stochastic Gradient Descent.
- **Metric:** `accuracy` – Measures the percentage of correct predictions.

### 9. Model Training

- Used `model.fit()` to train the neural network.
- `epochs=25` – Trains the model for 25 complete passes through the training data.
- `batch_size=32` – Processes 32 samples in each batch.
- `validation_split=0.1` – Uses 10% of the training data for validation.
- `verbose=1` – Displays training progress and metrics.
- The `History` object stores training and validation metrics.

### 10. Model Accuracy Visualization

- Used Matplotlib to plot training accuracy and validation accuracy.
- Helps observe how model accuracy changes across epochs.
- Can help identify underfitting or overfitting.

### 11. Model Loss Visualization

- Plotted training loss and validation loss.
- Helps monitor the model's error during training.
- A decreasing loss generally indicates that the model is learning.

## 🛠️ Tech Stack

- **Python** – Programming language.
- **NumPy** – Numerical operations.
- **Pandas** – Data manipulation and analysis.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **Scikit-learn** – Train-test splitting, encoding, feature scaling, and evaluation metrics.
- **TensorFlow** – Deep learning framework.
- **Keras** – Neural network model building and training.

## 📈 Machine Learning Operations Performed

| Operation            | Function / Class    | Purpose                                              |
|----------------------|---------------------|------------------------------------------------------|
| Dataset Loading      | `pd.read_csv()`     | Loads training and testing datasets                  |
| Dataset Combining    | `pd.concat()`       | Combines training and testing data                   |
| Feature Removal      | `drop()`            | Removes the duration feature                         |
| Target Encoding      | `map()`             | Converts yes/no target values into 1/0               |
| Categorical Encoding | `pd.get_dummies()`  | Converts categorical features into numerical columns |
| Feature Scaling      | `StandardScaler()`  | Standardizes input features                          |
| Train-Test Split     | `train_test_split()`| Splits data into training and testing sets           |
| Model Creation       | `Sequential()`      | Creates a sequential neural network                  |
| Layer Creation       | `Dense()`           | Adds fully connected neural network layers           |
| Model Compilation    | `model.compile()`   | Configures loss, optimizer, and metrics              |
| Model Training       | `model.fit()`       | Trains the neural network                            |
| Accuracy Plot        | `plt.plot()`        | Visualizes training and validation accuracy          |
| Loss Plot            | `plt.plot()`        | Visualizes training and validation loss              |

## 💡 Key Learnings

1. Understood the fundamentals of Artificial Neural Networks.
2. Learned to build a feed-forward neural network using TensorFlow and Keras.
3. Practiced preprocessing categorical and numerical data.
4. Learned One-Hot Encoding for categorical variables.
5. Understood the importance of feature scaling in neural networks.
6. Learned the role of Dense layers and activation functions.
7. Understood binary cross-entropy, SGD optimizer, and accuracy metrics.
8. Practiced training a neural network using epochs and batch size.
9. Learned to monitor training and validation performance.
10. Visualized model accuracy and loss using Matplotlib.

## 📁 Project Structure

```text
Bank-Term-Deposit-ANN/
│
├── train.csv
├── test.csv
│
├── Bank_Term_Deposit_ANN.ipynb
│
└── README.md
```

## 🚀 Future Improvements

- Evaluate the model using accuracy, precision, recall, F1-score, and confusion matrix.
- Handle class imbalance using appropriate resampling or class weights.
- Experiment with different hidden layers and neuron counts.
- Try optimizers such as Adam and RMSprop.
- Apply early stopping to prevent overfitting.
- Tune batch size, epochs, and learning rate.
- Save the trained model and preprocessing objects for future predictions.
- Build an interactive term deposit prediction application using Streamlit or Flask.
