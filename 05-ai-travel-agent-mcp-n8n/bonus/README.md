# AI Agent Tara - Bilingual AI Travel Assistant

AI Agent Tara is a bilingual travel-planning assistant built for **Trust Holidays Tours & Travels**. It combines a responsive web chat interface with an n8n AI workflow, conversation memory, and Model Context Protocol (MCP) tools to produce personalized domestic and international travel recommendations in Bangla and English.

The project demonstrates how an AI agent can collect travel requirements naturally, retrieve current external information through tools, remember user preferences, and return a structured travel plan without relying only on the model's built-in knowledge.

## Key Features

- Bangla and English chat interface
- Natural travel-requirement collection
- Domestic and international trip planning
- Current weather retrieval when dates are within the forecast range
- Hotel, restaurant, and attraction suggestions
- Personalized itineraries, packing advice, and travel considerations
- Conversation memory for budget, accommodation, food, transport, and activity preferences
- Automatic response-language selection based on the current user message
- Privacy guidance and transparent information limitations
- Responsive web interface for desktop and mobile
- Telegram-based assistant workflow retained as an additional channel

## Technology Stack

| Component | Technology |
|---|---|
| Web frontend | Lovable, React, TypeScript |
| Workflow automation | n8n 2.38.7 (self-hosted) |
| AI model | Google Gemini 3.5 Flash-Lite |
| Agent integration | n8n AI Agent and MCP Client Tool |
| Conversation memory | n8n Simple Memory |
| Destination resolution | OpenStreetMap Nominatim |
| Weather data | Open-Meteo |
| Travel-place search | Google Places API |
| Additional channel | Telegram Bot |

## Architecture

```text
User
  |
  v
Lovable Web App / Telegram
  |
  v
n8n Webhook or Telegram Trigger
  |
  v
Prepare and Validate Travel Request
  |
  v
AI Agent Tara
  |-- Gemini 3.5 Flash-Lite
  |-- Conversation Memory
  `-- MCP Travel Data Tools
        |-- resolve_destination
        |-- get_weather_forecast
        `-- search_travel_places
  |
  v
Structured Travel Recommendation
  |
  v
Web Response / Telegram Message
```

## MCP Server and Tools

The **MCP Travel Data Server** exposes three tools to AI Agent Tara.

### `resolve_destination`

Converts a destination name into a resolved location, latitude, longitude, and address information using OpenStreetMap Nominatim.

### `get_weather_forecast`

Uses the resolved coordinates to retrieve an available weather forecast from Open-Meteo. Live forecasts are limited to the provider's available forecast window, approximately 16 days in this implementation.

### `search_travel_places`

Uses Google Places Text Search to find relevant hotels, restaurants, and attractions. Results are listings and suggestions; they do not confirm current prices, room availability, quality, or booking status.

For a complete travel request, the tools normally run sequentially:

```text
resolve_destination
  -> get_weather_forecast
  -> search_travel_places
```

The agent does not call MCP tools for greetings, preference updates, memory questions, clarification questions, or unrelated requests.

## Personalization and Memory

Users can state preferences naturally during a conversation. They do not need to use a command such as "remember this."

Supported preferences include:

- Budget: budget, mid-range, or luxury
- Accommodation: hotel, resort, hostel, or guesthouse
- Transportation: bus, train, car, or flight
- Dietary needs: halal, vegetarian, or another explicit preference
- Activities: nature, adventure, relaxation, sightseeing, or shopping

The same session ID is reused throughout a conversation so the agent can apply relevant preferences to later requests, including when the conversation switches between Bangla and English.

## Travel Recommendation Output

When relevant information is available, a complete response can contain:

1. Trip overview
2. Recommended travel dates
3. Weather conditions
4. Day-by-day itinerary
5. Hotel suggestions
6. Places to visit
7. Restaurant suggestions
8. Transportation considerations
9. Estimated travel considerations
10. Packing recommendations
11. Other useful travel tips
12. Sources and limitations

## Webhook Contract

The web application sends a `POST` request to the published n8n webhook.

Example request:

```json
{
  "message": "Plan a 3-day trip to Cox's Bazar for two adults.",
  "sessionId": "unique-browser-session-id",
  "userName": "Web Visitor",
  "language": "en"
}
```

Example response:

