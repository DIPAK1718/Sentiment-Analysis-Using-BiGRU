# Sentiment Analysis Using BiGRU

A deep learning-based text emotion classification application built using **TensorFlow, Keras, BiGRU, and FastAPI**. The application analyzes user-provided text and predicts the underlying emotion across six different emotion categories.

## Project Overview

Understanding emotions expressed through text is an important task in Natural Language Processing (NLP).

This project uses a **Bidirectional Gated Recurrent Unit (BiGRU)** neural network to learn contextual information from text sequences and classify them into one of six emotion categories.

The trained model is integrated with a FastAPI backend to provide predictions through a REST API.

## Key Features

- Text preprocessing and normalization.
- Tokenization using a trained Keras Tokenizer.
- Sequence padding and truncation.
- Deep learning-based emotion classification using BiGRU.
- Six emotion classification categories.
- FastAPI backend for model inference.
- REST API endpoint for real-time text predictions.
- Pre-trained model and tokenizer loading.

## Emotion Categories

The model predicts one of the following six emotions:

| Label | Emotion |
|---|---|
| 0 | Sadness |
| 1 | Joy |
| 2 | Love |
| 3 | Anger |
| 4 | Fear |
| 5 | Surprise |

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| TensorFlow | Deep learning framework |
| Keras | Neural network implementation |
| BiGRU | Text sequence classification |
| NLP | Text preprocessing |
| NumPy | Numerical operations |
| FastAPI | Backend API development |
| Uvicorn | ASGI server |
| HTML, CSS, JavaScript | Frontend interface |

## Model Architecture

The project uses a Bidirectional GRU (BiGRU) architecture.

A GRU is a recurrent neural network architecture designed to process sequential data. A Bidirectional GRU processes text sequences in both forward and backward directions, allowing the network to learn contextual information from both sides of a sequence.

**Workflow:**

1. Input text
2. Text preprocessing
3. Tokenization
4. Sequence padding
5. BiGRU neural network
6. Emotion prediction

## Text Preprocessing

Before passing text to the model, the application applies preprocessing operations:

- Converts text to lowercase.
- Removes apostrophes.
- Removes special characters.
- Removes extra whitespace.
- Converts text into token sequences.
- Applies padding and truncation to a fixed sequence length of 50.

## Project Structure

```text
Sentiment-Analysis-Using-BiGRU/
│
├── Artifacts/
│   ├── BiGRU_Modle.keras
│   └── tokenizer.pkl
│
├── static/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── main.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/DIPAK1718/Sentiment-Analysis-Using-BiGRU.git
```

### 2. Navigate to the Project Directory

```bash
cd Sentiment-Analysis-Using-BiGRU
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the FastAPI Application

```bash
uvicorn main:app --reload
```

The application will run at:

```text
http://127.0.0.1:8000
```

## API Documentation

FastAPI automatically generates interactive API documentation.

After starting the server, visit:

**Swagger UI:**

```text
http://127.0.0.1:8000/docs
```

**ReDoc:**

```text
http://127.0.0.1:8000/redoc
```

### Prediction Endpoint

| Property | Value |
|---|---|
| Method | POST |
| Endpoint | `/predict` |
| Content-Type | `application/json` |
| Purpose | Predict emotion from input text |

### Example Request

```json
{
  "text": "I am feeling very happy today."
}
```

Use the Swagger UI to test the endpoint and inspect the actual prediction response.

## Model Artifacts

The `Artifacts` directory contains the files required for inference:

- **BiGRU_Modle.keras:** Trained BiGRU deep learning model.
- **tokenizer.pkl:** Previously fitted tokenizer used to convert text into sequences.

Both artifacts must be available at the expected paths for the API to load successfully.

## Future Improvements

- Improve model performance through hyperparameter tuning.
- Experiment with advanced NLP architectures such as LSTM and Transformer-based models.
- Add model evaluation metrics and a confusion matrix.
- Improve handling of ambiguous and complex text.
- Deploy the application to a cloud platform.

## Author

**Dipak Chaudhari**

- GitHub: [@DIPAK1718](https://github.com/DIPAK1718)
- LinkedIn: [dipak-chaudhari-ai](https://www.linkedin.com/in/dipak-chaudhari-ai/)

---

**Note:** This project focuses on classifying emotions expressed in text. Its predictions should not be treated as a definitive assessment of a person's actual emotional or mental state.