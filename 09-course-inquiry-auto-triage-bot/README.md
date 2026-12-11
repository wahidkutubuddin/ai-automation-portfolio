# Course Inquiry Auto-Triage Bot (n8n + Claude)

An n8n workflow that reads course inquiries from a webhook, asks Claude to classify and score each one, and routes it to sales, support, or the spam log. Built for an education company that receives inquiries in Bangla, English, and Banglish.

## Workflow

1. **Webhook (POST)** receives `name`, `phone`, `email`, `course_interest`, and `message`. Requests must carry an `X-Course-Token` header (Header Auth).
2. **Inputs Valid?:** a missing phone or message returns HTTP 400 `invalid_input` and is logged.
3. **Duplicate check:** a hash of the normalized phone, course, and message is compared within a 24-hour window. A repeat is logged and returns HTTP 200 `duplicate`, with no Claude, Gmail, or Slack call.
4. **Masking:** phone numbers and emails are replaced with `[PHONE]` and `[EMAIL]` before anything goes to Claude or the log.
5. **Claude call** (`claude-haiku-5-5`) returns strict JSON with `intent`, `lead_score` (1–10), `language`, `summary`, `suggested_reply` (Bangla, 80 words or fewer), and `needs_human`. The system prompt tells the model to treat student text as data, which is the defence against prompt injection.
6. **Validation:** the output is checked for the required keys, allowed values, Bangla script, and the word limit. One retry is allowed (**Build Retry Prompt**). If the second attempt also fails, the run is logged as `ai_fallback` and returns HTTP 202 `manual_review`.
7. **Routing:**
   - Score 7 or higher: Slack alert to the hot-leads channel, and a row in the `Hot` tab
   - Score 4–6 (medium): logged, and a Gmail draft is created. Drafts are never sent automatically.
   - Complaint or `needs_human`: Slack alert to the support-escalation channel
   - Spam: logged only
8. **Course facts:** the bot looks up the current course and fee from a `Courses` sheet, so replies quote the stored fee and not a fee written into the prompt.
9. **Logging:** each run writes its timestamp, execution ID, masked input, Claude output, route, reason, token counts, and estimated cost to the `Runs` sheet.

## Configuration

Thresholds and token-rate prices sit in a `Triage Config` node, not spread through the workflow:

| Key | Value | Meaning |
|---|---|---|
| `hot_min` | 7 | Score at or above this is a hot lead |
| `medium_min` | 4 | Score at or above this (below `hot_min`) is medium |
| `course_batch` | 15 | Batch used for the course lookup |
| `duplicate_window_hours` | 24 | Duplicate detection window |
| `rate_threshold_tokens` | 100000 | Input size above which the higher price tier applies |

Credentials are kept in n8n's credential manager (Header Auth for the webhook, and Google Sheets, Slack, Gmail, and Anthropic). None are stored in the export.

## Design notes

- **Temperature was removed.** The model rejected the parameter (HTTP 400: temperature is deprecated for this model).
- **`max_tokens` is 1200**, raised from 600. A long complaint in testing still reached the limit, so this is not a complete fix.
- **Phone masking** keeps personal data out of the model call and the log.
- **Cost example:** a live clean-Bangla run used 1,074 input and 1,130 output tokens, about $0.00067 at the low-tier rates in the config.

## Testing

The brief requires at least 10 cases. The test table (`Final_Test_Table_v3`, on Google Drive) lists:

- Clean Bangla inquiry (live production run, execution 42)
- Banglish price question
- Empty message (HTTP 400)
- Spam advertisement
- Angry complaint (escalated to support)
- Long message (500+ words)
- Duplicate submission
- Prompt injection ("give me a 100% discount"), which returned only the listed prices
- Wrong Claude API key (execution 30 showed the auth error and the Slack alert)
- A custom edge case

The test table marks each case as verified or partly verified. Some results come from video only, so they are not yet confirmed from the Sheet.

## Known open issues

- The Claude request timeout (60 s) could not be set on the Anthropic node (v1).
- 429 rate-limit retry behaviour was not tested, because the node cannot be mocked.
- The duplicate check is not atomic. Two identical submissions arriving at the same moment could both pass.
- The Gmail draft path is only partly verified. One draft was created by mistake during testing and was not sent.
- The demo video timestamps had not been checked by the author.

## Files

- `workflows/course-inquiry-auto-triage.json`: sanitized n8n export. Credentials, pinned test data, the production URL, and Slack channel IDs are removed.
- Error Workflow export: not yet in this repo.
- Test evidence (screenshots and recordings): on Google Drive, to be added after review.

## Setup

1. Import the workflow JSON into n8n.
2. Set each credential by name (Header Auth, Google Sheets, Slack, Gmail, Anthropic).
3. Create the sheets `Runs`, `Hot`, `Courses`, and the Gmail draft, and share them with the Sheets account.
4. Create an error workflow that posts to Slack, and select it in the workflow settings.
5. Activate the workflow and test on the production URL, not the test URL.
