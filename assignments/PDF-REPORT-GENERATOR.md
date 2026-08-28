# PDF Report Generator

## Purpose
Learn how to aggregate data from a relational database and format it into professional, downloadable PDF reports.

## What I Built
A service that queries a seeded SQLite database, performs SQL aggregations to calculate business metrics, renders these metrics into an HTML template, and uses Playwright to capture it as a PDF.

## Key Features
- SQL aggregation for total revenue, total orders, top products, and daily order trends.
- HTML to PDF rendering using Chromium/Playwright.
- Saved PDF artifacts accessible via API file links.
- Idempotent API endpoint to prevent redundant daily generation.

## Technology
- Node.js
- Express
- SQLite (built-in `node:sqlite`)
- Playwright (Chromium)

## Engineering Concepts
- Relational data aggregation
- Artifact storage and serving
- Idempotency mechanisms to protect heavy system resources

## Testing / Evaluation
- Seed script successfully generates and inserts exactly 200 rows of valid test data.
- API endpoints return expected formats (`201` for creation, `200` with metadata for retrieval, file download for raw PDF).
- Double requests on the same day successfully return the existing artifact ID without regenerating the PDF.

## Limitations
- Generates reports synchronously. In a production environment with many concurrent users or massive datasets, this heavy operation should be moved to a background job.

## Repository
[pdf-generator](https://github.com/rdivyatej-cloud/pdf-generator)

## Demo / Evidence
Evidence can be found in the repository README. A sample PDF shows a 2-page report with repeated table headers and clean page breaks.
