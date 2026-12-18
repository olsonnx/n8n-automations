# Newsroom Radar AI (n8n)

Automated local newsroom monitoring and AI triage pipeline in **n8n**. Tracks regional RSS feeds (**Warsaw** / **Radom**), scores urgency in batches with **Google Gemini**, generates radio leads and Facebook drafts for urgent stories (`>= 4/5`), logs results to an **n8n Data Table**, and sends SMTP alerts.

## Flow

```text
Schedule (30m) / Manual → Config (city) → Switch (Warsaw / Radom) → Multi-RSS
→ Remove Duplicates → Limit (20) → Aggregate → LLM Batch Triage (1 API call)
→ Split Out → LLM Lead Writer → Data Table Log → If (>= 4/5) → Email Alert
```

*(Includes an `Error Trigger → Email Alert` branch for unattended failures.)*

## Highlights

- **Batch Triage:** Evaluates up to 20 headlines in a single LLM call (~90% fewer API requests).
- **No hallucinated URLs:** The model returns only item indexes (`0..19`); titles and links are pulled from the original feed data.
- **Structured Outputs + Auto-Fix:** Enforced JSON schemas on both LLM steps.
- **Production basics:** Cross-run deduplication, `retryOnFail` (3×), `continueRegularOutput` on RSS, `Europe/Warsaw` schedule, and Data Table logging (`Newsroom Dispatches`).

## Setup

1. Import [`workflow.json`](./workflow.json) in n8n.
2. Connect your **Google Gemini API** and **SMTP** credentials (update sender/recipient emails).
3. Create an n8n Data Table named `Newsroom Dispatches` with columns: `city`, `title`, `category`, `urgency` (number), `radioLead`, `fbPost`, `sourceUrl`, `isUrgent` (boolean).
4. Pick `warszawa` or `radom` in `Config`, test manually, then click **Publish**.

---

[ruszkowski.dev](https://ruszkowski.dev) · [LinkedIn](https://www.linkedin.com/in/aleksander-ruszkowski/) · [GitHub](https://github.com/olsonnx)
