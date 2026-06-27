## AI Sentiment Analyzer

## Project Description:
The AI Sentiment Analyzer is a web-based application that uses Natural Language Processing to determine the sentiment of a given piece of text. The application analyzes user input and classifies it as Positive, Negative, or Neutral (depending on the model used), while also displaying a confidence score that indicates how certain the AI model is about its prediction.
The project provides a simple and user-friendly interface built with Flask, allowing users to enter any sentence, review, comment, or paragraph and instantly receive sentiment analysis results. This project demonstrates the practical implementation of modern AI models in real-world text analysis applications.

## Features
Analyze the sentiment of any text entered by the user.
Detect Positive, Negative, and model-supported Neutral sentiments.
Display prediction confidence score.
Simple and responsive Flask web interface.

## Technologies Used
Python 3
Flask
Hugging Face Transformers
PyTorch
HTML
CSS
JavaScript (Optional)
Jinja2 Templates

## Project Workflow
User enters a sentence or paragraph.
Flask receives the input.
The text is passed to the Hugging Face Transformer model.
The AI model analyzes the sentiment.
The predicted sentiment and confidence score are generated.
Results are displayed on the webpage.

## Applications
Product review analysis
Customer feedback evaluation
Social media sentiment monitoring
Opinion mining
Survey response analysis
Educational NLP demonstrations

## Installation

Install the required libraries:

pip install flask transformers torch
Run the Project

Start the Flask application:

python app.py

Open your browser and visit:

http://127.0.0.1:5000

## Expected Output
Sentiment Prediction (Positive/Negative/Neutral)
Confidence Percentage
Clean and interactive web interface
Instant AI-powered text analysis

Made by Pradeepta Santra
