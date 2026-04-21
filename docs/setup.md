# Setup Guide

## 1. Prepare Gmail

1. Create a Gmail label for the newsletters you want included in the digest.
2. Apply that label manually or with Gmail filters for these senders:
   - `dwarkesh+blog@substack.com`
   - `bensbites@substack.com`
   - `natesnewsletter@substack.com`
   - `info@youreverydayai.com`
   - `thebatch@deeplearning.ai`
3. Find the Gmail label ID you want the workflow to use and place it in `.env` as `GMAIL_LABEL_ID`.

## 2. Configure local runtime

1. Copy `.env.example` to `.env`.
2. Set:
   - `DIGEST_RECIPIENT`
   - `GMAIL_LABEL_ID`
   - `GMAIL_RECEIVED_AFTER`
   - `NEWSLETTER_SENDERS`
   - `N8N_ENCRYPTION_KEY`

## 3. Start n8n

```bash
docker compose up -d
```

Open `http://localhost:5678`.

## 4. Import the workflow

Import `newsletter-summarizer-flow-n8n.json` into `n8n`.

## 5. Reconnect credentials

The workflow includes placeholder credential references. After import:

1. Open the `Daily Gmail Poll`, `Get Messages`, `Mark Read`, and `Send Email` nodes.
2. Attach your Gmail OAuth2 credential.
3. Open the `OpenAI` node.
4. Attach your OpenAI API credential.

## 6. Test the workflow

1. Make sure there are unread emails that match the label and sender filters.
2. Run the workflow manually.
3. Confirm that:
   - Gmail messages are fetched
   - Messages are marked as read
   - A summary is generated
   - The digest email is delivered

## 7. Activate it

Once the manual run works, activate the workflow so the daily polling schedule runs automatically.

## Troubleshooting

- If `Get Messages` returns nothing, double-check the Gmail label ID and sender filter.
- If the workflow imports but credentials are disconnected, that is expected. Reconnect them in `n8n`.
- If the digest runs at the wrong hour, update `GENERIC_TIMEZONE` in `.env`.
