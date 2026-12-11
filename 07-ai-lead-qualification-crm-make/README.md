# AI-Powered Lead Qualification & CRM Automation with Make.com

A Make.com scenario that captures training inquiries from Google Forms, scores each lead with AI, and sorts it into a Google Sheets CRM.

## Workflow

1. A Google Forms submission (name, email, company, job title, budget, message) is saved as a new row in the **All Leads** sheet.
2. An AI module returns a summary, intent, a lead score from 1 to 10, a score reason, a recommended next action, and an analysis status.
3. The scenario updates the same row with the AI results.
4. A Router sends the lead to one of three branches:

| Category | Score | Action |
|---|---|---|
| High | 8–10 | Internal Gmail notification with lead details and recommendations |
| Medium | 5–7 | Lead updated in All Leads as Medium |
| Low | 1–4 | Lead also stored in a separate Low Quality Lead Archive tab |

Every lead stays in All Leads, whatever its category.

## Error handling

If the AI module fails, the row is updated as **Manual Review** with `ai_error`, and an internal notification is sent with the original inquiry and error details. The route then skips, so the failure does not stop later submissions.

## Testing

- Normal run: three submissions, one per route (High, Medium, Low).
- Controlled failure: in a cloned scenario, one deliberately failing submission was logged as Manual Review and the notification was received. A valid submission in the same run scored 5 (Medium).
- This tested handling of an AI module failure. It did not simulate a provider outage.

## Limitations

The error route depends on Google Sheets and Gmail working. Failed AI analysis is not retried automatically; the saved row and notification support manual follow-up.

## Evidence

- Make.com scenario and sheet screenshots: to be added after review.
- Scenario blueprint export: to be added.
