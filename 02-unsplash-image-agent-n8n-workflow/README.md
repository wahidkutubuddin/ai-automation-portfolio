# Unsplash Image Agent (n8n Workflow)

A small n8n API that searches Unsplash for images and returns the results as JSON.

## How it works

1. **Webhook** receives a request with a search query.
2. **Edit Fields** maps the query into the Unsplash search parameter.
3. **Unsplash HTTP Request** calls the Unsplash search endpoint.
4. **Respond to Webhook** returns the results to the caller.

## Evidence

- Workflow screenshot and test results: to be added after review.
- Demo recordings (backend and frontend): kept on Google Drive, not in this repo, because of file size.

## Files

- `workflows/unsplash-image-agent.json`: sanitized n8n export. The Unsplash credential has been removed, so set your own key after import.

## Setup

1. Import the JSON into n8n.
2. Create an Unsplash API credential and attach it to the HTTP Request node.
3. Activate the workflow and send a POST request to the webhook with a search term.
