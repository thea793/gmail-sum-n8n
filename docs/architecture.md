# Architecture

## Workflow stages

1. `Daily Gmail Poll`
   - Checks Gmail once per day at `9 AM`
   - Uses the configured Gmail label to scope what can be summarized

2. `Get Messages`
   - Fetches unread newsletter emails
   - Filters by sender list and minimum received date

3. `Mark Read`
   - Prevents the same newsletter from being summarized again on the next run

4. `Parse Email`
   - Extracts sender metadata
   - Prefers plain text, falls back to stripped HTML
   - Cleans newsletter boilerplate and tracking fragments

5. `Format for AI`
   - Sorts emails by content quality
   - Builds a constrained prompt with anti-hallucination rules

6. `OpenAI`
   - Generates the consolidated daily digest

7. `Format Email`
   - Converts the model output into styled HTML for delivery

8. `Send Email`
   - Sends the digest to the configured recipient

## Why this project layout

- The workflow export stays as the source of truth for automation logic.
- `docker-compose.yml` makes the runtime portable.
- `.env.example` captures the settings that vary by user or environment.
- The docs separate quick start from design details so the project is easier to maintain.

## Customization ideas

- Add an `IF` node to skip email delivery when no newsletters are found.
- Replace the sender string with multiple branches if you want per-newsletter handling.
- Add Slack or Discord delivery alongside email.
- Add an archive step that stores each day's digest in Notion, Google Sheets, or a database.
