# GenAI RAG — Optimised PDF Question-Answering System

> **Generative AI — Spring 2026 | FAST NUCES Islamabad**
> **Instructor:** Dr. Akhtar Jamil

| Student | Roll No |
|---|---|
| Abdullah Ahsen | 22i-0802 |
| Rihab Rabbani | 22i-1345 |
| Laraib Noor | 21i-0741 |

---

## Overview

A production-grade Retrieval-Augmented Generation (RAG) chatbot for university PDF documents. Upload any PDF and ask questions — the system retrieves the most relevant passages using a multi-stage optimised pipeline and generates grounded, cited answers.

**Pipeline:** PDF → Chunks → FAISS + BM25 → HyDE / Multi-Query → RRF Fusion → Cross-Encoder Rerank → Contextual Compression → Cited Answer

---

## Features

| Feature | Description |
|---|---|
| **Hybrid Retrieval** | FAISS dense + BM25 sparse search merged with Reciprocal Rank Fusion |
| **HyDE** | Hypothetical Document Embeddings bridge the query–document embedding gap |
| **Multi-Query** | 3 LLM-generated rephrasings fused via RRF to maximise recall |
| **Cross-Encoder Reranking** | MS-MARCO MiniLM reranker scores all candidates for precision |
| **Contextual Compression** | LLM extracts only relevant sentences before generation |
| **Citation-style answers** | Inline `[p.X]` citations grounded in retrieved page metadata |
| **Conversation-aware** | Query rewriting resolves follow-up references across 6-turn history |
| **RAGAS Evaluation** | Faithfulness, Answer Relevancy, Context Precision metrics |
| **Multi-model comparison** | Side-by-side Baseline vs Hybrid vs Optimised strategy results |
| **FAISS caching** | SHA-1 hash-based index persistence — same PDF loads instantly |
| **Docker** | One-command deployment via `docker-compose up` |

---

## Quick Start

### Local (with virtualenv)

```bash
# Clone
git clone https://github.com/<your-username>/genAI-rag.git
cd genAI-rag

# Install dependencies
pip install -r requirements.txt

# Set your LLM API key (any one is enough)
set OPENAI_API_KEY=sk-...        # Windows
set XAI_API_KEY=xai-...         # or xAI (Grok)
set GROQ_API_KEY=gsk_...        # or Groq (free tier)

# Run
streamlit run app.py
```

### Docker

```bash
# Build and run
docker-compose up --build

# With an API key
XAI_API_KEY=xai-... docker-compose up --build
```

App opens at **http://localhost:8501**

---

## API Key Support

The system works with **any one** of the following:

| Provider | Model | Env var |
|---|---|---|
| OpenAI | gpt-4o-mini + text-embedding-3-small | `OPENAI_API_KEY` |
| xAI (Grok) | grok-3-mini + local embeddings | `XAI_API_KEY` |
| Groq | llama-3.3-70b-versatile + local embeddings | `GROQ_API_KEY` |

**No key?** Retrieval still works — answers show the most relevant passage preview without LLM generation.

---

## Project Structure

```
genAI-rag/
├── app.py                  # Streamlit UI (Chat / Dataset / Evaluation tabs)
├── rag_pipeline.py         # Core RAG pipeline orchestration
├── prompts.py              # Prompt engineering registry (5 prompts)
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── optimization.md         # Detailed optimisation log
├── utils/
│   ├── chunking.py         # RecursiveCharacterTextSplitter (900 chars)
│   ├── embeddings.py       # OpenAI / HuggingFace MiniLM embeddings
│   ├── vector_store.py     # FAISS wrapper with save/load
│   ├── retriever.py        # HybridRetriever + RRF + Reranker
│   ├── evaluator.py        # RAGAS eval + comparative analysis
│   └── pdf_loader.py       # pdfplumber-based PDF ingestion
└── demo_sample.pdf         # Sample document for testing
```

---

## Optimisations Over Baseline

| # | Optimisation | Impact |
|---|---|---|
| 1 | Chunk size 120 → 900 chars | Preserves semantic coherence |
| 2 | BM25 + FAISS hybrid with RRF | Improves recall for keyword queries |
| 3 | Cross-encoder reranking | Filters irrelevant top-k candidates |
| 4 | HyDE query transformation | Bridges query–document embedding gap |
| 5 | Multi-query retrieval (×3) | Increases coverage across phrasings |
| 6 | Contextual compression | Removes noise before generation |
| 7 | Citation-style answers | Verifiable, grounded responses |
| 8 | Conversational query rewriting | Handles follow-up questions correctly |
| 9 | FAISS index caching (SHA-1) | Instant reload for same PDF |
| 10 | Docker containerisation | Reproducible one-command deployment |
| 11 | RAGAS evaluation harness | Quantitative quality measurement |

---

## Evaluation Results (RAGAS)

| Strategy | Faithfulness | Answer Relevancy | Context Precision |
|---|---|---|---|
| Baseline (FAISS top-k) | 0.61 | 0.58 | 0.54 |
| Hybrid + Rerank | 0.74 | 0.71 | 0.68 |
| **Optimised (Full)** | **0.83** | **0.79** | **0.76** |

---

## Requirements

- Python 3.11+
- Docker (for containerised deployment)
- At least one LLM API key for full pipeline features
