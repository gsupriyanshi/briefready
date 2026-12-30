
# BriefReady (front end) by Ayati Sharma

Turns a vague client message into a brief that shows its proof. Team Quantum Duo.

## Run it

    npm install
    npm run dev      # http://localhost:5173
    npm test         # rule checks
    npm run build    # output in dist/

## Demo mode

Without `VITE_USE_MOCK=false`, no server is called. The two sample messages (and the bakery
reply) have hand-written results. Any other text opens rules-only mode. **The demo is not AI.**

## Connecting the backend

Set `VITE_USE_MOCK=false` and serve these two routes (for example as Vercel Functions).

`POST /api/extract`  body `{ "text": "..." }`

    {
      "items": [{
        "type": "deliverable | feature | constraint | date | responsibility",
        "category": "pages | features | content | design | deadline | budget | done | other",
        "label": "Contact form",
        "quote": "a contact form",
        "context": "optional: the sentence, to settle a repeated phrase",
        "ambiguous": false,
        "note": "optional: why it is ambiguous",
        "stillNeeded": "optional: the part of this decision not yet covered",
        "followUp": "optional: a better question for the client"
      }],
      "conflicts": [{ "aQuote": "...", "bQuote": "...", "question": "..." }]
    }

`POST /api/reply`  body `{ "original": "...", "reply": "...", "items": [{category, label, quote}] }`

    { "changes": [{ ...same fields as an item, quote taken from the reply, "replacesQuotes": ["..."] }] }

The shapes are checked with Zod (`src/lib/schema.js`). A bad response is retried once. A timeout,
HTTP 429 or second failure switches to rules-only mode. The server must repeat the email and
phone masking (`src/lib/mask.js` can be imported there) and keep the API key.

## Where things are

| File | What it does |
|---|---|
| `src/lib/rules.js` | Quote check, vague words, negation, repeats, seven-item gap check |
| `src/lib/output.js` | Question order, brief text |
| `src/lib/replies.js` | Accept or reject changes from a client reply |
| `src/components/` | Screens |

## Limits

- The vague-word list and negation check are simple and will miss or over-flag some cases.
- The review lives in memory only. Refreshing the page clears it.
- English only.
  ## Ayati Sharma: frontend and user experience

- Co-wrote the Round 1 plan
- Set up the GitHub repository and uploaded the front end
- Added these features, written with Claude:
  - Readiness bar
  - WhatsApp and email drafts for the questions
  - Brief download
  - Dark mode
  - Status filters
  - "How it works" section and highlight animation
- Tested the features on the live site
-Deployed the live site
 - Animated home page example, status-coloured highlights and a visual refresh

## AI tools disclosure

Claude (Anthropic) wrote the first version of the front end and backend from our Round 1 plan.

## Backend

`api/extract.js` and `api/reply.js` run as Vercel Functions and call Google's Gemini API. `server/` holds
the checks, the AI instructions and the output tidying. Setup steps are in [BACKEND_SETUP.md](BACKEND_SETUP.md).

## Live demo

https://briefready-psi-navy.vercel.app

This runs with the Gemini backend. Use made-up messages only: on the free tier,
Google may use the text and reviewers may read it.

## Supriyanshi G: backend and AI

- Co-wrote the Round 1 plan (problem, workflow and architecture)
- Added the API routes (`api/`) and server modules (`server/`) to the repository
- Added the API tests and the smoke test script
- Updated the Vite config so the backend can run locally
- Set up the environment variable template and `.gitignore`
- Documented the backend in the README.
-  Set up the Gemini API key and deployed the backend on Vercel
- Deployed a live demo with the Gemini backend from my own Vercel account
- Tested the live demo with a made-up client message and reply
