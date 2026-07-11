# Exhibition Lead Capture Automation (n8n)

Turn a photo of a handwritten feedback form into a clean CRM row and an AI-drafted thank-you email — automatically, with a human in the loop only when the handwriting is genuinely unreadable.

Built for exhibition stalls, where sales reps collect paper feedback forms with a visiting card stapled to them, snap a photo, and drop it in a shared Google Drive folder. Everything after that is automated.

## What it does

```
 Rep photographs form  →  Google Drive folder
                                 │
                          [1] Extraction
                                 │
                  Claude Sonnet reads the form
                                 │
                  confidence < 0.75 or a high-stakes
                  field is uncertain?
                     │                      │
                    yes                     no
                     │                      │
              Claude Opus re-read           │
                     │                      │
             still < 0.6 confidence?        │
                     │                      │
                    yes                     │
                     │                      │
            ┌────────▼────────┐             │
            │ "Needs Review"  │             │
            │  sheet (human)  │             │
            └────────┬────────┘             │
                     │                      │
              [2] Verification loop         │
              human sets Status=Verified    │
                     │                      │
                     └──────────┬───────────┘
                                │
                       "Leads" sheet (row added)
                                │
                       [3] Thank-you email
                                │
                    Claude drafts → Gmail sends
                                │
                       Row marked "Emailed"
```

The three workflows are deliberately decoupled. They talk to each other only through the Google Sheet, which means a lead reaches the email step exactly once whether it came straight from extraction or via the human review queue — no lead is emailed twice, none is missed.

## The three workflows

### 1. `workflows/1-feedback-form-extraction.json`

Watches a Google Drive folder for new photos. Downloads each image, base64-encodes it, and sends it to **Claude Sonnet** with a strict extraction schema covering the visiting card (name, title, company, email, phone, address), the form metadata (category, tags, date), the meeting summary bullets, action points, and the sales rep.

The model is asked to return its own **confidence score** plus a list of fields it was unsure about. That drives a two-tier escalation:

| Condition | Action |
|---|---|
| Confidence ≥ 0.75 and no high-stakes field flagged | Write straight to the **Leads** sheet |
| Confidence < 0.75, or `category`/`price`/`certifications` flagged | Re-read with **Claude Opus** |
| Opus still returns < 0.6 | Route to the **Needs Review** sheet for a human |

Around 90% of forms only ever cost the cheap Sonnet pass. Opus and humans are reserved for the genuinely messy ones.

Each form gets a `Form Hash` derived from the image bytes, and the sheet write is an *append-or-update* keyed on that hash — so re-uploading the same photo corrects the existing row instead of creating a duplicate.

### 2. `workflows/2-needs-review-verification-loop.json`

