# Part 3: NLP and Sequence Modeling Mini Project

## Project Overview
This project builds an NLP pipeline for customer support text classification and compares:
- traditional text vectorization,
- sequence-based deep learning methods.

The project demonstrates how text data is converted into numerical representations for machine learning models.

---

## Dataset
Dataset used:
Customer Support Text Classification Dataset

Source:
https://drive.google.com/drive/folders/16lHceA9Y0e3BMD6Ru3sOl7PP7yO2_s50?usp=drive_link

Target Labels:
Sentiment categories from customer support messages.

---

## Project Tasks
- Dataset understanding
- Text preprocessing
- TF-IDF vectorization
- Baseline model creation
- LSTM sequence modeling
- NLP concept explanation

---

## Technologies Used
- Python
- Pandas
- NumPy
- NLTK
- TensorFlow / Keras
- Scikit-learn
- Matplotlib
- Seaborn

---

## NLP Pipeline
- Lowercasing
- Removing special characters
- Stopword removal
- Tokenization
- TF-IDF vectorization
- Sequence tokenization
- Padding sequences

---

## Models Used

### Baseline Model
- Logistic Regression with TF-IDF

### Sequence Model
- LSTM (Long Short-Term Memory)

---

## Evaluation Metrics
- Accuracy
- Confusion Matrix
- Classification Report

---

## LSTM Architecture
- Embedding Layer
- LSTM Layer
- Dense Output Layer

Loss Function:
- Sparse Categorical Crossentropy

Optimizer:
- Adam

---

## Repository Structure

part-3-nlp-sequence-modeling/
│
├── README.md
├── notebook.ipynb
├── requirements.txt
└── results/
    ├── model_evaluation.csv
    └── sample_predictions.txt

---

## Results
The project successfully demonstrated:
- text preprocessing,
- numerical text representation,
- sequence modeling using LSTM.

---

## Key Learnings
- Importance of text vectorization
- Sequence dependency handling
- RNN vs LSTM
- Attention and transformers

---

## Important Instructions Followed
- Original dataset files were not modified
- Dataset files were not uploaded to GitHub
- Repository contains clean and organized code
- Separate repository maintained for this part only

---

## Future Improvements
- Transformer-based NLP models
- BERT fine-tuning
- Attention mechanisms
- Multi-language support