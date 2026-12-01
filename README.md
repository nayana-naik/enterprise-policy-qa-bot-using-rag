# Starter RAG — Enterprise Policy Q&A Bot (n8n, no-code)

A no-code RAG chat bot built entirely from n8n nodes (Retriever → Vector
Store → Retrieval Chain), running on a local Ollama model, with a public
chat screen for Q&A over an internal enterprise knowledge base (IT support,
HR and company policies).

The workflow is `n8n-workflows/02-qna-chat-qdrant.json` — it queries a
Qdrant collection (`enterprise_kb`) that's already populated.

## Stack

- **n8n** — orchestration, no Python required (`localhost:5678`)
- **Ollama** (local) — `nomic-embed-text` for embeddings, `llama3.2:3b` for
  chat. Swappable to a public LLM (OpenAI/Anthropic/etc.) — see below.
- **Qdrant** — vector store holding the `enterprise_kb` collection:
  - **Qdrant via Docker** (what this project runs by default) — persistent
    local container, data lives in `./qdrant_storage` (gitignored)
  - **Qdrant Cloud free cluster** (alternate) — persistent, no container to
    run yourself, 1GB free tier at [cloud.qdrant.io](https://cloud.qdrant.io/accounts)

## Files

```
data/knowledge_items.csv          the dataset the knowledge base was built from
n8n-workflows/
  02-qna-chat-qdrant.json          Query + Generate, chat screen (Qdrant)
docker-compose.yml                 Fresh-start stack: just n8n
docker-compose.qdrant.yml          Local Qdrant container (default vector store)
```

## 0. Prerequisites

- [Ollama](https://ollama.com) installed and running on your machine
- Docker (for n8n and for the local Qdrant container)

Pull the two models used by default:

```bash
ollama pull nomic-embed-text
ollama pull llama3.2:3b
```

(Any Ollama chat model works — bigger models generally give better answers,
but see the note on tool-calling below if you build on top of this with an
Agent node.)

## 1. Start Qdrant

```bash
docker compose -f docker-compose.qdrant.yml up -d
```

If n8n also runs in Docker, connect the two:

```bash
docker network connect <your-n8n-docker-network> rag-qdrant
```

(Find your n8n container's network with
`docker inspect <n8n-container> --format '{{json .NetworkSettings.Networks}}'`.)
n8n reaches it at `http://qdrant:6333` (alias) or `http://rag-qdrant:6333`
(container name) — `http://localhost:6333` only works if n8n runs outside
Docker.

**Using Qdrant Cloud instead:** skip the container and point your Qdrant
credential (step 3) at your cluster URL + API key from
[cloud.qdrant.io/accounts](https://cloud.qdrant.io/accounts) instead.

## 2. Start n8n

**If you don't have n8n running yet:**

```bash
docker compose up -d
```

n8n is now at **http://localhost:5678**, and reaches Ollama on your host via
`http://host.docker.internal:11434`.

**If you already have n8n running** (e.g. Docker Desktop, `get-n8n.sh`, n8n
Desktop...), just use it — nothing extra to start for n8n itself.

## 3. Import the chat workflow

In n8n: **Workflows → Import from File**, and import
`n8n-workflows/02-qna-chat-qdrant.json`.

It references two credentials you need to create once (**Credentials →
Add Credential**):

- **Ollama** (`ollamaApi`) — Base URL: `http://host.docker.internal:11434`
  (or `http://localhost:11434` if n8n runs outside Docker)
- **Qdrant API** (`qdrantApi`), named **"Qdrant Cloud (free tier)"** to
  match what the workflow JSON expects:
  - Local Docker (default): URL = `http://qdrant:6333` (or
    `http://localhost:6333`); API Key = leave blank
  - Qdrant Cloud (alternate): URL = your cluster URL, e.g.
    `https://xxxxxxxx-xxxx-xxxx.us-east4-0.gcp.cloud.qdrant.io:6333`; API Key
    = your cluster's API key

Open each imported node that shows a credential warning and pick the
credential you just created (n8n credential IDs don't carry over between
instances on import).

## 4. Query + Generate (the QnA screen)

Open **RAG 02 - QnA Chat (Qdrant)**, click the **Active** toggle (top-right)
to turn the workflow on, then open the **"When chat message received"**
node and click **Open Chat** (or copy its webhook URL) — that's your QnA
screen, served by n8n itself at `localhost:5678`.

Per question: an `If` node first checks whether the message is a greeting
or small talk (e.g. "hi", "thanks") — those get a canned reply with no
retrieval. Everything else goes through the **Question and Answer Chain**:
embed the question → similarity search Qdrant (top 4 chunks) → stuff those
chunks into the prompt → generate the answer with the chat model.

> **Note on the AI Agent node**: n8n's AI Agent + Vector-Store-as-Tool
> pattern (the "no-code agentic RAG" approach) is what's described in n8n's
> own docs, and it's wired the same way here conceptually — but in testing,
> Ollama's tool-calling was unreliable with local models (the agent called
> the retrieval tool, got the right chunks back, and then still answered "I
> don't know"). The shipped workflow uses the simpler, non-agentic
> **Question and Answer Chain** instead, which was reliable in every test.
> If you swap to a cloud LLM with solid tool-calling (OpenAI, Anthropic),
> the Agent + Vector Store Tool pattern is worth revisiting for multi-tool
> workflows.

## 5. Swapping Ollama → a public LLM

The workflow has exactly two Ollama nodes to swap:

1. **Embeddings Ollama** → replace with **Embeddings OpenAI** (or Cohere,
   etc.) — note: the existing `enterprise_kb` collection was embedded with
   `nomic-embed-text`, so changing embedding models means re-ingesting the
   knowledge base with the new model (vector dimensions differ).
2. **Ollama Chat Model** → replace with **OpenAI Chat Model** / **Anthropic
   Chat Model**, pick a model, attach your API credential.

No other node needs to change — the Question and Answer Chain / vector
store nodes are model-agnostic.

## Cleanup

If you imported workflows into an n8n instance that already had other
projects on it, you may see leftover `TEST*`-prefixed workflows from
development — safe to delete from the n8n UI, they're not part of this
project.
