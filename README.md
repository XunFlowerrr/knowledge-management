# Knowledge Management POC

Minimal end-to-end demo matching the provided architecture diagram.

## Components

- Frontend: Next.js (App Router) + Tailwind (basic UI) - pages: home, upload, chat
- Backend: Node.js Express
- Vector DB: Chroma (local in-process)
- LLM: Ollama (default generation model `gpt-oss:20b`, embedding model `nomic-embed-text`)

## Features

1. Ingest & Preprocess: upload plain text file -> chunk + embed -> store in Chroma
2. Query Pipeline: semantic similarity search -> compose prompt -> LLM answer

## Prereqs

- Node.js 18+
- Install Ollama locally: <https://ollama.com> (pull required models)
  - `ollama pull gpt-oss:20b`
  - `ollama pull nomic-embed-text`

## Run Backend

```bash
cd backend
npm install
npm run dev
```

Runs on <http://localhost:4000>

## Run Frontend

```bash
cd frontend
npm install
npm run dev
```

Accessible at <http://localhost:3000> (configured to call backend at port 4000)

## Ingest Flow

1. Open /upload, select a .txt file
2. Wait for success message (number of chunks)

## Ask Questions

1. Go to /chat
2. Enter question; answer uses retrieved chunks as context

## Environment

Adjust `NEXT_PUBLIC_BACKEND_URL` in `frontend/package.json` dev script or create an `.env.local` with the variable.

Backend env vars (optional):

```bash
LLM_MODEL=gpt-oss:20b        # change to llama3, gpt-oss:120b, etc.
EMBED_MODEL=nomic-embed-text # change if you use another embedding model
PORT=4000
```

You can set them when starting the server (PowerShell example):

```powershell
$env:LLM_MODEL="gpt-oss:20b"; npm run dev
```

### Use a real Chroma Server

Run Chroma via Docker (recommended):

```bash
docker run -d --name chroma -p 8000:8000 chromadb/chroma:latest
```

Then set the environment variable before starting backend so the app uses the remote server instead of the local JSON fallback:

```powershell
$env:CHROMA_URL="http://localhost:8000"; npm run dev
```

Or create a `.env` file in `backend/`:

```ini
CHROMA_URL=http://localhost:8000
```

If `CHROMA_URL` is not set or the server is unreachable, the backend automatically falls back to a lightweight local JSON vector store at `data/vectors.json`.

## Next Steps / Enhancements

- Add hybrid retrieval (BM25 + embeddings)
- Add cross-encoder re-ranking
- Streaming token responses
- Auth & multi-tenant collections
- Support PDFs (parse to text)
- UI polish via shadcn/ui components

## Disclaimer

This is a minimal Proof of Concept for experimentation, not production ready.
