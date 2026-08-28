# Internship Retrospective

When I began the FlyRank Backend AI Engineering internship, I set out to learn how real-world AI applications bridge the gap between simple API calls and robust, scalable backend infrastructure. My initial understanding of backend development was mostly limited to building basic CRUD applications. I wanted to understand how platforms manage long-running tasks, enforce billing constraints, and integrate AI in a way that doesn’t break when the model inevitably hallucinates or times out.

Over the course of the internship, my perspective shifted entirely. I realized that the hardest part of building AI features isn't making the LLM call—it's everything that wraps around it. The most significant engineering challenge I faced wasn't writing the prompt, but handling the unpredictable nature of external services. For instance, in the AI API project, I learned the critical importance of defensive programming: implementing strict timeouts and forcing the Gemini API to adhere to a rigid Zod schema. If the AI returned malformed JSON, my API had to gracefully reject it and retry, rather than allowing the internal error to crash the server or leak stack traces to the user.

Building the PDF Generator and FlowAI projects further emphasized the need for separating concerns. Rendering a PDF with Playwright or waiting for a multi-node AI decision tree to traverse is simply too slow for a synchronous HTTP request. Implementing Inngest in my First Background Job completely changed how I design systems. Returning an immediate 202 Accepted response while offloading the heavy lifting taught me the value of durable execution and idempotency—principles that became the foundation of my final Capstone.

Three transferable lessons I will take away from this experience are:
1. **Idempotency is non-negotiable:** Whether handling Stripe webhooks in the Capstone or preventing redundant PDF generations, ensuring that a process can safely be repeated without unintended side effects is a cornerstone of reliable systems.
2. **Fail gracefully and retry:** Network requests will fail. AI APIs will time out. Building in exponential backoff and retry mechanisms, as I did in the AI classifier and background jobs, transforms a fragile app into a resilient one.
3. **Validate everything at the boundary:** Trusting external input—whether from a user or an LLM—is a recipe for disaster. Using tools like Zod to strictly validate data at the application boundary is essential for stability.

AI significantly changed my workflow during this internship. Rather than spending hours hunting down obscure syntax errors or boilerplate setup, I used AI as a collaborative development partner to brainstorm architecture and quickly prototype. It allowed me to focus my cognitive energy on the high-level system design—like how to securely deduplicate webhook replays—rather than the low-level implementation details.

If I were to continue building on this foundation, my next step would be to unify these micro-projects into a single cohesive SaaS application. I would take the visual node builder from FlowAI, power its background execution with Inngest, and wrap it entirely in the Capstone's metering and billing engine.

Ultimately, I now approach software differently. I no longer just think about the "happy path" where a request succeeds instantly. I design systems anticipating failure, delays, and duplicates, building infrastructure that is asynchronous, idempotent, and resilient by default.
