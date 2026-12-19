# n8n Automations

Production-oriented AI and workflow automation templates built in **n8n** — focused on practical business and media use cases (LLM batch triage, structured outputs, RAG, authenticated webhook APIs, data tables, error handling).

## Workflows

| # | Workflow | What it does | Key stack |
|---|---|---|---|
| 01 | [Newsroom Radar AI](./workflows/01-newsroom-radar-ai/) | Local RSS monitoring (Warsaw/Radom), LLM Batch Triage, radio lead & FB post generation, Data Table logging, SMTP alerts | `n8n`, `Gemini API`, `Data Tables`, `SMTP` |
| 02 | [Invoice Extractor AI](./workflows/02-invoice-extractor-ai/) | Dual-trigger (Form + IMAP) multi-PDF invoice extractor, Polish MF White List VAT check, duplicate protection & accounting validation | `n8n`, `Gemini API`, `MF VAT API`, `Data Tables`, `IMAP/SMTP` |
| 03 | [PDF RAG Assistant](./workflows/03-pdf-rag-assistant/) | PDF ingestion (chunking + Gemini embeddings) & conversational AI Agent with memory answering strictly from uploaded documents | `n8n`, `Gemini API`, `RAG`, `Vector Store`, `AI Agent` |
| 04 | [Webhook Lead API](./workflows/04-webhook-lead-api/) | Authenticated `POST /leads` webhook API with input validation (`400`), Gemini lead scoring & reply drafting (`502` on error), Data Table logging, `200` JSON response, and hot-lead SMTP alerts | `n8n`, `Webhook API`, `Gemini API`, `Data Tables`, `SMTP` |

## Usage

Each folder under `workflows/` contains a sanitized `workflow.json` (no API keys, credentials, or instance IDs) and a short `README.md` with setup instructions. Import any `workflow.json` directly into n8n (`Workflows → Import from File`) and attach your own credentials.

---

**Aleksander Ruszkowski** — [ruszkowski.dev](https://ruszkowski.dev) · [LinkedIn](https://www.linkedin.com/in/aleksander-ruszkowski/) · [GitHub](https://github.com/olsonnx)
