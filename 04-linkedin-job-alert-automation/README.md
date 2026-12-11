# LinkedIn Job Alert Automation

A recruiter-friendly job-monitoring system built with n8n, Apify, Google Sheets, Groq, and a browser-based frontend.

The system searches for recent LinkedIn job listings, saves only newly discovered jobs, and generates a short summary of visible hiring patterns. Recruiters can start an on-demand search from the frontend, while an optional schedule runs configured searches automatically.

## How it works

1. A recruiter enters a job title, location, and job limit in the frontend and starts a search.
2. The frontend sends the search as a JSON request to an n8n production webhook.
3. n8n starts the LinkedIn Jobs Scraper on Apify and waits until the run finishes.
4. The dataset is retrieved and standardized (title, company, location, posting time, job URL, company URL, search date, run ID).
5. Existing Job URLs are read from Google Sheets. Only new jobs are appended to the `Jobs` sheet.
6. A Groq-backed AI Agent summarizes common employers, locations, and hiring patterns.
7. The run is recorded in a `Run Summary` sheet and the result is returned to the frontend.

**Scheduled searches:** a Schedule Trigger runs Sunday to Thursday at 08:00 (Asia/Dhaka). It reads the job title, location, limit, and an active flag from a `Search Configuration` sheet, so searches can change without editing the workflow.

## Google Sheets structure

| Sheet | Purpose |
|---|---|
| `Jobs` | One row per new job: title, company, location, posted time, job URL, company URL, search date, run ID |
| `Run Summary` | One row per run: date, run ID, search criteria, jobs retrieved, new jobs saved, duplicates skipped, AI summary |
| `Search Configuration` | Scheduled search settings and the active flag |

## Error handling

Successful, still-processing, and failed Apify statuses are handled separately. Processing returns to a Wait node, and failure follows a controlled error route. The frontend shows an error message and a retry option.

## Evidence

- Frontend and n8n screenshots: to be added after review.
- Live frontend: https://linkedinjobalert.bolt.host

## Setup

1. Import the workflow into n8n. (Export file not yet added to this repo.)
2. Create a Header Auth credential for Apify (`Authorization: Bearer <your token>`) and attach it to the three Apify HTTP Request nodes.
3. Connect a Google Sheets OAuth credential and create the three sheets above.
4. Connect a Groq credential and select `openai/gpt-oss-120b` for the AI Agent.
5. Set the workflow timezone to `Asia/Dhaka`.

Never put an API token in a URL, screenshot, or exported file.
