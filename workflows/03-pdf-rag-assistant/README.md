# PDF RAG Assistant (n8n)

Retrieval-Augmented Generation (RAG) knowledge-base assistant in **n8n**. Lets users upload PDF documents via a web form, splits and embeds them using **Google Gemini Embeddings**, stores vectors in a shared vector store (`company_docs`), and exposes a conversational **AI Agent** with memory that answers strictly from the uploaded documents.

## Flow

```text
Ingest: Form Upload (.pdf) → Default Data Loader (Binary) + Recursive Text Splitter (800 / 100)
        → Gemini Embeddings → Vector Store (insert: company_docs)

Query:  Chat Trigger → AI Agent (Gemini Chat Model + Simple Memory)
        └── Tool: search_company_docs (retrieve-as-tool + Gemini Embeddings)
```

## Highlights

- **Chunking with overlap:** `RecursiveCharacterTextSplitter` (`800` chars / `100` overlap) preserves sentence and paragraph context across chunk boundaries.
- **Agentic retrieval (`retrieve-as-tool`):** The agent actively queries `search_company_docs` with reformulated queries instead of blindly injecting raw chat input.
- **Anti-hallucination guardrail:** System prompt restricts answers strictly to retrieved chunks and refuses out-of-scope questions.
- **Zero-dependency prototype → drop-in production:** Uses `Simple Vector Store` in-memory for instant local testing; swap the two vector store nodes for **Qdrant** or **Supabase `pgvector`** for persistent production storage.

## Setup

1. Import [`workflow.json`](./workflow.json) in n8n.
2. Attach your **Google Gemini API** credential to `Google Gemini Chat Model`, `Embeddings Google Gemini`, and `Embeddings Google Gemini1`.
3. Run the **On form submission** trigger to upload one or more PDF files.
4. Click **Open Chat** and ask questions about the uploaded document.

---

[ruszkowski.dev](https://ruszkowski.dev) · [LinkedIn](https://www.linkedin.com/in/aleksander-ruszkowski/) · [GitHub](https://github.com/olsonnx)
