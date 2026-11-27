# 🧠 Artificial Neural Network – Forward Propagation from Scratch

This project demonstrates the fundamentals of **Artificial Neural Networks (ANN)** by implementing forward propagation manually using Python and NumPy. It covers weight and bias initialization, the Sigmoid activation function, matrix multiplication, predicted output calculation, and Mean Squared Error (MSE) loss calculation using simple datasets.

## 📊 What This Project Does

- Creates simple datasets using NumPy.
- Initializes weights and biases randomly.
- Defines the Sigmoid activation function.
- Implements forward propagation manually.
- Calculates hidden layer outputs.
- Computes final predicted outputs.
- Calculates model loss using Mean Squared Error.
- Demonstrates neural networks with one and two input features.

## 🔄 Neural Network Workflow

Create Input Dataset (X) and Target (y)  
⬇️  
Initialize Weights and Biases  
⬇️  
Define Sigmoid Activation Function  
⬇️  
Input Layer to Hidden Layer  
⬇️  
Calculate Weighted Sum (Z1)  
⬇️  
Apply Sigmoid Activation (A1)  
⬇️  
Hidden Layer to Output Layer  
⬇️  
Calculate Predicted Output (Z2)  
⬇️  
Calculate Mean Squared Error (MSE) Loss

## 📊 Dataset Information

**Dataset:** Simple Custom Numerical Dataset

This project uses two manually created datasets.

### Dataset 1: Single Input Feature

- **Input Features:** 1
- **Hidden Neurons:** 2
- **Output Neurons:** 1
- **Input Values:** 0, 1, 2, 3
- **Target Values:** 0, 1, 2, 3

**Goal:** Understand forward propagation using a neural network with one input feature.

### Dataset 2: Two Input Features

- **Input Features:** 2
- **Hidden Neurons:** 2
- **Output Neurons:** 1
- **Input Values:** (0,0), (0,1), (1,0), (1,1)
- **Target Values:** 0, 1, 1, 2

**Goal:** Understand how a neural network processes multiple input features to predict the sum of inputs.

**Machine Learning Task:** Basic Neural Network Regression Demonstration

## 🧠 Key Concepts Covered

### 1. Artificial Neural Network (ANN)

- ANN is a computing model inspired by the human brain.
- It consists of interconnected neurons organized into layers.
- Neural networks learn relationships between input features and target values by adjusting weights and biases.
- This project demonstrates the basic structure of a feed-forward neural network.

### 2. Weight Initialization

- Weights determine the strength of connections between neurons.
- Used `np.random.randn()` to initialize weights with random values.
- Different weight matrices are created for input-to-hidden and hidden-to-output connections.

**Weight Matrices:**

- `W1` – Weights between input and hidden layers.
- `W2` – Weights between hidden and output layers.

### 3. Bias Initialization

- Bias is an additional parameter added to the weighted sum.
- Helps the neural network adjust its output.
- Initialized biases using `np.zeros()`.

**Bias Variables:**

- `b1` – Bias for the hidden layer.
- `b2` – Bias for the output layer.

### 4. Activation Function – Sigmoid

- Used the Sigmoid activation function to introduce non-linearity.
- Converts input values into a range between 0 and 1.
- Helps the hidden layer learn non-linear relationships.

**Formula:**

\[
\sigma(x)=\frac{1}{1+e^{-x}}
\]

### 5. Forward Propagation

- Forward propagation is the process of passing input data through the neural network to generate predictions.
- Data moves from the input layer to the hidden layer and then to the output layer.
- Uses weights, biases, and activation functions to calculate outputs.

**Step 1: Input to Hidden Layer**

\[
Z_1 = XW_1+b_1
\]

\[
A_1 = \sigma(Z_1)
\]

**Step 2: Hidden to Output Layer**

\[
Z_2 = A_1W_2+b_2
\]

\[
Output=Z_2
\]

No activation function is applied to the output layer because the examples demonstrate regression.

### 6. Matrix Multiplication

- Used `np.dot()` to perform matrix multiplication.
- Combines input values with weights.
- Calculates weighted sums for neurons in each layer.
- Helps process multiple input features simultaneously.

### 7. Neural Network Architecture

**Dataset 1: 1–2–1 Architecture**

Input Layer (1 Feature)  
⬇️  
Hidden Layer (2 Neurons, Sigmoid)  
⬇️  
Output Layer (1 Neuron, Linear Output)

**Dataset 2: 2–2–1 Architecture**

Input Layer (2 Features)  
⬇️  
Hidden Layer (2 Neurons, Sigmoid)  
⬇️  
Output Layer (1 Neuron, Linear Output)

### 8. Mean Squared Error (MSE)

- Used MSE to calculate the difference between actual and predicted values.
- Measures the average squared prediction error.
- A lower MSE generally indicates better prediction performance.

**Formula:**

\[
MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
\]

Where:
- \(y_i\) – Actual value.
- \(\hat{y}_i\) – Predicted value.
- \(n\) – Number of samples.

## 🛠️ Tech Stack

- **Python** – Programming language.
- **NumPy** – Numerical operations, arrays, matrix multiplication, and weight initialization.

## 📈 Machine Learning Operations Performed

| Operation | Function / Class | Purpose |
|---|---|---|
| Dataset Creation | `np.array()` | Creates input and target datasets |
| Random Seed | `np.random.seed()` | Ensures reproducible random values |
| Weight Initialization | `np.random.randn()` | Initializes neural network weights |
| Bias Initialization | `np.zeros()` | Initializes bias values |
| Activation Function | `sigmoid()` | Applies Sigmoid activation |
| Matrix Multiplication | `np.dot()` | Calculates weighted sums |
| Forward Propagation | `Z1 = XW1 + b1` | Calculates hidden layer input |
| Hidden Layer Output | `sigmoid(Z1)` | Calculates activated hidden layer output |
| Output Calculation | `Z2 = A1W2 + b2` | Calculates final predicted output |
| Loss Calculation | `np.mean()` | Calculates Mean Squared Error |

## 💡 Key Learnings

1. Understood the basic structure of Artificial Neural Networks.
2. Learned how weights and biases are initialized.
3. Understood the role of activation functions.
4. Practiced implementing the Sigmoid activation function.
5. Learned forward propagation step by step.
6. Understood matrix multiplication in neural networks.
7. Learned how input data moves between neural network layers.
8. Practiced calculating predicted outputs manually.
9. Understood Mean Squared Error for regression problems.
10. Learned to implement a basic neural network using NumPy without deep learning libraries.

## 📁 Project Structure

```text
ANN-Forward-Propagation/
│
├── ANN_Forward_Propagation.ipynb
│
└── README.md
```

## 🚀 Future Improvements

- Implement backward propagation manually.
- Calculate gradients for weights and biases.
- Update weights using Gradient Descent.
- Train the network for multiple epochs.
- Compare Sigmoid, ReLU, and Tanh activation functions.
- Experiment with different hidden layer sizes.
- Implement a complete neural network from scratch using NumPy.