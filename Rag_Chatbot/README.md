# 📄 Amazon Quarterly Report RAG Chatbot

A Retrieval-Augmented Generation (RAG) chatbot that answers questions about Amazon's quarterly financial report using semantic search and Google's Gemini Large Language Model.

Instead of relying solely on the LLM's internal knowledge, the chatbot first retrieves the most relevant sections from the report using FAISS vector search and Sentence Transformers, then generates grounded responses with source references.

---

# Student Details

**Name:** Vaibhav Kumar

**Registration Number:** 23BCE11814

**Application Number:** IN26010758

**Batch:** 2B

**Email:** [ursaring44@gmail.com](mailto:ursaring44@gmail.com)

---

# Project Overview

This project demonstrates the implementation of a Retrieval-Augmented Generation (RAG) pipeline capable of answering questions about Amazon's quarterly earnings report.

The application combines document retrieval with Large Language Models to minimize hallucinations and produce responses grounded in the original document.

Users can upload or index financial reports, ask questions in natural language, and receive accurate answers supported by the relevant excerpts retrieved from the report.

The chatbot is built using FastAPI for the backend, FAISS for vector similarity search, Sentence Transformers for local embeddings, and Google's Gemini API for response generation.

---

# System Architecture

```text
User Question
      │
      ▼
Generate Query Embedding
      │
      ▼
FAISS Vector Search
      │
      ▼
Retrieve Top-k Relevant Chunks
      │
      ▼
Gemini LLM
      │
      ▼
Grounded Response with Citations
```

---

# Features

* Retrieval-Augmented Generation (RAG)
* Semantic document search using FAISS
* Local embedding generation using Sentence Transformers
* Accurate responses grounded in document context
* Source citations for every generated answer
* FastAPI REST API
* Interactive web-based chat interface
* Configurable chunk size and retrieval depth
* Support for custom PDF reports
* Render deployment support

---

# Technologies Used

### Programming Language

* Python

### Backend

* FastAPI

### Machine Learning

* Sentence Transformers
* FAISS
* Google Gemini API

### Frontend

* HTML
* CSS
* JavaScript

### Deployment

* Render

---

# Project Structure

```text
amazon-rag-chatbot/
│
├── app/
│   ├── config.py
│   ├── ingest.py
│   ├── rag.py
│   └── main.py
│
├── static/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── data/
│   ├── source/
│   └── index/
│
├── requirements.txt
├── render.yaml
├── .env.example
├── README.md
└── .gitignore
```

---

# Working Principle

The chatbot follows a Retrieval-Augmented Generation workflow.

### Step 1 – Document Loading

The quarterly financial report is downloaded or loaded from a local PDF.

### Step 2 – Text Chunking

The report is divided into smaller overlapping text chunks to improve retrieval quality.

### Step 3 – Embedding Generation

Each chunk is converted into a numerical embedding using the Sentence Transformer model.

### Step 4 – Vector Database

The embeddings are stored inside a FAISS vector index for efficient similarity search.

### Step 5 – User Query

When the user asks a question, the query is converted into an embedding using the same embedding model.

### Step 6 – Semantic Retrieval

The FAISS index retrieves the most relevant document chunks based on vector similarity.

### Step 7 – Response Generation

The retrieved context is supplied to the Gemini model, which generates a response grounded in the source material.

### Step 8 – Display Results

The chatbot returns the answer along with references to the document sections used during generation.

---

# Local Installation

## Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/amazon-rag-chatbot.git
cd amazon-rag-chatbot
```

---

## Create a Virtual Environment

```bash
python -m venv .venv
```

### Windows

```bash
.venv\Scripts\activate
```

### Linux/macOS

```bash
source .venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Configure Environment Variables

Copy the example environment file.

```bash
cp .env.example .env
```

Then add your Gemini API key.

```text
GEMINI_API_KEY=YOUR_API_KEY
```

---

# Building the Knowledge Base

Generate the FAISS vector database.

```bash
python -m app.ingest
```

During this step the report is downloaded, chunked, embedded, and indexed.

---

# Running the Application

Start the FastAPI server.

```bash
uvicorn app.main:app --reload
```

Open your browser and navigate to:

```text
http://localhost:8000
```

---

# Using Your Own Documents

The application also supports indexing custom reports.

### Option 1 – Remote PDF

Specify a document URL.

```bash
export SOURCE_URL=https://example.com/report.pdf
python -m app.ingest --force
```

### Option 2 – Local PDF

Place your PDF inside the source directory and rebuild the index.

```bash
export LOCAL_SOURCE_PATH=data/source/report.pdf
python -m app.ingest --force
```

---

# API Endpoints

| Endpoint       | Method | Description                  |
| -------------- | ------ | ---------------------------- |
| `/`            | GET    | Chat interface               |
| `/api/health`  | GET    | Health check                 |
| `/api/chat`    | POST   | Ask questions to the chatbot |
| `/api/reindex` | POST   | Rebuild the vector database  |

---

# Deployment

The project can be deployed easily on Render.

### Build Command

```text
pip install -r requirements.txt && python -m app.ingest
```

### Start Command

```text
uvicorn app.main:app --host 0.0.0.0 --port $PORT
```

Environment Variables

* GEMINI_API_KEY
* SOURCE_URL
* SOURCE_LABEL
* CHUNK_SIZE
* CHUNK_OVERLAP
* TOP_K

---

# Configuration

The chatbot behavior can be customized by modifying the configuration values.

* Chunk Size
* Chunk Overlap
* Retrieval Depth
* Gemini Model
* Embedding Model
* System Prompt

---

# Future Improvements

* Multiple document support
* Conversation memory
* Streaming responses
* User authentication
* Chat history
* PDF upload from the browser
* Citation highlighting
* Docker deployment
* Database integration
* Dark mode interface

---

# License

This project is developed for educational and learning purposes.

---

# Author

**Vaibhav Kumar**

B.Tech Computer Science and Engineering

VIT Bhopal University

Registration No.: 23BCE11814

Batch: 2B

---

⭐ This project was developed as part of my AI and Machine Learning learning journey using Python, FastAPI, FAISS, Sentence Transformers, and Google's Gemini API.
