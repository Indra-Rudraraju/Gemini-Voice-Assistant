# 🎙️ Gemini Voice Assistant

A Jarvis-style voice assistant built in Python. Ask a question out loud, and it gets an answer from Google Gemini and speaks it back to you.

## How it works

```
Microphone → SpeechRecognition → Gemini → pyttsx3 → Speaker
```

1. Records your question from the microphone
2. Converts the speech to text with Google's Speech API
3. Sends the text to Gemini and streams the reply on screen
4. Reads the reply aloud with your computer's built-in voices

## Features

- Remembers the conversation, so you can ask follow-up questions
- Gives short answers that suit being read aloud
- Lets you type your questions instead of speaking
- Handles silence, unclear speech and connection errors
- Hides your API key as you enter it and never saves it in the notebook

## Technologies

Python • Google Gemini API (`google-genai`) • SpeechRecognition • PyAudio • pyttsx3 • Jupyter Notebook

## Getting started

You need Python 3.10 or later, a microphone, speakers, an internet connection and a [Gemini API key](https://aistudio.google.com/apikey).

1. Download `Gemini_Voice_Assistant.ipynb` and open it in VS Code or Jupyter.
2. Run the cells in order. The first code cell installs the packages.
3. Enter your Gemini API key when asked.
4. Speak when you see "Listening...", and say "goodbye" to stop.

To type instead of speaking, set `use_mic=False` in the last cell.

> Run this on your own computer. Google Colab can't access your microphone or speakers through these libraries.

## Privacy

Your recorded speech is sent to Google's Speech API, and the resulting text is sent to Gemini.

## Next step

Add a wake word such as "Hey Jarvis".

## Author

Indrasri Gopal Varma Rudraraju
