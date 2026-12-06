<img src="run.svg" alt="How a JobFinder auto-apply run goes: it fills a job form from the profile, its guard blocks a payment link, it asks for a salary it doesn't know, shows a review, and submits once the page confirms." width="100%" />

### I build AI agents that do real work, and the guardrails that stop them doing the wrong thing.

Above is how my agent applies to a job. The model only proposes each step. Code around it
decides what actually happens: it won't pay, won't invent an answer it doesn't have, and won't
press Submit until a person has seen the form.

## [JobFinder](https://github.com/Sauciiees/AgenticAI-JobFinder)

Searches four Thai job boards, scores each role against your CV, writes the cover letter, and
applies in a real browser. [Try it as a guest](https://agenticai-jobfinder.saucesage009.workers.dev),
no sign-up needed.

- **Agents:** LangGraph pipeline for search, matching, tailoring and applying; Gemini reads the page as text and as a screenshot, Playwright acts on it.
- **Guardrails:** a rule check on every action, payment and download blocks in the browser, loop detection, job ads handled as untrusted text, and a human review before anything is sent.
- **Tested like a product:** 185 tests, plus CI that runs the real agent loop in Chromium against practice forms built to trap it (a payment wall, a hidden prompt injection, a fake success page).
- **Runs for $0:** FastAPI on Render, Postgres + pgvector on Neon, the web app on Cloudflare.

## How I work on agents

- Give the model as little power as the task needs, and check everything it decides.
- When it doesn't know something, it asks. Guessing a salary on someone's behalf is a bug.
- A run isn't done until something outside the model confirms it.

<sub>Python · FastAPI · LangGraph · Gemini · Playwright · Postgres · Docker · Cloudflare</sub>
