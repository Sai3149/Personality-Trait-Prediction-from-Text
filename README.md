# Personality Trait Prediction from Text Using Transformer Embeddings and Deep Sequence Modeling Techniques

## Overview

This project is an AI-based Personality Trait Prediction System that predicts MBTI (Myers–Briggs Type Indicator) personality types from textual data using Transformer Embeddings and Deep Learning techniques.

The system analyzes user-written text and predicts one of the 16 MBTI personality types using:
- BERT Transformer Embeddings
- Bi-LSTM Deep Sequence Modeling
- Natural Language Processing (NLP)
- Deep Learning Models


## Features

- Predicts 16 MBTI personality types
- Uses BERT for contextual understanding
- Uses Bi-LSTM for sequence learning
- Real-time personality prediction
- User-friendly web interface
- Dashboard and visualization support
- Text preprocessing and tokenization
- Flask-based web application

## Technologies Used

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- Python
- Flask

### Machine Learning / NLP
- TensorFlow
- Transformers (HuggingFace)
- BERT
- Bi-LSTM
- Scikit-learn
- Pandas
- NumPy


## Project Architecture

1. Text Input
2. Text Preprocessing
3. BERT Tokenization
4. Transformer Embedding Generation
5. Bi-LSTM Sequence Modeling
6. Personality Classification
7. MBTI Prediction Result


## MBTI Personality Types

The system predicts the following 16 personality types:

- INTJ
- INTP
- ENTJ
- ENTP
- INFJ
- INFP
- ENFJ
- ENFP
- ISTJ
- ISFJ
- ESTJ
- ESFJ
- ISTP
- ISFP
- ESTP
- ESFP


## Dataset

Dataset used:
- Kaggle MBTI Personality Dataset

The dataset contains textual posts associated with MBTI personality labels.


## Model Performance

| Model | Accuracy |
|------|------|
| SVM + TF-IDF | 58.4% |
| Word2Vec + LSTM | 62.1% |
| BERT + Dense | 68.5% |
| Proposed BERT + Bi-LSTM | 74.2% |

---

## Installation

### Clone Repository

```bash
git clone https://github.com/Sai3149/Personality-Trait-Prediction-from-Text.git
```

### Move into Project Folder

```bash
cd Personality-Trait-Prediction-from-Text
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

## Run the Project

```bash
python app.py
```

The application will run on:

```text
http://127.0.0.1:8081
```

## Project Structure

```text
├── app.py
├── train_model.py
├── predict_types.py
├── requirements.txt
├── templates/
├── static/
├── models/
└── dataset/
```

## Screenshots

### Home Page
- Personality prediction landing page

### Input Interface
- User enters text for analysis

### MBTI Result Interface
- Displays predicted personality type and radar chart

## Advantages

- Automatic personality analysis
- Context-aware prediction
- Improved accuracy using Transformer models
- Supports recruitment and behavioral analysis
- Personalized recommendation capability

## Applications

- Recruitment and HR Analytics
- Social Media Analysis
- Mental Health Research
- Customer Behavior Analysis
- Personalized Recommendation Systems
- Human–Computer Interaction

## Future Enhancements

- Multimodal personality analysis
- Support for multiple languages
- Explainable AI integration
- Improved class balancing
- Real-time social media integration

## Authors

Developed as a Major Project for Personality Trait Prediction using NLP and Deep Learning Techniques.


## License

This project is developed for educational and research purposes.
