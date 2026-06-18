# RAG Changemaker

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?logo=fastapi&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-local%20LLM-black?logo=ollama&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Course](https://img.shields.io/badge/Course-CAI%203303C%20NLP-blue)

A RAG (*Retrieval-Augmented Generation*) chatbot integrated into a web page for Miami Dade College's Changemaker program. The user asks a question; the system retrieves the most relevant passages from local documents, then generates an answer using a local LLM via **Ollama**.

> Final project for **CAI 3303C – Natural Language Processing** at Miami Dade College.

---

## Architecture

```
Project_RAG_Changemaker/
├── backend/
│   ├── api/
│   │   ├── main.py        # FastAPI entrypoint
│   │   ├── routes.py      # /health and /chat endpoints
│   │   └── schemas.py     # Pydantic request / response models
│   ├── rag/
│   │   ├── ingestion.py   # Chunking, embedding, vector index
│   │   ├── retrieval.py   # Cosine top-k search
│   │   └── generation.py  # LLM call with retrieved context
│   ├── config.py          # Centralized settings (models, paths, CORS…)
│   ├── ingest.py          # CLI script to (re)build the index
│   └── requirements.txt
├── documents/             # .txt / .md files to index
├── web/
│   ├── index.html         # MDC Changemaker page with chatbot widget
│   └── assets/            # Chatbot CSS and JS
└── index/                 # Serialized vector index (auto-generated)
```

### RAG Pipeline

1. **Ingestion** – `.txt`/`.md` files in `documents/` are split into 800-character chunks, embedded with `nomic-embed-text`, and saved to `index/store.pkl`.
2. **Retrieval** – the query is embedded and the 3 closest chunks (cosine similarity) are retrieved.
3. **Generation** – the chunks are injected into the system prompt and sent to `llama3.2` via Ollama to produce the final answer.

---

## Prerequisites

- Python 3.11+
- [Ollama](https://ollama.com/) installed and running
- Required Ollama models pulled locally:

```bash
ollama pull nomic-embed-text
ollama pull llama3.2
```

---

## Installation

```bash
# Open the project folder
cd Project_RAG_Changemaker

# Create and activate the virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux

# Install dependencies
pip install -r backend/requirements.txt
```

---

## Usage

### 1. Build the vector index

Run once (or after adding/modifying documents):

```bash
cd backend
python ingest.py
```

The index is saved to `index/store.pkl`. If it is missing when the server starts, it is rebuilt automatically.

### 2. Start the API server

```bash
cd backend
uvicorn api.main:app --reload
```

The server listens on `http://localhost:8000`.

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Server status + number of loaded chunks |
| `/chat` | POST | Send a message, receive a RAG-generated reply |

Example `/chat` request:

```json
POST /chat
{ "message": "How do I become a Changemaker?" }
```

### 3. Open the web interface

Open `web/index.html` in a browser. The chat button in the bottom-right corner of the page lets you query the backend.

---

## Configuration

All settings live in `backend/config.py` and can be overridden via environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `RAG_EMBED_MODEL` | `nomic-embed-text` | Ollama embedding model |
| `RAG_CHAT_MODEL` | `llama3.2` | Ollama generation model |
| `RAG_TOP_K` | `3` | Number of chunks retrieved |
| `RAG_CHUNK_MAX_CHARS` | `800` | Maximum chunk size in characters |
| `RAG_API_HOST` | `0.0.0.0` | Server host |
| `RAG_API_PORT` | `8000` | Server port |
| `RAG_CORS_ORIGINS` | `*` | Allowed CORS origins |

---

## Adding Documents

Drop `.txt` or `.md` files into the `documents/` folder, then rebuild the index:

```bash
python backend/ingest.py
```

---

## Main Dependencies

| Package | Role |
|---------|------|
| `fastapi` | REST API framework |
| `uvicorn` | ASGI server |
| `ollama` | Python client for local LLMs |
| `numpy` | Vector math (cosine similarity) |
| `pydantic` | Data schema validation |

---

## Academic Context

- **Course**: CAI 3303C – Natural Language Processing
- **Institution**: Miami Dade College
- **Topic**: MDC Changemaker Program — Ashoka Changemaker Campus
