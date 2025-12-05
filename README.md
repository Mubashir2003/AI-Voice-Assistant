🎙️ AI  Voice Assistant Using Llama 3 

A Python-based voice assistant that runs locally on your machine. This project integrates speech recognition, a local Large Language Model (LLM) via Ollama, and offline text-to-speech engine to create a conversational AI agent.

🏗️ Architecture

The assistant operates on a modular "loop" consisting of three distinct parts:

1. The Listener (The Ear) 🎤

Library: speech_recognition

Function: Captures audio from the user's microphone.

Mechanism: It filters out ambient noise and sends the audio data to Google's Speech Recognition API to convert spoken words into text.

Trigger: Automatically detects when you stop speaking to begin processing.

2. The Brain (The Intelligence) 🧠

Library: ollama (running Llama 3)

Function: Processes the transcribed text and generates an intelligent response.

Mechanism: The input text is sent to a locally running instance of the Llama 3 model. This ensures privacy and low latency since the "thinking" happens on your own hardware, not in the cloud.

3. The Mouth (The Voice) 🗣️

Library: pyttsx3

Function: Vocalizes the AI's response.

Mechanism: Uses the system's native text-to-speech engine (sapi5 on Windows, nsss on Mac, espeak on Linux) to read the response aloud. This works entirely offline.

🚀 Installation

Prerequisites

Python 3.8+ installed on your system.

Ollama installed and running. Download Ollama here.

Step 1: Clone the Repository

git clone [https://github.com/yourusername/voice-assistant.git](https://github.com/yourusername/voice-assistant.git)
cd voice-assistant


Step 2: Install Python Dependencies

Install the required libraries using pip:

pip install -r requirements.txt


If you encounter timeout errors, use: pip install --default-timeout=1000 -r requirements.txt

Step 3: Setup the AI Model

Pull the Llama 3 model to your local machine using Ollama:

ollama pull llama3


🎮 Usage

Make sure the Ollama app is running in the background.

Run the Python script:

python VA.py


Start Speaking: The console will say Listening.... Ask the AI any question!

To Exit: Say words like "Exit", "Stop", or "Quit" to terminate the program.

📂 File Structure

📦 Voice-Assistant
 ┣ 📜 VA.py               # Main application script
 ┣ 📜 requirements.txt    # List of dependencies
 ┗ 📜 README.md           # Documentation


🛠️ Troubleshooting

"PyAudio" error during installation:

If pip install PyAudio fails, you may need to download the .whl file for your specific Python version or install system headers (Linux).

Windows users: Ensure you have C++ Build Tools installed or try pip install pipwin then pipwin install pyaudio.

"Model not found":

Ensure you ran ollama pull llama3 in your terminal before starting the script.

Microphone not listening:

Check your system sound settings and ensure the default microphone is set correctly.
