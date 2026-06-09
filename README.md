# Enterprise RAG Assistant

Production-style Retrieval-Augmented Generation (RAG) system built using FastAPI, LangGraph, Gemini, ChromaDB, BM25, Reciprocal Rank Fusion (RRF), and Cross-Encoder Re-ranking. The project demonstrates modern enterprise search architecture with hybrid retrieval, query rewriting, conversational memory, observability, and grounded response generation.

---

## Tech Stack

| Layer | Technology |
|---------|------------|
| Backend API | FastAPI |
| Workflow Orchestration | LangGraph |
| LLM | Gemini 2.x |
| Embeddings | BAAI/bge-small-en-v1.5 (Local) |
| Re-Ranker | BAAI/bge-reranker-base |
| Vector Database | ChromaDB |
| Keyword Search | BM25 |
| Retrieval Fusion | Reciprocal Rank Fusion (RRF) |
| Monitoring & Tracing | LangSmith |
| Memory | JSON / SQLite |
| Frontend | React + TypeScript |

---

## Features

### Retrieval
- Semantic Search (ChromaDB)
- Keyword Search (BM25)
- Hybrid Retrieval
- Reciprocal Rank Fusion (RRF)
- Query Rewriting
- Multi-Stage Retrieval Pipeline
- Cross-Encoder Re-ranking

### Generation
- Gemini-powered Answer Generation
- Grounded Responses
- Source Attribution
- Hallucination Reduction

### Memory
- Session Memory
- Persistent Memory

### Observability
- LangSmith Tracing
- Retrieval Debug Information
- Query Analysis
- Retrieval Score Inspection

### Frontend
- Streaming Chat Interface
- Expandable Retrieval Debug Panel
- Source Display
- Real-Time Response Streaming

---

## System Architecture

```text
                         User Query
                              │
                              ▼
                      Query Rewriter
                              │
                              ▼
                     Hybrid Retrieval
                              │
             ┌────────────────┴────────────────┐
             ▼                                 ▼
       BM25 Retriever                 Chroma Retriever
             │                                 │
             └──────────────┬──────────────────┘
                            ▼
                 Reciprocal Rank Fusion
                            │
                            ▼
                      Cross Encoder
                         Re-Ranker
                            │
                            ▼
                     Context Builder
                            │
                            ▼
                        Memory Layer
                            │
                            ▼
                        Gemini LLM
                            │
                            ▼
                    Grounded Response
                            │
                            ▼
                        LangSmith
```

---

## Retrieval Pipeline

```text
Vector Store
     │
     ▼
Retrieval Documents
     │
     ▼
BM25 Retriever
     │
     ▼
Chroma Retriever
     │
     ▼
Hybrid Retriever
     │
     ▼
RRF Fusion
     │
     ▼
Cross Encoder Re-Ranker
     │
     ▼
Retrieval Pipeline
     │
     ▼
RAG Service
     │
     ▼
FastAPI API
     │
     ▼
React UI
```

---

## Project Structure

```text
enterprise-rag/
│
├── data/
├── chroma_db/
├── tests/
│
├── src/
│   ├── api/
│   ├── cache/
│   ├── configg/
│   ├── embeddings/
│   ├── graph/
│   ├── ingestion/
│   ├── memory/
│   ├── observability/
│   ├── retrieval/
│   ├── config.py
│   └── __init__.py
│
├── requirements.txt
├── .env
└── README.md
```

---

## Current Capabilities

- Document Ingestion
- Intelligent Chunking
- Local Embedding Generation
- Chroma Vector Search
- BM25 Keyword Search
- Hybrid Retrieval
- Reciprocal Rank Fusion (RRF)
- Query Rewriting
- Cross-Encoder Re-ranking
- Conversational Memory
- LangSmith Observability
- Streaming Chat Responses
- Retrieval Debugging
- Grounded Answer Generation

---

## API Endpoints

### Health Check

```http
GET /health
```

### Chat

```http
POST /chat
```

Request:

```json
{
  "message": "What is LangGraph?"
}
```

Response:

```json
{
  "answer": "...",
  "sources": [...],
  "debug": {...}
}
```

---

## Local Setup

### Clone Repository

```bash
git clone <repository-url>
cd enterprise-rag
```

### Create Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment Variables

```env
GEMINI_API_KEY=
LANGSMITH_API_KEY=
```

### Run Backend

```bash
uvicorn src.api.main:app --reload
```

### Run Frontend

```bash
cd enterprise-rag-ui
npm install
npm run dev
```

---

## Future Enhancements

- Multi-Query Retrieval
- Context Compression
- Citation Verification
- Query Planning
- Multi-Hop Reasoning
- Retrieval Evaluation Framework
- Redis Cache Layer
- PostgreSQL Memory Store
- Docker Deployment
- Kubernetes Deployment

---

## Learning Objectives

This project demonstrates how enterprise AI systems are built using:

- Retrieval-Augmented Generation (RAG)
- Hybrid Search Architectures
- Re-ranking Pipelines
- LangGraph Workflows
- Production Observability
- Memory Systems
- Scalable AI Backend Design
- Modern Full-Stack AI Application Development