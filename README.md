# Prenora AI Helpdesk

## Project Overview

Prenora AI Helpdesk is a Retrieval-Augmented Generation (RAG) chatbot for answering questions about Prenora Dynamics.  
It ingests markdown knowledge documents, indexes them in a local Chroma vector database, and serves answers through a Gradio web interface powered by a chat LLM.

At runtime, the app retrieves relevant document chunks from the vector store and injects them into the system prompt so responses are grounded in the internal knowledge base.

## Features

- RAG-based Q&A over internal markdown documents in `knowledge-base/`.
- Category-aware ingestion pipeline (`Company`, `Employees`, `Projects`) with metadata tagging.
- Automatic text chunking for retrieval using recursive character splitting.
- Persistent local vector storage with Chroma in `vector_db/`.
- Embeddings powered by `all-MiniLM-L6-v2` via `langchain-huggingface`.
- Chat response generation via OpenAI chat model (`gpt-4.1-nano`) using `langchain-openai`.
- Gradio UI with:
  - conversational chat panel
  - side-by-side retrieved context viewer
  - source path visibility for transparency/debugging

## Tech Stack

### Core Runtime

- Python `>=3.13`
- Gradio (`gradio`) for the web UI
- LangChain ecosystem:
  - `langchain`
  - `langchain-core`
  - `langchain-community`
  - `langchain-chroma`
  - `langchain-openai`
  - `langchain-huggingface`
  - `langchain-text-splitters`
- Chroma vector database (`chromadb`)
- OpenAI SDK (`openai`) via LangChain `ChatOpenAI`
- Environment management with `python-dotenv`

### Notable Additional Libraries (from `pyproject.toml`)

- `torch`, `transformers`, `sentence-transformers`
- `pandas`, `numpy`, `scikit-learn`, `xgboost`
- `plotly`, `matplotlib`
- `anthropic`, `ollama`, `groq`, `google-genai`, `litellm` (available in dependencies for experimentation/extension)

### Package/Environment Tooling

- `uv` lockfile present (`uv.lock`), so `uv` is the recommended workflow.

## Getting Started

### 1) Prerequisites

- Python `3.13+`
- [uv](https://docs.astral.sh/uv/) installed (recommended)
- OpenAI API key

### 2) Install dependencies

```bash
uv sync
```

### 3) Configure environment variables

Create your local env file:

```bash
cp .env.example .env
```

Set at least:

- `OPENAI_API_KEY=...`
- `KNOWLEDGE_BASE=/absolute/path/to/your/knowledge-base` (optional; if unset, code defaults to the repo `knowledge-base/` path)

### 4) Build / refresh vector index

Run ingestion after changing docs in `knowledge-base/`:

```bash
uv run python rag/ingest.py
```

This will:

- load markdown files
- split into chunks
- recreate/update the Chroma index in `vector_db/`

### 5) Start the app locally

```bash
uv run python app.py
```

The Gradio app launches in your browser and shows:

- chat interface
- retrieved context panel with source references

## Local Development Commands

- Install/update dependencies: `uv sync`
- Re-ingest documents: `uv run python rag/ingest.py`
- Run the app: `uv run python app.py`

If you are not using `uv`, equivalent commands are:

- `python rag/ingest.py`
- `python app.py`

## Project Structure

```text
PrenoraAIHelpdesk/
├── app.py                     # Gradio entrypoint and chat UI
├── rag/
│   ├── ingest.py              # Knowledge loading, chunking, embedding, persistence
│   └── answer.py              # Retrieval + prompt assembly + LLM answer generation
├── knowledge-base/
│   ├── Company/               # Company overview, mission, values, vision
│   ├── Employees/             # Employee profile documents
│   └── Projects/              # Project-specific documents
├── vector_db/                 # Persisted Chroma index used by runtime retrieval
├── preprocessed_db/           # Additional local vector DB artifacts
├── .env.example               # Environment variable template
├── pyproject.toml             # Project metadata + dependencies
├── uv.lock                    # Locked dependency graph for uv
└── README.md
```

## How It Works (Architecture)

1. `rag/ingest.py` reads markdown files under the knowledge base.
2. Documents are split into overlapping chunks (`chunk_size=500`, `chunk_overlap=200`).
3. Chunks are embedded using `all-MiniLM-L6-v2` and persisted into Chroma (`vector_db/`).
4. `app.py` receives user questions in Gradio.
5. `rag/answer.py` retrieves top relevant chunks from Chroma, injects them into a system prompt, and queries the chat model.
6. The app returns both the final answer and the retrieved context sources.

## Notes

- If answers are stale or missing recent document changes, rerun ingestion.
- The repository currently includes generated vector DB artifacts; these are runtime data, not source code.
