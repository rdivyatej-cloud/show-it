# AI Transparency Statement

As part of the FlyRank Backend AI Engineering Internship, it is important to clearly distinguish between AI used as a development partner and AI integrated directly into the applications as a feature.

## AI as a Development Partner (How it was built)
During the development of these projects, AI assistants (like ChatGPT, GitHub Copilot, or Gemini) were utilized as a collaborative development partner. Specific activities included:
- **Code Generation & Boilerplate:** Scaffolding standard Express servers, React Flow setups, or database seed scripts.
- **Debugging & Troubleshooting:** Quickly identifying the source of syntax errors or logic bugs.
- **Architecture Discussion:** Bouncing ideas off the AI regarding idempotency patterns and webhook security.
- **Documentation:** Assisting in drafting clear README structures and API documentation.
- **Testing Ideas:** Generating unit test scenarios and edge cases.

**Review Process:** The generated code was not blindly accepted. All logic, especially concerning quotas, idempotency, and routing, was reviewed, adapted to the specific project constraints, and tested before being committed.

## AI Integrated into the Projects (What was built)
Several projects feature AI integrations as core components of the product:
- **AI Support Ticket Classifier (AI API):** Uses the Gemini API directly to read support tickets and output strictly structured JSON categorizing the ticket.
- **FlowAI (AI Decision Workflow):** Uses the OpenAI SDK (`gpt-4o-mini`) to evaluate user inputs against specific prompts at each visual node, determining whether the workflow proceeds down the YES or NO path.

These integrations were explicitly programmed, incorporating strict prompt engineering, temperature controls, schema validation (Zod), and robust retry mechanisms to ensure the AI behaves deterministically within the backend.
