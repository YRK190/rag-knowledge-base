# Local RAG KB

Minimal FastAPI + Milvus Lite demo for:

- uploading a document
- embedding it locally through `pymilvus.model`
- searching similar documents from a local `test.db`
- chatting with an LLM after retrieving related documents

## Setup

```bash
python3.10 -m venv rag-venv
./rag-venv/bin/python -m pip install --upgrade pip
./rag-venv/bin/python -m pip install -r requirements.txt
```

## Run

```bash
./rag-venv/bin/python -m fastapi dev main.py
```

Open `http://127.0.0.1:8000/docs`.

## API

- `POST /ingest`
- `GET /search?query=...&limit=2`
- `POST /chat`

## Notes

- The local database file is `test.db`.
- You can override the database path with `RAG_DB_PATH=/path/to/other.db`.
- The first startup may download the default embedding model from Hugging Face.
- The `HF_TOKEN` warning is optional. It only affects Hugging Face download limits, not Milvus Lite itself.
- `/chat` expects a ChatGLM-compatible chat completion endpoint configured with:
  `CHATGLM_API_URL`, `CHATGLM_API_KEY`, and `CHATGLM_MODEL`.
