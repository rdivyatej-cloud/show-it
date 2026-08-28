# 3–5 Minute Demo Script

## 0:00–0:30 Introduction
- **Action:** Open camera, smile.
- **Script:** "Hi, my name is Divyatej. I am a Backend AI Engineering Intern at FlyRank. Today I'm going to walk you through my final capstone project, which is a Usage Metering and Billing Engine for AI applications, along with some of the key backend systems I've built."

## 0:30–1:30 Live project demonstration
- **Action:** Share screen. Open Postman or curl, and the database view or terminal.
- **Script:** "Here is the metering engine in action. I'm simulating a user making an AI generation request. Notice how the request succeeds, and when we hit the `/usage` endpoint, it accurately reflects the cost and tokens used. Let me fire a few more requests. Once the user's plan limit is reached, you can see the API correctly blocks the request with a 429 limit exceeded error. This protects the business from runaway AI costs."

## 1:30–2:15 Explain one design decision
- **Action:** Show the code where Stripe webhooks are handled or idempotency is checked.
- **Script:** "One critical design decision was handling idempotency and deduplication for Stripe webhooks. Since webhooks can be delivered multiple times for the same event, blindly processing them could accidentally provision duplicate credits. I implemented a deduplication check using the Stripe event ID against our database to ensure each event is processed exactly once."

## 2:15–3:00 Show another technical feature
- **Action:** Bring up the code or Inngest dashboard for the Background Jobs project or FlowAI.
- **Script:** "Another important technical feature from earlier in the internship is durable background execution. In this project, instead of making the user wait for a slow process like a PDF generation or a complex AI workflow, we return an immediate 202 Accepted response. The heavy lifting is handled by Inngest. If a transient error occurs—like an API rate limit—the step automatically retries without crashing the server."

## 3:00–3:45 Explain one limitation honestly
- **Action:** Switch to the capstone README or code showing the mock AI response.
- **Script:** "To be completely transparent about the limitations of this capstone: the AI token generation is currently simulated for the billing path. We aren't actually calling OpenAI and streaming real tokens through a proxy. Additionally, the Stripe integration strictly uses Test Mode. If I were to take this to production, I'd integrate a real streaming proxy and implement Redis caching for the quota checks to handle higher load."

## 3:45–4:15 Explain AI involvement
- **Action:** Show the AI API schema or Zod validation code.
- **Script:** "In terms of AI usage, I integrated the Gemini API with strict Zod validation so the application can safely rely on the AI's output. Throughout the internship, I also used AI assistants as a development partner for code generation, debugging, and brainstorming architecture, always making sure to review and test the generated code."

## 4:15–4:45 Closing
- **Action:** Stop screen share.
- **Script:** "This internship has fundamentally shifted how I view backend engineering, moving from basic CRUD apps to robust, asynchronous, and AI-integrated systems. Thank you for watching, and feel free to check out the rest of my portfolio!"