```json
{
  "success": true,
  "response": "Personalized travel recommendation...",
  "sessionId": "web:unique-browser-session-id"
}
```

Do not commit the real webhook URL, API keys, bot tokens, OAuth credentials, or other secrets to a public repository.

## n8n Workflows

The solution uses the following workflows:

- `AI Travel Assistant - Web App`
- `AI Travel Assistant - Telegram`
- `MCP Travel Data Server`
- `Tool - Resolve Destination`
- `Tool - Get Weather Forecast`
- `Tool - Search Travel Places`

Export workflow JSON files from n8n before submission or deployment. Review every export and remove credentials or environment-specific URLs before publishing it publicly.

## Setup Overview

1. Import the workflow JSON files into n8n.
2. Configure the Google Gemini credential.
3. Configure the Google Places API request securely.
4. Configure Telegram credentials if the Telegram channel is required.
5. Publish the three tool workflows.
6. Publish the MCP Travel Data Server using the supported transport.
7. Connect the MCP Client Tool to the server and enable the three tools.
8. Publish the Web App workflow and copy its production webhook URL.
9. Configure the Lovable frontend to call that webhook.
10. Test the complete flow before recording or demonstrating it.

## Demonstration Test

Use one continuous session so Memory can be demonstrated naturally.

### 1. Domestic request in Bangla

```text
আমি ও আমার স্ত্রী আগামীকাল থেকে তিন দিনের জন্য কক্সবাজার যেতে চাই। আমরা মধ্যম বাজেটের হোটেল, হালাল খাবার, প্রকৃতি ও দর্শনীয় স্থান পছন্দ করি। বাংলাদেশের মধ্যে বাসে ভ্রমণ করতে স্বাচ্ছন্দ্যবোধ করি। আমাদের জন্য একটি সুন্দর পরিকল্পনা তৈরি করুন।
```

### 2. International request in English

```text
Thank you. We are also considering a 4-day trip to Dubai, UAE, for two adults starting next week. Please prepare a suitable international travel plan for us. We normally prefer flights for international travel.
```

The second response should be in English and should reuse relevant preferences from the earlier Bangla request.

### 3. Memory verification

```text
Which of my preferences did you use while preparing the Dubai plan?
```

During the demonstration, verify the corresponding n8n executions and MCP tool calls.

Recommended recording name:

```text
Module-5-Bonus-AI-Agent-Tara-Bilingual-Web-MCP-Memory-Demo.mp4
```

## Reliability Measures

- Requirement collection before expensive tool calls
- Sequential tool use where outputs depend on earlier tools
- Duplicate-submit prevention in the frontend
- A 120-second frontend timeout
- Manual retry instead of automatic duplicate POST requests
- Persistent browser session ID
- User-friendly error messages
- Plain-text, safely rendered responses
- Explicit disclosure when external information is missing

## Privacy and Responsible Use

Users should not submit passport numbers, national IDs, complete payment-card details, passwords, OTP codes, banking credentials, or other sensitive authentication information through the chat.

AI Agent Tara does not independently confirm bookings, payments, hotel rooms, tickets, or visa approvals. A human or verified booking system should handle final reservations and payments.

## Current Limitations

- Weather forecasts are available only within the provider's supported forecast window.
- Google Places results do not confirm prices, ratings, halal certification, or availability.
- The current version has no dedicated live currency-exchange tool.
- The current version has no verified visa-information tool.
- The callback form is a demonstration placeholder unless connected to a real workflow.
- The self-hosted n8n instance and its public tunnel must remain available for the web app to respond.
- External AI and travel-data services may occasionally return rate-limit, timeout, or availability errors.

Users must verify prices, availability, visa rules, exchange rates, schedules, and other essential travel information with the relevant provider or official authority before booking.

## Future Improvements

- Verified currency-exchange and visa-information tools
- Functional callback workflow with human-agent notification
- Human handoff and booking-request tracking
- Bangla and English voice interaction
- Knowledge-base integration for company packages and policies
- Persistent database-backed user profiles
- Monitoring, analytics, and provider fallback logic
- Stable production hosting without a temporary tunnel dependency

## Project Status

The bilingual web application, Telegram workflow, MCP travel tools, and conversation-memory demonstration have been successfully tested. Booking, payment, callback submission, live currency verification, and live visa verification are outside the current implementation.

