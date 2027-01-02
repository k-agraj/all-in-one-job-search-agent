# All-in-One AI Job Search Agent (n8n)

A **single, self-contained n8n workflow** that automates daily 24-hour job discovery, company & 5-site salary research, ATS pre-submit auditing, tailored resume generation, PDF rendering (with automatic Markdown `.md` fallback), and interactive email replies — all inside **one importable JSON file** with zero sub-workflow dependencies.

## Features

- **Multi-Source 24-Hour Job Search (`tbs: "qdr:d"`):**
  - **Priority Companies** (e.g., Capital One, Mastercard, Fidelity Investments, State Street, BNY, MassMutual, Liberty Mutual, John Hancock / Manulife, JPMC)
  - **Top Target Companies** (matched to experience and commutable range)
  - **Nearby Employers** (local HQ employers in your commute radius)
  - **Direct ATS & Job Boards** (`greenhouse.io`, `lever.co`, `jobs.ashbyhq.com`, `myworkdayjobs.com`, LinkedIn, Indeed, Glassdoor, ZipRecruiter, SimplyHired)
  - **Startups** (Wellfound, Y Combinator / Work at a Startup, F6S, Startup Jobs, Built In) with base compensation filtering (e.g., `$140K+`)
- **Strict Commutability & Deduplication:** Filters out non-commutable locations and skips jobs already recorded in your `job_search_tracker` Data Table.
- **ATS Pre-Submit Audit & Truthful Resume Tailoring:** Applies single-column ATS-safe formatting (Rezi / Teal / Enhancv style), scores keyword alignment (`atsScore`), lists `missingKeywords`, and never fabricates experience.
- **5-Site Salary Benchmarking:** Cross-checks compensation across Levels.fyi, Glassdoor, PayScale, Salary.com, and Comparably via Serper.
- **PDF Rendering with Automatic `.md` Fallback:** Converts tailored Markdown resumes to styled HTML → PDF via Gotenberg. If Gotenberg is unreachable or not configured, it automatically falls back to attaching the tailored resume as a `.md` file.
- **Two-Way Email Interaction:** Reply to the agent's emails (via IMAP trigger) to update your profile, mark jobs as applied/skipped, or request a tailored resume for a specific job URL.

---

## Architecture

```mermaid
flowchart LR
  S["Daily 6 AM Schedule"] --> C["Workflow Config (Set)"]
  M["Manual Trigger"] --> C
  E["Email Trigger (IMAP)"] --> F["Filter Authorized Sender"] --> C
  C --> A["Job Search AI Agent<br/>(OpenRouter + Memory + Structured Output + Tools)"]
  A --> R{"Has Shortlisted Matches?"}
  R -- "False (Digest / Reply)" --> D["Send Digest or Reply Email (SMTP)"]
  R -- "True (Matches Found)" --> SP["Split Out Matches"] --> MD["Convert Resume to HTML"] --> HT["Build Styled Resume HTML"] --> G["Render Resume PDF (Gotenberg)"]
  G -- "Success" --> P["Send Tailored Resume (PDF)"]
  G -- "Error Fallback" --> MF["Prepare Markdown Fallback File"] --> ME["Send Tailored Resume (.md Fallback)"]
```

---

## Prerequisites: Credentials to Create Before Using

Create the following credentials in your n8n instance (**Credentials → Add Credential**) before running the workflow:

