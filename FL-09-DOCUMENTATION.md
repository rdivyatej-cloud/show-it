# FL-09 Final Documentation

## What the project does
The FlyRank final submission represents the culmination of the Backend AI Engineering track. It unites fundamental API creation, generative AI integration (OpenAI, Gemini), background jobs, workflow building, and a complete usage metering and billing engine. Together, these systems model the core backend infrastructure required for modern AI-wrapper SaaS platforms.

## Who it is for
This project portfolio is aimed at engineering managers, reviewers, and employers assessing backend capability and AI engineering fluency.

## Setup
Each project is designed to run locally. For specific instructions, refer to the individual repository README files. In general:
1. `npm install`
2. Create `.env` files with necessary keys (e.g., OpenAI, Gemini, Stripe).
3. Start databases using `docker compose up -d` where applicable.
4. Run `npm run dev` or `npm start`.
5. For background jobs, run the Inngest local dev server.

## Usage
- The **AI API** categorizes support requests.
- The **PDF Generator** converts relational data to reports.
- **FlowAI** visually tests branching logic.
- The **Background Job** simulates offloaded complex tasks.
- The **Capstone** enforces billing limits.

## Architecture

```text
Client Applications
       |
       v
+-----------------------------+
|    API Gateway / Routers    |
+-----------------------------+
       |
       +--> Usage Metering (Capstone) -> [PostgreSQL]
       |
       +--> LLM Services (AI API) -> [Gemini API]
       |
       +--> Event Queue (Inngest) -> Background Jobs / Workflow Traversal
       |
       +--> Report Generation -> SQLite -> Playwright
```

## V2 Evaluation
Evaluation evidence should be added from the actual V2 evaluation. 
*(Note: Concrete iteration and improvements occurred throughout the internship based on real feedback, particularly moving from synchronous fragile processing to robust background jobs and incorporating strong Zod validation.)*

## Limitations
See [LIMITATIONS.md](LIMITATIONS.md) for detailed limitations, including the use of simulated AI endpoints in the billing capstone and test-mode Stripe keys.

## AI Transparency
See [AI-TRANSPARENCY.md](AI-TRANSPARENCY.md) for a full disclosure on how AI was utilized both internally in the products and externally as a development aid.

## Demo
Please refer to the final recorded 3–5 minute live demonstration video. 
**Demo Script:** [DEMO-SCRIPT.md](DEMO-SCRIPT.md)
