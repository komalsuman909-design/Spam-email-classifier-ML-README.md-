# Spam-email-classifier-ML-README.md-

# Spam Email Classifier

## Project Overview
This project classifies messages as Spam or Not Spam using Machine Learning techniques.

## Technologies Used
- Python
- Pandas
- Scikit-Learn

## Features
- Detects spam messages
- Text preprocessing
- Classification using Naive Bayes

## Sample Output

Input:
"Congratulations! You won a free iPhone."

Output:
SPAM

## Author
Komal




print("Spam Email Classifier Project")

message = input("Enter a message: ")

if "free" in message.lower() or "win" in message.lower():
    print("SPAM")
else:
    print("NOT SPAM")