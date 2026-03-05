# Assignment 29 — Q&A Chatbot Application (OpenAI & Ollama)

##  Overview
This project implements a **Conversational Q&A Chatbot** using both:

- OpenAI (cloud-based LLM)
- Ollama (open-source local LLM)

The chatbot can switch between online and offline models and answer user questions conversationally.

No RAG is used in this assignment — focus is on conversational interaction and model comparison.

---

##  Models Used

| Type | Model |
|------|------|
| OpenAI | gpt-4o-mini |
| Ollama (Local) | llama3.2:1b |

---

##  Technologies
- Python 3.11
- LangChain
- OpenAI API
- Ollama
- Jupyter Notebook

---

##  Project Structure
Assignment29-QA-Chatbot/
│
├── qa_chatbot.ipynb # Main submission notebook
├── requirements.txt
├── README.md


---

## Setup Instructions

### 1️⃣ Create Virtual Environment
py -3.11 -m venv venv
venv\Scripts\activate


### 2️⃣ Install Dependencies
pip install -r requirements.txt


### 3️⃣ Add OpenAI Key
Create `.env` file:

OPENAI_API_KEY=your_api_key_here


---

### 4️⃣ Setup Ollama
Download from:
https://ollama.com

Pull model:
ollama pull llama3.2:1b

Open `qa_chatbot.ipynb` and select Python 3.11 kernel.

---

##  Features
- Conversational Q&A chatbot
- Model switching (OpenAI / Ollama)
- Online and offline execution
- Simple CLI chat interface
- Output comparison between models

---

##  OpenAI vs Ollama (Summary)

- OpenAI provides higher response quality and reasoning.
- Ollama runs locally with zero API cost and better privacy.
- OpenAI is scalable; Ollama depends on local hardware.

---

##  Outcome
The application demonstrates how to build a unified chatbot capable of working with both cloud and open-source LLMs.

