# Final Capstone — Usage Metering & Billing Engine

**Repository:** [https://github.com/rdivyatej-cloud/flyrank-capstone-metering-billing](https://github.com/rdivyatej-cloud/flyrank-capstone-metering-billing)

## Problem
SaaS platforms and AI wrappers need to track user usage and enforce quota limits based on their subscription plans to avoid uncontrolled costs.

## Architecture
The backend engine tracks billable actions (such as API calls and generated AI tokens). It intercepts generation requests to verify if the tenant's usage falls within their active quota limit before proceeding. Webhooks from Stripe are received, verified, deduplicated, and processed to seamlessly upgrade users when they subscribe to new plans. 

## Key Features
- **Usage Metering:** Records individual billable events.
- **Quota Enforcement:** Blocks requests (402/429) if the tenant exceeds their usage limit.
- **Cost Calculation:** Accumulates costs based on differing rates (e.g., input vs. output vs. reasoning tokens).
- **Stripe Integration (Test Mode):** Handles test Stripe checkouts and webhooks.
- **Idempotency & Replay Deduplication:** Ignores duplicate webhook events to prevent double upgrades.
- **Docker Setup:** Includes a `docker-compose` environment for the database.

## Database
Uses PostgreSQL (via Docker) to store `usage_events` and tenant/subscription information.

## Testing & Evidence
Testing includes:
- Emitting billable events via `POST /generate` and seeing limits accurately decrease.
- Hitting the quota limit correctly returning 402/429 errors.
- Viewing usage rollups dynamically calculated via `GET /usage`.
- Deduplicating forged/replayed Stripe webhooks.

## Limitations
- **Stripe Test Mode:** The integration operates entirely in Stripe Test Mode. Real card information is not processed.
- **Simulated AI Generation:** The AI token generation is simulated and does not invoke a real AI model for the billing path.

## Future Improvements
- Implement a real AI inference proxy to actively measure real token usage rather than simulating the tokens.
- Add caching (e.g., Redis) for the quota checks to reduce database load on high-throughput endpoints.

## 10x Capstone Evidence
*(If applicable, please view the evidence folder for the Smart Expense Tracker dashboard screenshot. This screenshot is evidence from the 10x Capstone project and is NOT a screenshot of the metering and billing backend implementation.)*
