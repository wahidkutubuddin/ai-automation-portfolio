# RAG-Based Email Customer Support Agent

An email support agent for a travel company. It reads incoming Gmail messages, decides whether they are relevant, drafts a reply from a company knowledge base, and waits for human approval before sending anything.

## How it works

1. **Gmail Trigger** picks up a new support email.
2. **Classify Support Email** (OpenAI) decides whether the email is a relevant support request.
3. For relevant emails, the workflow loads the existing conversation memory from Postgres.
4. **RAG retrieval:** a search query is built from the email and matched against the company knowledge base in a Supabase vector store (OpenAI embeddings).
5. **AI Agent** drafts a reply using only the retrieved evidence.
6. The draft is saved to Postgres and sent to a reviewer for approval.
7. Only approved drafts are sent. Each email is claimed once, so it cannot be processed twice.

## Design choices

- **Human approval before sending.** The AI does not send replies on its own.
- **Grounded answers.** The agent works from retrieved company text, not from memory.
- **Duplicate protection.** Claim steps in Postgres prevent the same email from being answered twice.

## Files

- `workflows/trust-holidays-email-support.json`: sanitized n8n export (29 nodes). Credentials removed, so re-select them after import.

## Setup

1. Import the JSON and re-select Gmail, OpenAI, Postgres, and Google Drive credentials.
2. Create a Supabase project with a vector table and load your knowledge-base documents.
3. Create the Postgres tables used for memory, drafts, and claims.
4. Test with the manual trigger before enabling the Gmail trigger.

## Evidence

- `screenshots/01-n8n-workflow.png`: the full RAG email support workflow in n8n (29 nodes).

Redacted: browser URL bar (n8n host and workflow ID).
