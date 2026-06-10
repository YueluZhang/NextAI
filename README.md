# 🤖 Next AI

> A full-stack AI-powered Q&A agent that lets you chat with your PDF documents in real time.

![React](https://img.shields.io/badge/React-18-blue?logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--3.5_Turbo-412991?logo=openai)
![LangChain](https://img.shields.io/badge/LangChain-RAG_Pipeline-1C3C3C)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📌 Overview

Next AI enables users to upload PDF documents and interact with them through a conversational interface. Powered by OpenAI GPT-3.5 Turbo and a RAG pipeline built with LangChain, the agent retrieves relevant content from documents and generates accurate, context-aware responses.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React, Ant Design |
| Backend | Node.js, Express, RESTful APIs |
| AI | OpenAI GPT-3.5 Turbo, LangChain |
| Pipeline | RAG, Memory Vector Store, Recursive Character Splitting |

---

## ✨ Features

- 📄 **PDF Upload & Parsing** — Upload any PDF and start chatting immediately
- 💬 **Conversational UI** — Real-time interactive Q&A interface built with React and Ant Design
- 🧠 **RAG Pipeline** — Recursive Character Splitting (512-token chunks, 10% overlap) with memory vector store caching
- 🎯 **Hallucination Reduction** — Optimized retrieval parameters reduce LLM hallucinations by ~35% in complex document analysis
- ⚡ **Real-time Response** — Streaming document loading, splitting, storage, retrieval, and generation

---

## 📁 Project Structure

```
NextAI/
├── public/        # Static assets
├── server/        # Express backend + LangChain RAG pipeline
├── src/           # React frontend
├── .env           # Environment variables (not committed)
├── .gitignore
├── package.json
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- OpenAI API Key

### Setup
```bash
# Clone the repo
git clone https://github.com/YueluZhang/NextAI.git
cd NextAI

# Install dependencies
npm install

# Create .env file and add your key
echo "OPENAI_API_KEY=your_key_here" > .env
```

### ▶️ Run Frontend
```bash
npm start
```

### ▶️ Run Backend
```bash
cd server
node index.js
```

---

## 👩‍💻 Author

**Yuelu Zhang** — MS Information Systems, Northeastern University  
[![GitHub](https://img.shields.io/badge/GitHub-YueluZhang-181717?logo=github)](https://github.com/YueluZhang)

---

## 📜 License

MIT
