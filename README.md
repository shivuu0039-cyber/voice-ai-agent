# 🎙 Voice-Controlled Local AI Agent

## 🚀 Overview

This project presents a **Voice-Controlled Local AI Agent** capable of understanding user voice commands and executing tasks locally. The system converts speech into text, analyzes user intent using a Large Language Model (LLM), triggers appropriate tools, and displays the complete execution pipeline through an interactive UI.

It demonstrates real-world AI system design combining **Speech Recognition, Natural Language Understanding, and Automation**.

---

## 🧠 Key Features

### 🎤 Audio Input

* Upload audio files (.wav / .mp3)
* Microphone-based real-time recording

### 🗣 Speech-to-Text (STT)

* Powered by Whisper (local model)
* Converts voice → text accurately

### 🧠 Intent Understanding

* Uses LLM (Llama3 via Ollama)
* Detects user intent:

  * Create File
  * Write Code
  * Summarize Text
  * General Chat

### ⚙️ Tool Execution

* 📁 File Creation (restricted to safe directory)
* 💻 AI Code Generation
* 📄 Text Summarization
* 🤖 Chat Response

### 🌐 User Interface

* Built with Streamlit
* Displays:

  * Transcribed Text
  * Detected Intent
  * Action Taken
  * Final Output

---

## 🏗 System Architecture

```
Audio Input
   ↓
Speech-to-Text (Whisper)
   ↓
Intent Detection (LLM - Llama3)
   ↓
Tool Execution Engine
   ↓
Streamlit UI (Display Results)
```

---

## 🛠 Tech Stack

| Component     | Technology      |
| ------------- | --------------- |
| Language      | Python          |
| UI            | Streamlit       |
| STT           | Whisper         |
| LLM           | Ollama (Llama3) |
| File Handling | OS Module       |

---

## ⚡ Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/voice-ai-agent.git
cd voice-ai-agent
```

---

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 3️⃣ Install Ollama (LLM)

Install Ollama from official website.

Then pull model:

```bash
ollama pull llama3
```

---

### 4️⃣ Run Application

```bash
streamlit run app.py
```

---

## 🎯 Example Workflows

### 🧾 Example 1: File Creation

**Input:**
"Create a file named test.txt"

**Output:**
File created inside `/output/test.txt`

---

### 💻 Example 2: Code Generation

**Input:**
"Write a Python retry function"

**Output:**
Python file generated with retry logic

---

### 📄 Example 3: Summarization

**Input:**
"Summarize this text..."

**Output:**
Short summarized text

---

## 🔐 Safety Considerations

* All file operations are restricted to the `/output` directory
* Prevents accidental overwriting of system files
* Ensures safe local execution

---

## ⚠️ Hardware Considerations

Running Whisper and LLM locally may require:

* Good CPU/GPU
* Minimum 8GB RAM recommended

### Alternative:

If hardware is limited:

* Use API-based STT (OpenAI/Groq)
* Use cloud LLM instead of local model

---

## 📊 Challenges Faced

* Handling audio processing reliably
* Running LLM locally with limited resources
* Designing accurate intent classification
* Managing safe file execution

---

## 🔮 Future Enhancements

* Multi-language voice support
* Memory-based conversations
* Advanced AI agents with tool chaining
* Improved UI/UX with animations

---

## 👨‍💻 About Me
**Shivansh Yadav**
I am a B.Tech CSE student passionate about AI, software development, and building real-world projects.

# voice-ai-agent
