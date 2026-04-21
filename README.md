# Newsletter Summarizer Automation

This project packages an `n8n` workflow that collects unread AI and tech newsletters from Gmail, summarizes them with OpenAI, and emails a daily digest.

## What it does

- Polls Gmail daily at `9:00 AM`
- Pulls unread messages from a curated list of newsletter senders
- Parses and cleans newsletter content
- Uses `chatgpt-4o-latest` to produce a concise digest
- Sends the digest to a configured recipient email

## Project files

- `newsletter-summarizer-flow-n8n.json`: importable workflow export
- `docker-compose.yml`: local `n8n` runtime
- `.env.example`: required environment variables
- `docs/setup.md`: step-by-step setup guide
- `docs/architecture.md`: workflow design and customization notes

## Quick start

1. Copy `.env.example` to `.env` and fill in the values.
2. Start `n8n`:

```bash
docker compose up -d
```

3. Open `http://localhost:5678`.
4. Import `newsletter-summarizer-flow-n8n.json`.
5. Reconnect the `Gmail OAuth2` and `OpenAI API` credentials inside `n8n`.
6. Activate the workflow after testing it manually.

## Required configuration

The workflow expects these environment variables inside `n8n`:

- `DIGEST_RECIPIENT`
- `GMAIL_LABEL_ID`
- `GMAIL_RECEIVED_AFTER`
- `NEWSLETTER_SENDERS`

## Newsletter sources included

- Dwarkesh's Blog
- Ben's Bites
- Nate's Newsletter
- Your Everyday AI
- The Batch

## Notes

- The workflow export has been sanitized so you can reconnect your own credentials.
- The polling schedule is set in the workflow to run once daily at `9 AM`.
- Gmail label filtering uses the Gmail label ID, not the display name.

See `docs/setup.md` for the full setup flow.
