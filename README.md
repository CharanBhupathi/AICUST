# E-commerce Intent Classification using DistilBERT

## Overview
This project builds a Natural Language Processing (NLP) model to classify customer queries in an e-commerce environment into predefined intent categories. The system uses the DistilBERT transformer model and fine-tunes it on a labeled dataset of customer instructions.

## Objective
Automatically identify the intent behind customer queries such as product inquiry, refund request, order status, complaint, etc., to enable faster and more efficient customer support automation.

## Model
DistilBERT (distilbert-base-uncased) – a lightweight Transformer architecture fine-tuned for multi-class text classification.

## Dataset
~19,000 labeled e-commerce customer queries used for training and evaluation.

## Technologies Used
- Python
- HuggingFace Transformers
- PyTorch
- Scikit-learn
- Pandas
- Matplotlib
- Google Colab

## Workflow
1. Data cleaning and preprocessing
2. Label encoding of intent classes
3. Tokenization using DistilBERT tokenizer
4. Train/Test split
5. Fine-tuning DistilBERT model
6. Model evaluation using Precision, Recall, and F1-score
7. Visualization of performance metrics

## Results
The model achieved high classification accuracy with strong per-class F1 scores, demonstrating effective intent detection on unseen customer queries.

## Applications
- Automated customer support systems
- E-commerce chatbots
- Query routing systems
- Customer intent analytics

## Note
Trained model files are excluded from the repository due to GitHub file size limitations.
