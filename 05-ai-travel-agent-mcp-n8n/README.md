# AI Travel Agent using MCP (n8n)

An AI travel assistant in n8n that takes questions through Telegram and returns personalized travel recommendations. It uses an MCP server to fetch current data instead of relying on the model's built-in knowledge.

## Why MCP

A language model cannot reliably provide current weather or up-to-date place listings. The AI Agent connects to an MCP Travel Data Server and chooses the right tool for each request.

## MCP tools

| Tool | Data source | What it returns |
|---|---|---|
| `resolve_destination` | OpenStreetMap Nominatim | Formatted location, latitude, longitude |
| `get_weather_forecast` | Open-Meteo | Forecast dates, conditions, temperatures, rain chance, wind |
| `search_travel_places` | Google Places | Hotels, restaurants, attractions, activities, addresses, map links |

For a full trip request the agent resolves the destination, then fetches the forecast, then searches for places. For a narrow question (for example, packing) it calls only the tools it needs.

## Memory and model

- **Model:** Google Gemini 3.5 Flash-Lite, chosen because it supports function calling. Automatic retries are enabled.
- **Memory:** a Simple Memory node keeps context separately for each Telegram chat, so stated budget and preferences affect later answers.

## Problems solved during development

- Overpass gave timeouts and incomplete results, so place search moved to Google Places.
- A public ngrok route broke SSE connections, so the MCP Client was pointed at n8n's internal endpoint.
- Groq had tool-validation and rate-limit errors, and Gemini 3.6 Flash was briefly overloaded. The final model was Gemini 3.5 Flash-Lite with retries.
- Telegram parsing errors were prevented by enforcing plain-text output.

## Limitations

Hotel results are suggestions, not confirmed prices or availability. The assistant does not claim that anything has been booked.

## Evidence

- Telegram test screenshots (for example, search results and bonus memory): to be added after review.

## Files

- Workflow export: to be added.
