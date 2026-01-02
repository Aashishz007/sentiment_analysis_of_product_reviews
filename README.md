# sentiment_analysis_of_product_reviews

This project focuses on **binary sentiment analysis** of product reviews using **Natural Language Processing (NLP)** and **Deep Learning**.  
The goal is to classify reviews as **positive** or **negative** based on their textual content.

The model leverages:
- Text preprocessing and tokenization
- Pre-trained GloVe word embeddings
- LSTM (Long Short-Term Memory) neural networks

---

## Problem Statement

Online product reviews contain valuable customer opinions, but analyzing them manually is inefficient.  
This project automates sentiment detection to help:
- Understand customer satisfaction
- Analyze product feedback
- Support business decision-making

---

## Dataset Description

- The dataset consists of raw textual product reviews.
- Each review is associated with a binary sentiment label:
  - `1` → Positive
  - `0` → Negative
- Reviews vary in length and structure, requiring preprocessing before model training.

---

## Project Pipeline

### 1. Data Loading
- Raw review text and labels are loaded into Python lists.
- No preprocessing is applied at this stage.

---

### 2. Sentence Processing
- Reviews are converted into structured sentence formats.
- This step helps normalize text and prepare it for tokenization.

---

### 3. Text Preprocessing
Text preprocessing includes:
- Lowercasing all text
- Removing unnecessary characters (if applicable)
- Tokenizing text using `keras.preprocessing.text`
- Converting words into integer indices
- Padding sequences to ensure uniform length

This step converts raw text into numerical form suitable for deep learning models.

---

### 4. Train–Validation Split
- The dataset is randomly split into:
  - Training set
  - Validation/Test set
- Each review is represented as a padded sequence of word indices.
- This helps measure the model’s generalization ability.

---

### 5. Word Embedding with GloVe

To represent semantic meaning:
- **GloVe (Global Vectors for Word Representation)** embeddings are used.
- Each word is mapped to a **100-dimensional vector**.
- An embedding matrix is created using the pre-trained GloVe vectors.
- Words not found in GloVe are initialized randomly.

📌 GloVe Dataset:  
https://nlp.stanford.edu/projects/glove/

---

### 6. Model Architecture

The model uses an **LSTM-based neural network** designed for sequential text data.

**Key components:**
- Embedding layer initialized with GloVe vectors
- LSTM layer to capture contextual dependencies
- Dropout layer to prevent overfitting
- Dense output layer with sigmoid activation

---

### 7. Training Configuration

- Model type: LSTM
- Activation function: `sigmoid`
- Loss function: `binary_crossentropy`
- Optimizer: Adam
- Evaluation metric: Accuracy

The model is trained on labeled review data to learn sentiment patterns.

---

## Model Output

- Produces a probability score between `0` and `1`
- Output interpretation:
  - Score ≥ 0.5 → Positive sentiment
  - Score < 0.5 → Negative sentiment

---

## Technologies & Libraries

- Python
- Keras / TensorFlow
- NumPy
- GloVe Word Embeddings
- LSTM Neural Networks

---

## Advantages of Using LSTM
- Captures long-term dependencies in text
- Handles variable-length input sequences
- Performs well on sentiment classification tasks

---

## Limitations
- Binary sentiment only (no neutral class)
- Performance depends on quality of preprocessing
- Out-of-vocabulary words may reduce accuracy

---

## Future Enhancements
- Multi-class sentiment classification
- Use of Bi-LSTM or GRU
- Attention mechanism
- Transformer-based models (e.g., BERT)
- Improved text cleaning and lemmatization

---

## Conclusion

This project demonstrates how deep learning and word embeddings can be combined to effectively perform sentiment analysis on product reviews.  
Using GloVe embeddings with LSTM provides meaningful contextual understanding of text data.
