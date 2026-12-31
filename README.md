# DocFirst: IT Help Desk Assistant

DocFirst answers employee IT questions from company documents first. It searches the public web only when those documents don't hold enough to answer, and it shows how it reached each answer.

## Why

IT help desks get the same questions again and again: VPN setup, password resets, MFA, software access. The answers are usually written down, but hard to find. A general chatbot may also invent company policy. DocFirst grades the evidence it retrieves before it answers from it.

## How it works

```text
Question
  └─ Route ── greeting or small talk ──> reply directly
       │
       └─ IT question
            └─ Search company documents (Pinecone, top 4 chunks)
                 └─ Grade the evidence
                      ├─ good ──> answer from company documents
                      └─ weak ──> search the web (Tavily)
                                    └─ Grade the results
                                         ├─ good ──> answer, marked as web information
                                         └─ weak ──> rewrite the question and retry once,
                                                     then report insufficient evidence
```

## Features

- Routing, grading, query rewriting and retry as a LangGraph state machine
- Source citations and a step-by-step trace for every answer
- Upload of PDF, TXT, Markdown and DOCX files, protected by an admin key
- SQLite log of each question, its source and its decision path
- FastAPI backend with a plain HTML, CSS and JavaScript front end

## Tech stack

| Part | Technology |
|---|---|
| Workflow | LangGraph |
| Language model | `openai/gpt-oss-20b`, served by Groq |
| Embeddings | `llama-text-embed-v2`, hosted by Pinecone |
| Vector database | Pinecone (serverless) |
| Web search | Tavily |
| Backend | FastAPI |
| Audit log | SQLite |

## Setup

You need Python 3.12 and API keys for Groq, Pinecone and Tavily. All three have free plans. Python 3.14 is not supported, because `langchain-pinecone` requires an earlier version.

```bash
python3 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_key
PINECONE_API_KEY=your_pinecone_key
TAVILY_API_KEY=your_tavily_key
GROQ_MODEL=openai/gpt-oss-20b
EMBEDDING_MODEL=llama-text-embed-v2
PINECONE_INDEX_NAME=docfirst-free
PINECONE_NAMESPACE=company-it-kb
ADMIN_API_KEY=choose_a_password
```

The app deletes and recreates a Pinecone index with this name if its vector size doesn't match the embedding model.

Load the sample documents once, then start the app:

```bash
python ingest_sample_kb.py
python run.py
```

Open http://127.0.0.1:8080. API documentation is at http://127.0.0.1:8080/docs.

## Try it

| Question | Expected source |
|---|---|
| Hello! | `direct` |
| How do I connect to the company VPN? | `private_kb` |
| Can IT support ask me for my MFA code? | `private_kb` |
| What is the latest Microsoft Teams outage guidance? | usually `web_search` |

## API

| Endpoint | Purpose |
|---|---|
| `GET /api/health` | Health check |
| `POST /api/chat` | Body `{"question": "..."}`. Returns `answer`, `source_used`, `trace`, `citations` and `rewritten_query` |
| `POST /api/ingest` | File upload with the `X-Admin-Key` header |

## Project layout

```text
app/
  api/routes.py          API endpoints
  core/                  settings and logging
  rag/workflow.py        LangGraph workflow
  rag/vectorstore.py     embeddings and Pinecone
  rag/state.py           shared state and grading schemas
  services/              document loading and audit log
data/sample_kb/          sample company IT documents
templates/, static/      web interface
ingest_sample_kb.py      loads the sample documents
run.py                   starts the server
```

## Docker

```bash
docker build -t docfirst .
docker run --env-file .env -p 8080:8080 docfirst
```

For Docker, write `.env` lines as `NAME=value`, with no spaces or quotes.

## Current limitations

- Loading the same document twice stores duplicate chunks.
- The chat endpoint has no user authentication.
- There are no automated tests yet.

## Changes in this version

- Replaced OpenAI with Groq for the language model and Pinecone-hosted embeddings, so the project runs on free plans.
- Renamed the project and rewrote the documentation to match the code.

## Credits

Based on [Enterprise-IT-Support-Agentic-RAG-Copilot](https://github.com/entbappy/Enterprise-IT-Support-Agentic-RAG-Copilot) by entbappy, licensed under Apache 2.0. See `LICENSE`.
