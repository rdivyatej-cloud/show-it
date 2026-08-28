# First Background Job

## Purpose
Demonstrate how to build and operate a backend service with background jobs, separating fast API responses from slow backend processing.

## What I Built
A Node.js and Express backend service integrated with Inngest to handle background jobs. It accepts report generation requests, returns an immediate HTTP 202 response, and processes the heavy lifting asynchronously.

## Key Features
- Immediate HTTP 202 Accepted response for incoming tasks
- Asynchronous report generation using Inngest events (`report/requested`)
- Polling endpoints for checking task state (`pending`, `done`)
- Automatic retries for transient failures
- Cron-based heartbeat logging
- Idempotency logic to prevent redundant processing

## Technology
- Node.js
- Express
- Inngest

## Engineering Concepts
- Background processing and asynchronous request handling
- Durable execution with step-level state
- Concurrency limits to protect resources
- Idempotency

## Testing / Evaluation
- Tested failure scenarios: simulated error throwing triggers automatic retries (up to 2 times).
- Tested malformed input: Missing topics immediately return HTTP 400 without triggering retries.
- Tested concurrent requests: Configured with `concurrency: 2` to throttle simultaneous background executions.

## Limitations
- State is managed in-memory rather than persisted to a real database (e.g., PostgreSQL/Redis), meaning report data is lost on server restart.

## Repository
[first-background-job](https://github.com/rdivyatej-cloud/first-background-job)

## Demo / Evidence
Evidence can be found in the main README and the final repository evidence folder, containing the Inngest dashboard screenshots showing successful executions, retries, and cron triggers.
