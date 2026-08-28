# AI Support Ticket Classifier API

## Purpose
Integrate an LLM into a backend service predictably and safely, ensuring the application can trust the AI's output format.

## What I Built
An API endpoint (`POST /api/classify`) that receives a support ticket message and uses the Gemini API to categorize the ticket, estimate its priority, and provide a confidence score.

## Key Features
- Automated classification of support tickets into strict categories.
- Gemini API integration.
- Strict schema validation using Zod for both input and LLM output.
- Configured with a 5-second timeout via `AbortController`.
- Configured with a 3-attempt exponential backoff retry policy.

## Technology
- Node.js
- Gemini API
- Zod

## Engineering Concepts
- Prompt engineering for structured JSON output
- Schema validation boundary testing
- Resilient API design (timeouts and retries)
- Controlled error handling (preventing internal stack traces from leaking)

## Testing / Evaluation
- 12 automated test cases covering valid outputs, input validation, invalid AI JSON, schema failures, timeouts, and transient HTTP errors.

## Limitations
- The project is intentionally scoped to a single endpoint as an isolated proof of concept rather than a full support desk application.

## Repository
[ai-api](https://github.com/rdivyatej-cloud/ai-api)
