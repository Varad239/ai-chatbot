# ai-chatbot
* Overview

This project is a simple AI-powered chatbot built using the Hugging Face Transformers library and the pretrained model BlenderBot (facebook/blenderbot-400M-distill).

The chatbot generates human-like conversational responses based on user input, making it a great beginner-friendly project for learning Natural Language Processing (NLP) and conversational AI.

* Features
Interactive command-line chatbot
Uses pretrained BlenderBot model
Continuous conversation loop
Exit using quit, exit, or bye
Lightweight and easy to run

* Stack
Python
Hugging Face Transformers
PyTorch

* How It Works
The chatbot uses the BlenderBot pretrained conversational model.
User input is tokenized using AutoTokenizer.
The model generates responses using AutoModelForSeq2SeqLM.
The output is decoded into readable text.
