# Portfolio

Personal portfolio site for Kaishav Pundeer. The static site and Gemini-backed chat are deployed with Netlify.

## Netlify setup

1. Import this repository into Netlify and deploy from the repository root. The function in `netlify/functions/ask.mjs` serves the chat at `/api/ask`.
2. In **Site configuration → Environment variables**, add `GEMINI_API_KEY` with a Gemini API key. Keep it in Netlify; do not add it to the site files or commit it.
3. Trigger a new deploy after adding or changing the environment variable.

`GEMINI_MODEL` is optional; the function defaults to `gemini-2.5-flash-lite`.
