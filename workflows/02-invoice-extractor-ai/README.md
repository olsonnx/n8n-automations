# Invoice Extractor AI (n8n)

Automated PDF invoice processing pipeline in **n8n** tailored for Polish accounting rules. Accepts invoices via **web form** or **IMAP email** (handling multiple PDF attachments per message), extracts structured fields with **Google Gemini**, verifies the seller's NIP and bank account against the official Polish **Ministry of Finance White List VAT API** (`wykazpodatnikowvat.mf.gov.pl`), checks for duplicates, validates `net + VAT = gross` math, logs to an **n8n Data Table**, and sends SMTP review or duplicate alerts.

## Flow

```text
Form Upload / Email (IMAP) → Split & Filter PDFs (JS) → Extract PDF Text
→ Information Extractor (Gemini) → Check Polish White List VAT API (MF)
→ Data Table Lookup (Dedup) → If Duplicate?
                                ├── True  → Email Alert ([DUPLIKAT])
                                └── False → Insert Row (Invoices) → If Needs Review? → Email Alert
```

## Highlights

- **Multi-PDF binary ingestion:** Handles 1 or N PDF attachments per email/form upload and drops non-PDF files (e.g., email signature logos).
- **Polish White List VAT check (MF API):** Calls `wykazpodatnikowvat.mf.gov.pl` to verify `statusVat === 'Czynny'` and match the invoice's bank account number.
- **Duplicate invoice protection:** Checks `(invoiceNumber, sellerNip)` in `Invoices` before inserting (`alwaysOutputData: true`) to prevent double payments.
- **Accounting validation:** Flags `needsReview = true` if `grossAmount >= 1000`, `net + VAT ≠ gross`, VAT status is inactive, or bank account is not whitelisted.

## Setup

1. Import [`workflow.json`](./workflow.json) in n8n.
2. Connect your **Google Gemini API**, **IMAP**, and **SMTP** credentials (update sender/recipient emails).
3. Create an n8n Data Table named `Invoices` with columns: `invoiceNumber`, `sellerName`, `sellerNip`, `issueDate`, `dueDate`, `netAmount` (number), `vatAmount` (number), `grossAmount` (number), `currency`, `isMathValid` (boolean), `needsReview` (boolean), `summary`.
4. Test with a sample PDF via the Form Trigger or IMAP inbox, then click **Publish**.

---

[ruszkowski.dev](https://ruszkowski.dev) · [LinkedIn](https://www.linkedin.com/in/aleksander-ruszkowski/) · [GitHub](https://github.com/olsonnx)