| # | Service | n8n Credential Type | How to Configure | Used By Node(s) |
|---|---|---|---|---|
| 1 | **OpenRouter** | `OpenRouter API` (`openRouterApi`) | Paste your OpenRouter API key from [openrouter.ai/keys](https://openrouter.ai/keys). Defaults to `openrouter/free` (auto-routes around congested free providers; accounts with `< $10` lifetime credits are capped at 50 free requests/day, or switch to `anthropic/claude-sonnet-4.6` with credits). | `OpenRouter Chat Model`, `OpenRouter Fixer Model` |
| 2 | **Serper (Google Search)** | `Header Auth` (`httpHeaderAuth`) | **Name:** `X-API-KEY` <br/> **Value:** Your Serper API key from [serper.dev](https://serper.dev). | `search_jobs_web`, `research_company_and_salary` |
| 3 | **SMTP (Outbound Email)** | `SMTP` (`smtp`) | Your SMTP host, port, user, password, and SSL/TLS settings (e.g., Gmail App Password, Fastmail, Postmark, or custom SMTP). | `Send Digest or Reply Email`, `Send Tailored Resume (PDF)`, `Send Tailored Resume (.md Fallback)` |
| 4 | **IMAP (Inbound Email, optional)** | `IMAP` (`imap`) | Your IMAP host, port, user, and password if you want to reply to emails to interact with the agent. | `Email Trigger (IMAP)` |

> **Optional — Gotenberg PDF Renderer:** No credential is required. If you do not run Gotenberg, the workflow will automatically fall back to sending `.md` resume attachments. To enable PDF rendering locally, run `docker compose -f docker-compose.gotenberg.yml up -d`.

---

## Setup Instructions

### 1. Create the Two n8n Data Tables
In n8n, go to **Data Tables** and create two tables matching the exact column names and types in [docs/data-tables-schema.md](docs/data-tables-schema.md):
1. `job_search_profile` (seed one row with `profileKey = "default"` and your resume/preferences)
2. `job_search_tracker` (leave empty; the agent populates this automatically)

### 2. Import the Workflow JSON
1. Open n8n → **Workflows** → **Add Workflow** → **Import from File**.
2. Select [`workflows/all-in-one-ai-job-search-agent.json`](workflows/all-in-one-ai-job-search-agent.json).

### 3. Bind Credentials & Data Tables
1. Open each credentialed node listed in the table above and select your newly created credentials.
2. Open the four Data Table tool nodes (`get_profile`, `upsert_profile`, `list_tracked_jobs`, `save_tracked_job`) and confirm `job_search_profile` / `job_search_tracker` are selected.

### 4. Configure Your Email & Gotenberg URL
1. Open the **`Workflow Config`** node and update:
   - `ownerEmail`: your destination email address
   - `fromEmail`: your sender email address (matching your SMTP credential)
   - `gotenbergUrl`: your Gotenberg endpoint (default `http://localhost:3000/forms/chromium/convert/html`)
2. Open the **`Filter Authorized Sender`** node and set the `rightValue` to your `ownerEmail` so only your own emails can trigger the agent via IMAP.

### 5. Test & Activate
1. Click **Execute Workflow** (uses `Manual Trigger`) to run your first end-to-end search and verify the email arrives.
2. Once verified, toggle the workflow **Active** to enable the daily 6:00 AM schedule and IMAP reply listener.

---

## Multi-User / Adding Another Person

To run this automation for a second person on the same n8n instance:
1. **Separate Tracker Table:** Create a dedicated tracker table (e.g., `job_search_tracker_<name>`) with the same schema, and point `list_tracked_jobs` and `save_tracked_job` in the cloned workflow to it.
2. **Distinct `profileKey` & `sessionKey`:** Add a new row in `job_search_profile` (e.g., `profileKey = "<name>"`), then update `Workflow Config` (`profileKey`, `sessionKey`, `ownerEmail`) and `Filter Authorized Sender` (`rightValue`) in the cloned workflow.
3. **Staggered Schedule:** Offset the daily schedule trigger by 15+ minutes (e.g., `6:15 AM`) to avoid concurrent API/rate-limit contention.
4. **Dedicated IMAP Mailbox (if using email replies):** Two active workflows polling the same `INBOX` with `UNSEEN` → `read` will mark emails as read before the other sees them, so use a separate mailbox or folder per person if both use two-way email replies.

---

## Repository Contents

- [`workflows/all-in-one-ai-job-search-agent.json`](workflows/all-in-one-ai-job-search-agent.json) — Sanitized, single-file n8n workflow ready to import
- [`docs/data-tables-schema.md`](docs/data-tables-schema.md) — Exact Data Table column definitions & sample `default` profile row
- [`docker-compose.gotenberg.yml`](docker-compose.gotenberg.yml) — Optional Docker Compose file for local PDF rendering via Gotenberg
