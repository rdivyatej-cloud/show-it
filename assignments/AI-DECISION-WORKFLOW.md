# AI Decision Workflow (FlowAI)

## Purpose
Create an interactive visual tool where users can design their own AI-evaluated decision trees.

## What I Built
A full-stack application with a React Flow visual node editor on the frontend, and an Inngest-powered durable execution engine on the backend that dynamically traverses the graph based on OpenAI's YES/NO evaluations.

## Key Features
- Interactive drag-and-drop React Flow canvas for designing workflows.
- Backend background execution via Inngest.
- AI-powered decisions evaluating user input against node prompts.
- Dynamic graph traversal following YES or NO paths.
- Local state persistence using localStorage.
- JSON Import/Export of workflows.

## Technology
- Next.js (App Router)
- React, Tailwind CSS, shadcn/ui
- @xyflow/react
- Inngest
- OpenAI API (gpt-4o-mini)

## Engineering Concepts
- Visual state management and graph traversal
- Strict prompt engineering (temperature 0, max tokens) to force binary outputs
- Durable background execution of multi-step processes

## Testing / Evaluation
- Validated traversal correctly follows the YES/NO path matching OpenAI's response.
- Handled edge cases where the workflow correctly halts if a branch is missing.
- Verified visual animated edges correspond accurately to backend traversal.

## Limitations
- State is currently saved locally (file-based or localStorage) rather than in a production database like PostgreSQL.
- Frontend uses client-side polling instead of WebSockets or Server-Sent Events.

## Repository
[AI-decision-workflow](https://github.com/rdivyatej-cloud/AI-decision-workflow)
