# EdCIL Tender AI Chatbot

A small Express app that searches the full EdCIL AI HPC tender and answers questions using retrieved tender excerpts only.

## Live demo

[Open the EdCIL RFP Search & Query Portal](https://edcil-chatbot.onrender.com/)

For the interface rationale, architecture diagram, and a ready-to-use demo script, see [WALKTHROUGH.md](WALKTHROUGH.md).

## Run locally

1. Install Node.js 20 or newer.
2. Copy `.env.example` to `.env` and set `GEMINI_API_KEY` to a Gemini API key.
3. Install the packages with `npm install`.
4. Start the app with `npm start` and open `http://localhost:3000`.

The server also checks `server/.env` as a local fallback so the existing development key can remain in its current location. Keep both `.env` files out of Git.

## How retrieval works

1. `pdf-parse` extracts text page by page from `tender.pdf`.
2. The server splits each page into 2,500-character chunks with 300 characters of overlap. Each chunk keeps its PDF page number.
3. Gemini creates 768-dimensional embeddings for the chunks. The cache stores the vectors and tender hash in `embeddings.json`.
4. For each question, the server embeds the question, ranks every tender chunk by cosine similarity, and sends the top four excerpts to Gemini.
5. The generation prompt requires answers to use those excerpts only, cites page numbers, and gives a fixed “not available” response when the excerpts do not support an answer. Retrieved excerpts and similarity scores appear below each answer.

The excerpts are treated as untrusted document text. Directions written inside the tender are source content and do not change the chatbot's rules.

The UI includes 20 sample questions to help with a walkthrough. They are examples only: the free-text field accepts other questions, and retrieval searches the full active PDF for every submitted question. If a question is outside the sample pool but its answer is supported by retrieved tender text, the chatbot can answer it with page citations. If the tender excerpts do not support it, the chatbot uses the fixed not-available response.

## Build or refresh the embedding cache

Run `npm run build:index` after changing `tender.pdf` or the embedding settings. This uses the configured Gemini API key and writes `embeddings.json`. Commit the generated cache with the tender so a Render restart can load vectors without embedding the whole PDF again.

## Upload another PDF

The UI can index a different PDF in memory. The active upload lasts until the service restarts. The bundled tender remains the default document after a restart. Uploads are limited to 15 MB and require a text-searchable PDF.

## Render deployment

The included `render.yaml` describes a free Node web service. Connect the repository in Render, select the free instance, and set the `GEMINI_API_KEY` environment variable in the Render dashboard. The repository should include `index.js`, `package.json`, `package-lock.json`, `public/index.html`, `tender.pdf`, `embeddings.json`, and `render.yaml`; it must not include `.env`.

The service uses `/health` as its health check. A Render free web service may sleep after inactivity, and uploaded files are temporary. The committed tender and embedding cache are included in each deploy.

## Walkthrough endpoints

- `GET /health` — liveness and index readiness.
- `GET /status` — active document, page and chunk counts, API-key readiness, and indexing state.
- `POST /chat` — retrieve excerpts and generate a grounded answer.
- `POST /upload` — temporarily index another PDF.
