# 🧾 AI Invoice Processing — n8n + Claude + Gmail + Sheets

An automated, production-ready invoice processing workflow built on [n8n](https://n8n.io) using Claude AI, Gmail, and Google Sheets.

## What It Does

Automatically monitors Gmail for incoming invoices, extracts structured data using Claude AI, logs everything to Google Sheets, routes high-value invoices for human approval, and notifies the team on completion or error.

```
Gmail Trigger (every 5 min)
  → Filter: PDF or image attachment?
    → No  → Log skip to Sheets
    → Yes → Extract attachment
              → PDF  → Extract text (n8n native)
              → Image → Claude Vision (base64)
              → Claude claude-sonnet-4-6 (temp=0) extracts 13 fields
              → Parse response + calculate flags
              → Append to Google Sheets (idempotent)
              → Needs review? (confidence < 0.85 OR total > $500)
                → Yes → Send approval email → Wait 48h
                           → Approved/Rejected → Update Sheets → Summary email
                           → Timeout → Mark approval_timeout → Summary email
                → No  → Auto-approve → Update Sheets → Summary email

Error on any node → Error Handler → Log to Sheets + Alert email
```

## Workflows

| File | n8n ID | Purpose |
|------|--------|---------|
| `invoice-workflow.json` | `x3H4vpHtlM33nhKf` | Main invoice processing pipeline |
| `error-handler-workflow.json` | `su2Mlb8PCXc7ejDZ` | Catches failures, logs + alerts |

## Extracted Invoice Fields

| Field | Type | Notes |
|-------|------|-------|
| `invoice_number` | string | Triggers review if null |
| `vendor_name` | string | |
| `vendor_email` | string | |
| `issue_date` | ISO 8601 | YYYY-MM-DD |
| `due_date` | ISO 8601 | YYYY-MM-DD |
| `currency` | ISO 4217 | USD, NGN, GBP, EUR… |
| `subtotal` | number | |
| `tax_amount` | number | |
| `total_amount` | number | > $500 triggers review |
| `line_items` | JSON array | `[{description, quantity, unit_price, total}]` |
| `payment_terms` | string | |
| `po_number` | string | |
| `confidence_score` | float 0–1 | < 0.85 triggers review |

## Setup

### Prerequisites
- n8n Cloud account
- Anthropic API key (`sk-ant-...`)
- Gmail OAuth2 connected in n8n
- Google account (for Sheets)

### 1. Clone this repo
```bash
git clone https://github.com/YOUR_USERNAME/n8n-invoice-processing.git
cd n8n-invoice-processing
```

### 2. Configure MCP (for Claude Code integration)
```bash
cp .mcp.json.example .mcp.json
# Edit .mcp.json with your N8N_BASE_URL and N8N_API_KEY
```

### 3. Credentials to configure in n8n UI

#### Anthropic API Key
1. **Settings → Credentials → "Header Auth account"**
2. Set **Header Name**: `x-api-key`
3. Set **Header Value**: your Anthropic API key

#### Google Sheets OAuth2
1. **Settings → Credentials → Add → "Google Sheets OAuth2 API"**
2. Sign in with the same Google account as Gmail
3. Name it: `Google Sheets account`

### 4. Google Spreadsheet Setup
1. Create a spreadsheet named **"Invoice Processing"** in Google Sheets
2. Add two tabs: **"Invoice Log"** and **"Errors"**
3. **Invoice Log** headers (Row 1):
   ```
   timestamp | invoice_number | vendor_name | vendor_email | issue_date | due_date | total_amount | currency | confidence_score | needs_review | review_reason | is_high_value | is_overdue | status | gmail_message_id | processed_by | approved_at | approved_by
   ```
4. **Errors** headers (Row 1):
   ```
   timestamp | workflow_name | workflow_id | execution_id | node_name | error_message | error_stack | original_email_subject | original_email_from
   ```
5. Copy the spreadsheet ID from the URL and update it in nodes 3, 11, and 19 of the main workflow and the Sheets node in the error handler

### 5. Activate workflows
- Activate **Error Handler** first
- Then activate **Main Invoice Processing**

## Review Logic

An invoice is flagged for human review (`needs_review = true`) when **any** of:
- `confidence_score < 0.85`
- `total_amount > 500` (any currency)
- `invoice_number` is null/missing

Approval emails contain ✅ **APPROVE** and ❌ **REJECT** buttons that link to a unique webhook URL. Clicking either button resumes the paused workflow execution and routes accordingly. The wait timeout is **48 hours** — unanswered requests are marked `approval_timeout`.

## Architecture Notes

- **Idempotency**: Uses `appendOrUpdate` with `gmail_message_id` as the matching key in Sheets. The Gmail Trigger also tracks the last seen message ID, preventing re-processing on normal operation.
- **PDF vs. Image routing**: If the PDF text extraction returns empty (scanned/image-based PDF), Claude Vision can handle it via the image path — consider routing based on extracted text length.
- **Approval webhook**: Uses n8n's built-in `$resumeWebhookUrl` — no separate webhook sub-workflow needed.

## License

MIT
