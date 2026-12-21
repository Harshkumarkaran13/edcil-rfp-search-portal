# EdCIL Tender Desk: Walkthrough Guide

Use this guide to explain the project during your internship demo. The app is a small document question-answering system: it searches the tender for evidence first, then asks Gemini to write an answer from those passages.

## What a user sees

- The left rail identifies the project and shows the active PDF's page and section counts.
- The compact **Index ready** indicator means the PDF text is indexed and the Gemini key is configured.
- The middle panel is the conversation. The response appears with page references such as `[p. 62]`.
- **Browse 20 example questions** contains starting points, not a whitelist. The question field accepts other questions too.
- Open **View Retrieved Tender Excerpts** under an answer to inspect the text the model received, its PDF page, and the retrieval score.
- **Change PDF** lets a user temporarily try another searchable PDF. That replacement is held in memory and resets when the service restarts.

The portal uses EdCIL navy (`#0B3D91`), a thin top accent rule, cool neutral work areas, and white answer cards with clear borders. System sans-serif typography keeps headings, controls, and answers consistent without requiring a remote font download. Compact topic pills sit above the search field; all 20 complete sample questions remain available in the expandable list there. The index state and page/section counts have separate roles: the top indicator reports readiness, while the document panel reports size. At narrow widths the left rail becomes a compact header and the search controls wrap to fit.

The portal header uses the compact reference form requested for the assignment: `EdCIL/DES/RFP/RC/GPU-AI/2026/01`. The PDF text itself prints the GPU/AI part with spaces as `GPU - AI`.

## How an answer is produced

```mermaid
flowchart LR
    A[tender.pdf] --> B[Extract text page by page]
    B --> C[Split into overlapping sections]
    C --> D[Embed and cache sections]
    E[User question] --> F[Embed question]
    F --> G[Cosine similarity search]
    D --> G
    G --> H[Select best four sections]
    H --> I[Grounded Gemini response]
    I --> J[Answer, page citations, source excerpts]
```

1. `pdf-parse` extracts text one PDF page at a time. Keeping page numbers lets the app cite the original document.
2. Text is split into sections of about 2,500 characters with about 300 characters of overlap. Overlap helps keep a sentence or requirement together when it falls on a section boundary.
3. Gemini creates an embedding vector for each section. The vectors, section text, page numbers, and tender hash are stored in `embeddings.json`. On startup, the app reuses that cache when it matches the PDF, rather than embedding the whole tender again.
4. For each question, Gemini creates one question vector. The server compares it with all cached section vectors using cosine similarity and selects the four highest-ranked sections.
5. The answer model receives the question and those selected passages. Its instructions require it to use the excerpts only, cite factual claims with PDF pages, and use a fixed response when the excerpts do not contain the answer.
6. The UI shows both the response and the supporting excerpts so a person can check the result against the source.

This is retrieval-augmented generation (RAG): retrieval supplies document evidence to a language model at answer time. The app does not train a model on the tender. The similarity score ranks passages; it is not a probability that an answer is correct. Prompt rules and the retrieval threshold reduce unsupported answers, but the source excerpts should still be checked during evaluation.

## A short demo script

1. Show the active document and its page/section counts.
2. Ask: **“What GPU service availability target and outage penalties are specified?”**
3. Point out the 99.5% target, the penalty tiers, and the `[p. 62]` citations.
4. Open the source excerpts and show the matching tender text and page label.
5. Ask a question not listed in the examples. Explain that examples are shortcuts; every free-text question runs through the same retrieval pipeline.
6. Ask for a fact the tender does not provide and show the not-available response.

## Useful files and endpoints

- `public/index.html` contains the responsive UI, styles, and browser-side calls to the server.
- `index.js` contains PDF extraction, cache loading, retrieval, answer generation, plain-text answer formatting, and API routes.
- `tender.pdf` is the reference document.
- `embeddings.json` is the reusable index cache.
- `GET /status` reports index and API-key readiness, active document, page count, and section count.
- `GET /health` is the service health check used by Render.
- `POST /chat` embeds a question, retrieves matching sections, and returns an answer plus source details.
- `POST /upload` indexes a replacement PDF in memory for the current process.

## How to describe the design choices

- **Why use a cache?** Embedding all tender text on every restart is slow and consumes API quota. A hash check lets the server reuse vectors for the same PDF.
- **Why keep page numbers on sections?** The user can trace each answer back to the tender and verify it.
- **Why retrieve four sections?** The model receives several useful passages for context without sending the whole 125-page PDF on every question.
- **Why show the source excerpts?** Citations and retrieved text make the answer reviewable during the demo instead of asking the evaluator to trust the model.
- **Why does an unsupported question get a fixed response?** The assignment requires answers to come from the tender. When the retrieved evidence is below the configured threshold, the app avoids generating a speculative answer.

## Local run

From the project folder, run `npm start` and open `http://localhost:3000`. Keep that terminal open while using the local site; closing the server process stops the API the page calls.
