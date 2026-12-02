# Architecture Guide

This document describes how the application is assembled and how chat and document-ingestion requests move through it. For installation and general project information, see [README.md](README.md).

## System overview

```mermaid
flowchart LR
    U[Employee] --> UI[HTML, CSS, JavaScript]
    UI -->|POST /api/chat| API[FastAPI]
    API --> G[LangGraph workflow]
    G --> R[Groq router]
    R -->|Casual message| D[Direct response]
    R -->|IT/support question| K[Pinecone retrieval]
    K --- E[Hugging Face embeddings]
    K --> GK[Groq evidence grader]
    GK -->|Sufficient| AK[Groq answer from private KB]
    GK -->|Weak| T[Tavily web search]
    T --> GW[Groq web evidence grader]
    GW -->|Sufficient| AW[Groq answer from web]
    GW -->|Weak, retry available| Q[Groq query rewrite]
    Q --> K
    GW -->|Weak, no retries left| I[Insufficient-evidence response]
    D --> API
    AK --> API
    AW --> API
    I --> API
    API --> AUD[(SQLite audit log)]
    API --> UI
```

The application has four main parts:

1. **Web interface** — `templates/index.html` and the files under `static/`.
2. **HTTP application** — FastAPI serves the interface and exposes chat, health, and ingestion endpoints.
3. **Agent workflow** — LangGraph routes questions, retrieves and grades evidence, and produces an answer.
4. **External and persistent services** — Pinecone stores searchable document vectors; Groq provides language-model calls; Tavily provides web search; SQLite stores audit records.

## Chat request lifecycle

1. The browser sends a question to `POST /api/chat`. The request model requires between 2 and 3,000 characters.
2. The workflow asks Groq to classify the message:
   - Casual conversation goes directly to a short model-generated response.
   - IT and support questions continue to private knowledge retrieval.
3. The retriever embeds the current query with the configured Hugging Face sentence-transformer model and requests up to `TOP_K` matches from the configured Pinecone namespace.
4. Groq grades whether the private results are sufficiently relevant and specific:
   - If they are sufficient, Groq generates an answer using only the private results.
   - If they are weak, the workflow searches the web with Tavily and grades those results.
5. Sufficient web results are used to generate an answer that identifies the information as external and advises validation before changing company-managed systems.
6. If web evidence is weak and retries remain, the workflow rewrites the query and returns to private retrieval. If no retries remain, it returns an insufficient-evidence response.
7. The API records the question, selected source, and workflow trace in SQLite, then returns the answer, source, trace, citations, and rewritten query to the browser.

The workflow state, including the original and current query, retrieved documents, evidence grades, retry count, citations, and trace, is defined in `app/rag/state.py`. The graph and its conditional routing are implemented in `app/rag/workflow.py`.

## Document-ingestion lifecycle

`POST /api/ingest` accepts PDF, TXT, Markdown, and DOCX files. The caller must provide the configured administrator key in the `X-Admin-Key` header.

```text
Upload -> validate key and extension -> save under upload directory
       -> extract text -> split into chunks -> embed and add to Pinecone
```

Text is split into chunks of 900 characters with 120 characters of overlap. The loader, supported file types, and chunking behavior are in `app/services/ingestion.py`; vector insertion is in `app/rag/vectorstore.py`.

## Components and configuration

| Component | Responsibility | Main configuration |
|---|---|---|
| FastAPI routes | Validate requests, run chat, authorize ingestion | `ADMIN_API_KEY` |
| LangGraph | Route, retrieve, grade, retry, and answer | `GROQ_API_KEY`, `GROQ_MODEL`, `MAX_RETRIES` |
| Hugging Face embeddings | Convert queries and chunks to vectors | `EMBEDDING_MODEL` |
| Pinecone | Store and retrieve document vectors | `PINECONE_API_KEY`, `PINECONE_INDEX_NAME`, `PINECONE_NAMESPACE`, `TOP_K` |
| Tavily | Search public web when private evidence is weak | `TAVILY_API_KEY` |
| SQLite | Persist question, source, and trace audit records | `AUDIT_DB_PATH` |

Settings are loaded from the project-root `.env` file and environment variables by `app/core/config.py`. The service entry point is `app/main.py`; `run.py` starts the local development server at `http://127.0.0.1:8080`.

## Data and operational notes

- Audit records include the original question and are stored locally in SQLite. Treat the database as potentially sensitive operational data.
- Uploaded files are saved in the configured upload directory before being indexed. Apply appropriate access controls and retention policies to that directory.
- Pinecone index creation uses the embedding dimension associated with the configured model. **If an existing index has a different dimension, the current startup logic deletes and recreates it.** Verify the index and back up any data before changing embedding models or starting against an existing index.
- The audit database and uploaded files are local application data; they are not required to understand the source architecture.
