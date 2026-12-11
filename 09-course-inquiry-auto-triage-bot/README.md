# Course Inquiry Auto-Triage Bot (n8n + Claude)

An n8n workflow that reads course inquiries from a webhook, asks Claude to classify and score each one, and routes it to sales, support, or the spam log. Built for an education company that receives inquiries in Bangla, English, and Banglish.

## Workflow

1. **Webhook (POST)** receives `name`, `phone`, `email`, `course_interest`, and `message`. Requests must carry an `X-Course-Token` header.
2. **Validation:** a missing phone or message returns HTTP 400 with `invalid_input`, and the request is logged.
3. **Duplicate check:** a hash of the normalized phone, course, and message is compared within a 24-hour window. A repeat is logged and returns HTTP 200 `duplicate`, with no Claude, Gmail, or Slack call.
4. **PII masking:** phone numbers and emails are replaced with `[PHONE]` and `[EMAIL]` before anything is sent to Claude or written to the log.
5. **Claude call** returns strict JSON with `intent`, `lead_score` (1–10), `language`, `summary`, `suggested_reply` (Bangla, 80 words or fewer), and `needs_human`.
6. **Output validation:** the JSON is checked for six keys, allowed values, Bangla script, and the word limit. One retry is allowed. If the second attempt also fails, the run is logged as `ai_fallback` and returns HTTP 202 `manual_review`.
7. **Routing:**
   - Score 7 or higher: Slack alert in `#sales-hot-leads` and a row in the Hot tab
   - Score 4–6: logged, and a Gmail draft is created (drafts are never sent automatically)
   - Complaint or `needs_human`: Slack alert in `#support-escalation`
   - Spam: logged only
8. **Logging:** each run writes its timestamp, execution ID, input, Claude output, route, reason, token counts, and estimated cost to the `Runs` sheet.
9. **Error Workflow:** a separate workflow posts a Slack alert when a node fails.

## Configuration

Thresholds and rates sit in a `Triage Config` node, not spread through the workflow:

| Key | Value | Meaning |
|---|---|---|
| `hot_min` | 7 | Score at or above this is a hot lead |
| `medium_min` | 4 | Score at or above this (below `hot_min`) is medium |
| `duplicate_window_hours` | 24 | Duplicate detection window |
| `rate_threshold_tokens` | 100000 | Input size above which the higher price tier applies |

Credentials are stored in n8n's credential manager: a Header Auth credential for the webhook token, and Google Sheets, Slack, Gmail, and Anthropic credentials for the other nodes.

## Design notes

- **Temperature was removed.** The model rejected the parameter (HTTP 400: temperature is deprecated for this model).
- **`max_tokens` is 1200**, raised from 600. A long complaint in testing still reached the limit, so this is not a complete fix.
- **Phone masking** keeps personal data out of the model call and the log.
- **Cost example:** a live clean-Bangla run used 1,074 input and 1,130 output tokens, about $0.00067 at the low-tier rates in the config.

## Testing

The brief asks for at least 10 test cases. The test table (Google Drive, `Final_Test_Table_v3`) lists the following, with results marked as verified or partly verified:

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

## Known open issues

- The Claude request timeout (60 s) could not be set on the Anthropic node (v1).
- 429 rate-limit retry behaviour was not tested, because the node cannot be mocked.
- The duplicate check is not atomic. Two identical submissions arriving at the same moment could both pass.
- The Gmail draft path was not fully verified. One draft was created by mistake during testing and was not sent.
- Demo video timestamps had not been checked by the author.

## Files

- Workflow exports (`Main_Workflow_cleaned.json`, `Error_Workflow.json`): to be added to this folder with credentials removed.
- Test evidence (screenshots and recordings): kept on Google Drive; to be added after review.

## Setup

1. Import `Error_Workflow.json` first and configure its Slack node.
2. Import `Main_Workflow_cleaned.json` and set each credential by name.
3. In the main workflow settings, select the error workflow.
4. Share the course log sheet with the Sheets credential account, with edit access.
5. Activate the workflow and test on the production URL, not the test URL.