Watches the **Needs Review** sheet. When a human sets `Status = Verified` (and the row isn't already `Processed = Yes`), it parses the `Best Guess JSON` column — including any hand-corrections typed directly into it — and promotes the lead to the main **Leads** sheet, marked `human-verified` with confidence 1.0.

Two guards matter here:

- The `Processed = Yes` flag is what stops the row from re-firing the workflow (and re-creating the lead, and re-sending the email) every time anyone touches that row again.
- If the hand-edited JSON is malformed, the row is flagged `ERROR: Invalid JSON` rather than silently writing garbage into the CRM.

### 3. `workflows/3-thank-you-email.json`

Fires once per genuinely **new row** in the Leads sheet — regardless of which of the two paths above put it there. Sends the visitor's details to Claude, which drafts a personalised opening and closing paragraph, then assembles an HTML email that includes the meeting summary as a bulleted recap, sends it via Gmail, and marks the row `Emailed = Yes`.

If the extracted email address is blank (unreadable handwriting on the card), the send is skipped rather than failing loudly or mailing a bad address.

> **Note on the email template:** the production HTML template — branding, logo, colours, tagline — is client property and is **not** included in this repository. The `Parse Email Draft` node ships a neutral placeholder template with the same data shape. Drop your own HTML in; the surrounding logic is unchanged.

## Setup

### Prerequisites

- A running n8n instance (self-hosted or cloud)
- An Anthropic API key
- A Google account with Drive, Sheets, and Gmail access

### 1. Create the Google Sheet

One spreadsheet with two tabs:

**Tab `Leads`** — columns:

```
Form Hash | Date | Visitor Name | Title | Visitor Company | Email | Phone |
Address | Category | Tags | Meeting Summary | Action Points | Sales Rep |
Follow-up Note | MOM Status | Extraction Confidence | Model Used | Logged By | Emailed
```

**Tab `Needs Review`** — columns:

```
Date | Best Guess JSON | Confidence | Low Confidence Fields | Logged By | Status | Form Hash | Processed
```

Also create a Google Drive folder for reps to upload form photos into.

### 2. Create the n8n credentials

Under **Credentials → New**, create these four. Each one gets an internal ID you'll need in the next step.

| Credential type | Used by |
|---|---|
| Anthropic API | Both extraction passes, and the email drafter |
| Google Drive OAuth2 | Drive trigger, file download |
| Google Sheets OAuth2 | All sheet reads/writes |
| Gmail OAuth2 | Sending the thank-you email |

The Google credentials can all share one Google Cloud OAuth Client ID/Secret.

### 3. Import the workflows and fill in the placeholders

Import each file from `workflows/`, then replace every placeholder. Nothing is hardcoded to a real account — every value below is a stub you must fill in.

| Placeholder | Where to find the value |
|---|---|
| `ANTHROPIC_CREDENTIAL_ID_PLACEHOLDER` | Your Anthropic credential in n8n |
| `GOOGLE_DRIVE_CREDENTIAL_ID_PLACEHOLDER` | Your Google Drive credential in n8n |
| `GOOGLE_SHEETS_CREDENTIAL_ID_PLACEHOLDER` | Your Google Sheets credential in n8n |
| `GOOGLE_SHEETS_TRIGGER_CREDENTIAL_ID_PLACEHOLDER` | Your Google Sheets **Trigger** credential in n8n |
| `GMAIL_CREDENTIAL_ID_PLACEHOLDER` | Your Gmail credential in n8n |
| `GOOGLE_SHEET_ID_PLACEHOLDER` | The `/d/<THIS_PART>/edit` segment of your sheet's URL |
| `NEEDS_REVIEW_SHEET_GID_PLACEHOLDER` | The `#gid=<THIS_PART>` of the Needs Review tab's URL |
| `GOOGLE_DRIVE_FOLDER_ID_PLACEHOLDER` | The `/folders/<THIS_PART>` segment of your Drive folder's URL |
| `DRIVE_FOLDER_NAME_PLACEHOLDER` | Display name of that Drive folder |
| `COMPANY_NAME_PLACEHOLDER` | Your company name (appears in prompts and the email) |
| `COMPANY_LOGO_URL_PLACEHOLDER` | A publicly reachable URL for your logo |
| `WEBHOOK_ID_PLACEHOLDER` | Regenerated by n8n on import — leave as-is |

In practice the easiest path is to import a workflow, open each node that shows a red "credential not found" warning, and pick the right credential from the dropdown — n8n rewrites the ID for you.

### 4. Activate

All three workflows ship with `"active": false` so nothing fires against a half-configured account. Activate them in order (1 → 2 → 3) once the placeholders are filled and you've run a test photo through.

## Models

| Workflow | Model | Why |
|---|---|---|
| Extraction, first pass | `claude-sonnet-4-6` | Strong vision, cheap enough to run on every form |
| Extraction, escalation | `claude-opus-4-8` | Best-in-class on ambiguous handwriting; only ~10% of forms reach it |
| Email drafting | `claude-haiku-4-5-20251001` | Plain text generation, no vision needed |

## Design notes

**Why watch the sheet, not the workflows.** The email workflow triggers on "row added" to the Leads sheet rather than on completion of workflow 1 or 2. The sheet is the single source of truth, so both upstream paths converge safely and neither can double-send.

**Why the model reports its own confidence.** Handwriting extraction fails silently — a wrong character in a category code or a phone number looks exactly like a right one. Asking the model to flag its own uncertainty converts a silent failure into a routed one.

**Why high-stakes fields escalate even at high confidence.** A wrong character in free text is cosmetic. A wrong character in a category letter, a price, or a certification code is a business error, so those fields escalate to Opus on any doubt at all.

## Security

No credentials, API keys, tokens, sheet IDs, folder IDs, or instance identifiers are present in this repository. n8n stores credentials server-side and workflow JSON only ever carries references to them — every such reference here has been replaced with a named placeholder.
