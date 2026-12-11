# Telegram Customer Support Agent Workflow

An AI customer-support agent for a travel company, running on Telegram and built in n8n.

## What it does

- A **Telegram Trigger** receives each customer message.
- An **AI Agent** (Groq Chat Model) answers using a detailed system prompt.
- A **Send a text message** node replies in the same Telegram chat.

## System prompt design

The agent's behaviour is set in a prompt, not in the workflow. The prompt covers:

- **Language:** reply in the language of the customer's latest message. Do not infer it from earlier messages.
- **Business facts:** only the known package list and starting prices. Never invent prices, dates, availability, or refunds.
- **Booking flow:** collect destination, approximate dates, and traveller count, then hand over to a human. Booking is confirmed only after a deposit.
- **Visa rules:** never guess requirements. Ask for the destination and the passport country, give general guidance, and send the customer to the official embassy or portal.
- **Sensitive data:** never ask for passport photos or payment details in Telegram.
- **Escalation:** respond to complaints with empathy, without admitting fault or promising compensation, and hand over to a person.

## Evidence

- Screenshots: to be added after review.
- Screen recording (5 test queries): kept on Google Drive, not in this repo, because of file size.

## Files

- `workflows/telegram-support-bot.json`: sanitized n8n export. Credentials removed, re-select them after import.

## Setup

1. Import the JSON into n8n.
2. Create a Telegram bot with BotFather and add its credential.
3. Add a Groq credential and select the model.
4. Activate the workflow.
