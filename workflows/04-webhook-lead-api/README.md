# Webhook Lead Qualification API (n8n)

Authenticated REST webhook API (`POST /leads`) in **n8n** that validates incoming B2B leads, scores and classifies them with **Google Gemini**, persists every lead in a built-in **Data Table**, returns an immediate structured JSON response, and sends an SMTP alert with a ready-to-send reply draft for high-priority leads (`score >= 4`).

## Flow

```text
POST /leads (Header Auth: X-API-Key)
  └── Input Validation (If: name, email, message)
        ├── false → Return 400 (validation_error)
        └── true  → Information Extractor (Gemini, retry 3x)
                      ├── error   → Return 502 (upstream_error)
                      └── success → Insert Row (Leads Data Table)
                                    → Respond to Webhook (200 JSON)
                                    → If (score >= 4) → Send Email Alert (SMTP)
```

## Highlights

- **Explicit HTTP contracts:** Header Auth (`403`), input validation (`400`), LLM error branch with retry (`502`), and structured success payload (`200`).
- **Low-latency response:** Returns `200 OK` immediately after saving the lead — SMTP notification runs asynchronously afterward so callers never wait on mail delivery.
- **Structured AI scoring:** Extracts `category`, `score` (1–5), `priority`, `summary`, and a ready-to-send Polish `draftReply`.

## Setup

1. Import [`workflow.json`](./workflow.json) in n8n.
2. Create a Data Table named `Leads` with columns: `name`, `email`, `company`, `message`, `category`, `score` (number), `priority`, `summary`, `draftReply`, and select it in `Insert row`.
3. Attach your **Header Auth** (`X-API-Key`), **Google Gemini API**, and **SMTP** credentials, and set your alert email in `Send an Email`.
4. Test with `POST /webhook-test/leads` (header `X-API-Key`, JSON body `{ name, email, company, message }`).

---

[ruszkowski.dev](https://ruszkowski.dev) · [LinkedIn](https://www.linkedin.com/in/aleksander-ruszkowski/) · [GitHub](https://github.com/olsonnx)
