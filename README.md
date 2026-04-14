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

## ✍️ Technical Article

# 🚀 Building a Voice-Controlled Local AI Agent using Whisper & LLMs

## 🎯 Introduction

Voice assistants like Alexa and Google Assistant are powerful—but what if you could build your own **local AI agent** that understands voice commands and performs tasks on your system?

In this project, I built a **Voice-Controlled Local AI Agent** that can:

* Understand voice input
* Detect user intent
* Execute real actions like file creation and code generation

---

## 🧠 Problem Statement

Traditional applications rely on manual input. The goal was to create an AI system that:

✔ Accepts voice input
✔ Converts speech to text
✔ Understands intent
✔ Executes tasks automatically

---

## 🏗 System Architecture

The system follows a simple but powerful pipeline:

Audio Input
→ Speech-to-Text (Whisper)
→ Intent Detection (LLM)
→ Tool Execution
→ UI Display

---

## 🛠 Technologies Used

* **Python** – Core programming
* **Whisper** – Speech-to-text conversion
* **Ollama (Llama3)** – Intent understanding & code generation
* **Streamlit** – UI development

---

## 🎤 Step 1: Speech-to-Text

I used Whisper to convert audio input into text:

* Works locally
* High accuracy
* Supports multiple audio formats

---

## 🧠 Step 2: Intent Detection

Instead of rule-based logic, I used a **Large Language Model (Llama3)** via Ollama.

The model classifies user input into:

* Create File
* Write Code
* Summarize
* Chat

---

## ⚙️ Step 3: Tool Execution

Based on intent, the system performs real actions:

* 📁 Creates files locally
* 💻 Generates Python code
* 📄 Summarizes text
* 🤖 Responds to general queries

---

## 🌐 Step 4: User Interface

The UI is built using Streamlit and displays:

* Transcribed text
* Detected intent
* Action performed
* Final output

---

## 🎯 Example Workflow

User says:
"Create a Python file with retry function"

System:

1. Converts audio → text
2. Detects intent → write_code
3. Generates code
4. Saves file locally
5. Displays result

---

## ⚠️ Challenges Faced

* Running AI models locally on limited hardware
* Ensuring accurate intent classification
* Handling audio input reliably
* Maintaining safe file operations

---

## 🔮 Future Improvements

* Add conversation memory
* Support multiple languages
* Integrate more tools (browser automation, APIs)
* Improve UI design

---

## 🎉 Conclusion

This project demonstrates how modern AI tools can be combined to create **intelligent automation systems**.

It is a step toward building **personal AI assistants that run locally and securely**.


---

## 👨‍💻 About Me
**Shivansh Yadav**
I am a B.Tech CSE student passionate about AI, software development, and building real-world projects.

# voice-ai-agent
