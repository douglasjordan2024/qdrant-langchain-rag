# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Python study project for learning vector databases using Qdrant. The project demonstrates two patterns via Jupyter notebooks: basic Qdrant operations and a RAG (Retrieval-Augmented Generation) pipeline with LangChain + OpenAI.

## Environment Setup

```bash
# Install dependencies
poetry install

# Start Qdrant (required before running notebooks)
docker-compose up -d

# For exemplo2.ipynb, create .env with OpenAI key
cp .env.exemplo .env
# Then set OPENAI_API_KEY in .env

# Launch Jupyter
poetry run jupyter notebook
```

Qdrant runs on:
- REST API: `http://localhost:6333`
- gRPC: `localhost:6334`
- Persistent storage: `./qdrant_storage/`

## Architecture

The project uses two notebooks as standalone demos — they are not importable modules.

**exemplo1.ipynb** — Basic Qdrant: connects directly via `QdrantClient`, creates a collection with `VectorParams(size=4, distance=Distance.DOT)`, upserts `PointStruct` records with payloads, then demonstrates similarity search and payload filtering.

**exemplo2.ipynb** — RAG pipeline: uses `OpenAIEmbeddings` (`text-embedding-ada-002`, 1536-dim vectors with `Distance.COSINE`), `CharacterTextSplitter` to chunk `base_de_dados.txt`, stores chunks in Qdrant via `QdrantVectorStore` (LangChain integration), and queries via `RetrievalQA`. Requires `OPENAI_API_KEY` in `.env`.

## Dependency Management

Uses Poetry. Python constraint: `>=3.10,<3.13`. Key packages: `qdrant-client`, `langchain`, `langchain-qdrant`, `langchain-openai`, `sentence-transformers`, `fastembed`.
