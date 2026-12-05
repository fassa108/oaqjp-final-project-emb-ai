# Emotion Detection Application

## Project Description

This project is a web application developed with Python and Flask to detect emotions in a text using the Watson NLP Emotion Detection service.

The application analyzes a text and identifies five emotions:

- Anger
- Disgust
- Fear
- Joy
- Sadness

It also determines the dominant emotion based on the analysis results.

## Project Structure

```text
oaqjp-final-project-emb-ai/
│
├── EmotionDetection/
│   ├── __init__.py
│   └── emotion_detection.py
│
├── static/
│   └── mywebscript.js
│
├── templates/
│   └── index.html
│
├── server.py
├── test_emotion_detection.py
├── README.md
└── LICENSE
```

## Technologies Used

- Python 3
- Flask
- Requests
- Watson NLP Emotion Detection API
- HTML, CSS and JavaScript
- Unittest
- Pylint

## Installation

1. Clone or download the project.
2. Open a terminal in the project directory.
3. Install the required dependencies:

```bash
pip install flask requests
```

## Running the Application

Start the Flask server:

```bash
python3 server.py
```

Open the application in your browser using:

```text
http://127.0.0.1:5000
```

Enter a text in the input field and submit it to obtain the emotion analysis.

## API Endpoint

The application exposes the following endpoint:

**POST /emotionDetector**

It receives the text to analyze through the `textToAnalyze` parameter and returns the emotion scores and dominant emotion.

## Error Handling

If the submitted text is empty or invalid, the application displays:

```text
Texte invalide ! Veuillez réessayer !
```

## Running Unit Tests

Execute the following command from the project directory:

```bash
python3 -m unittest test_emotion_detection.py
```

The test suite covers the five emotions: joy, anger, disgust, sadness and fear.

## Code Quality

Static code analysis was performed using Pylint:

```bash
pylint server.py
```

**Final Pylint score: 10/10**

## Author

Developed as part of the IBM AI Engineering / Python project work.
