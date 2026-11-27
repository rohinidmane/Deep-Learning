# 🧠 Character-Level Text Prediction using Simple RNN

This project demonstrates character-level text prediction using a **Simple Recurrent Neural Network (RNN)** with TensorFlow and Keras. The model learns patterns from sample text and predicts the next character based on the previous three characters.

## 📊 What This Project Does

- Processes text at the character level.
- Converts unique characters into numerical indexes.
- Creates input sequences using a sliding window.
- Trains a Simple RNN model to predict the next character.
- Uses an Embedding layer to represent characters as vectors.
- Predicts the next character based on a given input sequence.

## 🔄 Machine Learning Workflow

Import Required Libraries  
⬇️  
Provide Sample Text  
⬇️  
Extract Unique Characters  
⬇️  
Create Character-to-Index Mapping  
⬇️  
Prepare Input Sequences and Target Characters  
⬇️  
Build RNN Model  
⬇️  
Compile the Model  
⬇️  
Train the Model  
⬇️  
Predict the Next Character

## 📊 Dataset Information

This project uses a small manually created text dataset.

**Sample Text:**
```text
hello world
hello programming
```

**Dataset Preparation:**
- Extracts unique characters using `set()`.
- Sorts characters to create a consistent vocabulary.
- Converts characters into numerical indexes.
- Uses a sequence length of 3.
- Predicts the next character from the previous three characters.

**Input Features:**
- Previous 3 characters.

**Target Variable:**
- Next character in the sequence.

## 🧠 Key Concepts Covered

### 1. Recurrent Neural Network (RNN)
- RNN is a neural network designed for sequential data.
- It maintains information from previous steps using a hidden state.
- Commonly used for text processing, language modeling, and sequence prediction.

### 2. Character-Level Text Processing
- Processes text character by character instead of word by word.
- Extracts unique characters from the input text.
- Converts each character into a numerical index using dictionaries.

### 3. Character-to-Index Mapping
- `char_to_idx` maps each character to a unique integer.
- `idx_to_char` converts numerical indexes back into characters.
- Helps the neural network process text in numerical format.

### 4. Sequence Preparation
- Uses a sliding window to create training sequences.
- `seq_length = 3` means the model uses three previous characters to predict the next character.
- Creates input features `X` and target labels `y`.

### 5. Embedding Layer
- Converts integer character indexes into dense vector representations.
- Uses `input_dim=len(chars)` as the vocabulary size.
- Uses `output_dim=10` as the embedding vector size.

### 6. SimpleRNN Layer
- Uses 20 hidden units to learn sequential patterns.
- Processes the embedded character sequences.
- Captures relationships between characters to predict the next character.

### 7. Dense Layer with Softmax
- Produces probabilities for all possible next characters.
- Uses `softmax` activation to generate a probability distribution.
- Selects the character with the highest predicted probability.

### 8. Model Compilation and Training
- Uses `sparse_categorical_crossentropy` as the loss function.
- Uses Adam optimizer to update model weights.
- Uses accuracy as the evaluation metric.
- Trains the model for 200 epochs.

### 9. Next Character Prediction
- Takes a three-character input sequence.
- Converts characters into numerical indexes.
- Uses `model.predict()` to generate probabilities.
- Uses `np.argmax()` to select the most probable character.
- Converts the predicted index back into a character.

## 🛠️ Tech Stack

- **Python** – Programming language
- **NumPy** – Numerical operations and array preparation
- **TensorFlow** – Deep learning framework
- **Keras** – Building and training neural networks
- **SimpleRNN** – Sequential learning layer

## 📈 Machine Learning Operations Performed

| Operation | Function / Class | Purpose |
|---|---|---|
| Library Import | `import numpy as np` | Imports NumPy |
| Unique Characters | `set(text)` | Extracts unique characters |
| Character Sorting | `sorted()` | Creates a consistent character order |
| Character Mapping | Dictionary Comprehension | Maps characters to numerical indexes |
| Sequence Preparation | `text[i:i+seq_length]` | Creates input sequences |
| Target Preparation | `text[i+seq_length]` | Extracts the next character |
| Array Conversion | `np.array()` | Converts input and target lists into arrays |
| Model Creation | `Sequential()` | Builds the neural network |
| Embedding Layer | `Embedding()` | Converts character indexes into vectors |
| RNN Layer | `SimpleRNN(20)` | Learns sequential patterns |
| Output Layer | `Dense()` | Predicts probabilities for the next character |
| Model Compilation | `model.compile()` | Configures loss, optimizer, and metrics |
| Model Training | `model.fit()` | Trains the RNN model |
| Prediction | `model.predict()` | Predicts the next character |
| Highest Probability | `np.argmax()` | Selects the most probable character |

## 💡 Key Learnings

1. Understanding Recurrent Neural Networks and sequential data.
2. Performing character-level text processing.
3. Converting text characters into numerical representations.
4. Preparing input sequences using sliding windows.
5. Understanding Embedding and SimpleRNN layers.
6. Building and training an RNN model using TensorFlow and Keras.
7. Predicting the next character using probability scores.

## 📁 Project Structure

```text
RNN-Character-Prediction/
│
├── RNN_Text_Prediction.ipynb
│
└── README.md
```

## 🚀 Future Improvements

- Train the model on a larger text dataset.
- Increase the sequence length to learn longer patterns.
- Experiment with different numbers of RNN units.
- Implement LSTM and GRU models.
- Generate complete words and sentences.
- Evaluate prediction accuracy on unseen text.