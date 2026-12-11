# Automated Customer Data Cleaning (Excel)

An n8n workflow with a small web frontend. A user uploads a messy customer spreadsheet, the workflow cleans it, and the user gets back a clean Excel file and a summary.

## How it works

1. **Frontend upload:** the user sends an `.xlsx` file to the workflow.
2. **Extract Customer Records:** reads the spreadsheet rows.
3. **Clean, Validate and Deduplicate** (Code node):
   - Removes rows where name, email, and phone are all empty.
   - Corrects common Gmail typos in domains (for example `gamil.com` → `gmail.com`).
   - Rejects invalid email addresses and phone numbers that are not 11-digit Bangladeshi mobile numbers starting with `01`.
   - Normalizes names (title case), city names, and dates (several formats, including Excel serial dates). Rows with an invalid date are excluded.
   - Removes duplicates by email or phone, keeping the first record.
   - Counts what was removed, for the summary.
4. **Create Clean Excel File** and **Create Cleaning Summary** write the outputs. The summary is also written as a text file.
5. **Upload to Google Drive:** the clean file, the summary, and the original messy file are uploaded.
6. **Create Download Page** returns download links to the frontend.

## Files

- `workflows/automated-customer-data-cleaning.json`: sanitized n8n export (16 nodes). Google Drive and any other credentials are removed, so re-select them after import.

## Evidence

- `screenshots/01-n8n-workflow-basic.png`: the basic version of the cleaning workflow in n8n.
- `screenshots/02-n8n-workflow-webhook.png`: the webhook version, triggered from the frontend upload.

Redacted: browser URL bars (n8n host and workflow IDs).

## Setup

1. Import the JSON into n8n.
2. Connect a Google Drive OAuth credential to the upload nodes.
3. Activate the workflow and upload a messy `.xlsx` file from the frontend.
