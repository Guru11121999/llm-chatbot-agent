# 🤖 LLM-Powered Chatbot Agent

An end-to-end conversational AI agent built using Claude API, OpenAI GPT, 
Google Gemini, FastAPI, and Streamlit.

## 🚩 Problem Statement
Teams waste 5–10 minutes answering the same repeated questions manually.
This agent resolves them in under 10 seconds — with zero human involvement.

## ✅ What It Does
- Accepts user queries via a chat interface
- Routes them to Claude API / OpenAI GPT / Google Gemini
- Returns accurate, context-aware responses in real time
- Handles repetitive queries fully automatically

## 🛠️ Tech Stack
| Layer | Technology |
|-------|-----------|
| Frontend | Streamlit |
| Backend | FastAPI (Python) |
| AI Models | Claude API, OpenAI GPT, Google Gemini |
| Language | Python |
| Technique | Prompt Engineering |

## 🏗️ Architecture
Frontend (Streamlit) → Backend (FastAPI) → AI Layer (Claude / OpenAI / Gemini)

## 📊 Results
- Query resolution time: 5–10 min → under 10 seconds
- Zero human dependency for repetitive queries
- Modular design — reusable across different use cases
- Fully documented for team handover

## 🚀 How to Run
1. Clone the repo
2. Install dependencies: pip install -r requirements.txt
3. Add API keys in .env file
4. Run backend: uvicorn main:app --reload
5. Run frontend: streamlit run app.py
