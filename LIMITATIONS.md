# Project Limitations

This document explicitly outlines the known limitations of the projects submitted in this portfolio. These limitations are intentional, balancing the scope of an internship capstone against the requirements of a production-scale SaaS.

## 1. Stripe Test Mode
**What it is:** The Capstone billing engine is hardcoded to interact only with Stripe's Test Mode environment.
**Why it matters:** It cannot process real credit card information or issue real invoices.
**Next steps:** Swapping the API keys to live keys and adding SSL/TLS encryption would be necessary for a real production deployment.

## 2. Simulated AI Token Generation
**What it is:** In the Capstone usage metering engine, AI token generation (input, output, reasoning tokens) is simulated within the backend logic, rather than acting as a true proxy that measures real OpenAI/Gemini responses.
**Why it matters:** The billing logic works perfectly, but the source of the token count is mocked.
**Next steps:** I would implement a reverse proxy or use an SDK middleware to actively intercept and count tokens from a real LLM stream before passing them to the client.

## 3. In-Memory State for Background Jobs
**What it is:** The First Background Job project stores report statuses (`pending`, `done`) in-memory within a basic JavaScript object/array.
**Why it matters:** If the server crashes or restarts, all pending and completed report records are lost.
**Next steps:** Integrate a persistent datastore (such as PostgreSQL or Redis) to store the job states, which would make the architecture resilient to server restarts.

## 4. Polling vs. WebSockets
**What it is:** In projects like FlowAI and the Background Job, the client actively polls the server (e.g., every 2 seconds) to check if a task is complete.
**Why it matters:** Polling is resource-intensive and adds latency compared to a push-based model.
**Next steps:** Refactor the frontend and backend to use WebSockets or Server-Sent Events (SSE) so the server can push updates exactly when a job finishes.

## 5. Scope of Projects
**What it is:** The internship projects are designed as focused, isolated demonstrations of specific backend mechanics (e.g., building *just* a classifier endpoint, or *just* a webhook receiver).
**Why it matters:** They lack the extensive user authentication, logging, monitoring (e.g., Datadog), and CI/CD pipelines expected in a fully mature production SaaS.
**Next steps:** Integrating these microservices into a unified monorepo or deploying them via Kubernetes with proper API gateways and OAuth2 authentication.
