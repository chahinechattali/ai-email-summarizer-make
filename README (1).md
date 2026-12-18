# AI Email Summarizer (Make + LLM)

An end-to-end automation that summarizes incoming emails with a Large Language Model (LLM) and logs the results to a data platform. Built with [Make](https://www.make.com) (a no-code / low-code automation platform, similar to n8n).

## Workflow

```
Gmail (new email)  ->  LLM summarization (2 sentences)  ->  Google Sheets (structured log)
```

Three connected modules:

1. **Watch New Emails** (Gmail) — triggers on each new email in the inbox.
2. **Summarize Email** (LLM) — sends the email to an LLM with a summarization prompt and returns a 2-sentence summary.
3. **Add Summary Row** (Google Sheets) — stores subject, sender, date and the AI summary as a new row.

## What it does

- Watches the inbox for incoming emails
- Passes each email (subject + body) to an LLM via API, using a focused prompt
- Writes `Subject | Sender | Date | Summary` into a spreadsheet used as a data platform

## The prompt (prompt engineering)

```
Summarize the following email in exactly 2 sentences.
Return only the summary, with no heading or bullet points.

Subject: {{subject}}
From: {{sender}}
Email body: {{body}}
```

## Tech & concepts

- **Automation platform:** Make (end-to-end workflow / AI agent style orchestration)
- **LLM integration:** API call to a GPT model, prompt engineering
- **Data platform:** Google Sheets
- **API integrations:** Gmail, LLM provider, Google Sheets
- **Tested** live on real inbox data (summaries verified, correct rows written)

## Files

- `blueprint.json` — the Make scenario, importable into Make (**Create a scenario -> ... -> Import Blueprint**). Connection IDs and the spreadsheet ID are redacted; add your own after import.
- `screenshots/` — the workflow canvas and the resulting spreadsheet.

## How to run it yourself

1. Create a free Make account.
2. Create a new scenario -> **Import Blueprint** -> select `blueprint.json`.
3. Reconnect the three modules to your own Gmail, LLM and Google Sheets accounts.
4. Create a sheet with columns `Subject | Sender | Date | Summary`.
5. Run once to test, then schedule.

## Author

Chahine Chattali — github.com/chahinechattali
