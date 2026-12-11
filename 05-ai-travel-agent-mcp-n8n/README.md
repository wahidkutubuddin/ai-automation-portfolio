# AI Travel Agent using MCP (n8n)

A travel assistant that takes questions through Telegram and returns personalized recommendations. An AI Agent calls an MCP server for current weather and place data, instead of relying on the model's built-in knowledge.

## Architecture

The project has five n8n workflows.

| # | Workflow | Role |
|---|---|---|
| 1 | AI Travel Assistant – Telegram | Main workflow: Telegram trigger → AI Agent (Gemini) → reply |
| 2 | MCP Travel Data Server | MCP server exposing three tools to the agent |
| 3 | Tool – Search Travel Places | Google Places text search (hotels, restaurants, attractions) |
| 4 | Tool – Get Weather Forecast | Open-Meteo 16-day daily forecast |
| 5 | Tool – Resolve Destination | OpenStreetMap Nominatim geocoding |

The main workflow connects to workflow 2 as an MCP client. Workflow 2 calls workflows 3–5 as sub-workflows.

## MCP tools

| Tool | Data source | Returns |
|---|---|---|
| `resolve_destination` | OpenStreetMap Nominatim | Formatted location, latitude, longitude |
| `get_weather_forecast` | Open-Meteo | Daily forecast for up to 16 days |
| `search_travel_places` | Google Places | Hotels, restaurants, attractions, addresses, Maps links |

For a full trip request the agent resolves the destination, then fetches the forecast, then searches for places. For a narrow question (for example, packing) it calls only what it needs.

The agent asks for missing essentials (destination, dates, duration, budget) before it researches. It does not call the tools during the questions.

## Memory and model

- **Model:** Google Gemini 3.5 Flash-Lite, chosen because it supports function calling.
- **Memory:** Simple Memory, separate for each Telegram chat, so stated budget and preferences shape later answers.

## Problems solved during development

- Overpass gave timeouts and incomplete results, so place search moved to Google Places.
- A public ngrok route broke SSE connections, so the MCP client points to n8n's internal endpoint.
- Groq returned tool-validation and rate-limit errors, and Gemini 3.6 Flash was briefly overloaded. The final model is Gemini 3.5 Flash-Lite with automatic retries.
- Telegram parsing errors were prevented by enforcing plain-text output.

## Limitations

Hotel results are suggestions, not confirmed prices or availability. The assistant does not claim that anything has been booked. Weather is limited to the forecast window Open-Meteo returns.

## Files

- `workflows/1-ai-travel-assistant-telegram.json`
- `workflows/2-mcp-travel-data-server.json`
- `workflows/tools/3-tool-search-travel-places.json`
- `workflows/tools/4-tool-get-weather-forecast.json`
- `workflows/tools/5-tool-resolve-destination.json`
- `bonus/README.md`: full bonus write-up (AI Agent Tara, bilingual web app, demo script, limitations).
- `bonus/ai-travel-assistant-web-app.json`: the web version of the assistant, triggered by a webhook ("Receive Web Travel Request") instead of Telegram.

All exports are sanitized: instance IDs, webhook IDs, and credential values are removed. Re-select the credentials after import (Telegram, Google Gemini, Google Places API key header, and Simple Memory where needed).

## Evidence

- `screenshots/01-travel-places-search-success.png`: Tool – Search Travel Places, successful execution.
- `screenshots/02-bonus-memory-applied.png`: Telegram bot applying stored preferences (budget, transport, dietary) in a later answer.
- `bonus/screenshots/01-web-app-workflow.png`: the bonus web app workflow in n8n.

Redacted: browser URL bars (ngrok host and workflow IDs), and the Telegram contact list.

## Setup

1. Import all five workflows. Import the tool workflows first, so the MCP server can link to them.
2. Set the Google Places API key header credential on workflow 3, and the Gemini credential on workflow 1.
3. Create a Telegram bot with BotFather and add its credential to workflow 1.
4. Activate all five workflows and send a message to the bot.
