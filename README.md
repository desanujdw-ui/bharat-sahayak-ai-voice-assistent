# Bharat Sahayak AI — Round 1 MVP

A voice-first, multilingual public-service guidance prototype for India.

## Features
- English, Telugu and Hindi interface language selector.
- Text chat with simple scheme-aware responses and browser speech input/output where supported.
- Scheme catalogue with search and category filters.
- Preliminary eligibility matching using transparent demo rules.
- Scheme document checklist saved in browser local storage.
- Step-by-step application guidance with official portal links.
- Basic suspicious-message / URL warning checks (not a guarantee of safety).
- Saved schemes and profile details stored locally in the browser.

## Run locally
Requirements: Node.js 18 or newer.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

To create a production build:

```bash
npm run build
npm run preview
```

## No secret keys required
This MVP uses local demo data, browser speech APIs and localStorage. It does not require API keys or backend credentials. Do not add secrets to the public repository.

## Important prototype limitations
- Scheme records are illustrative starter records. Verify current eligibility, benefits, deadlines and application links on the relevant official government portal before relying on them.
- Eligibility results are indicative only. The concerned government department makes the final decision.
- Speech recognition and voice availability depend on browser, device, internet connection and installed language voices. Text input is always available as a fallback.
- Fraud checks use simple warning indicators. They cannot certify that a link is safe or fraudulent.
- Saved profile, checklist and chat data stay in the current browser's local storage. This is not a production account system or secure cloud database.

## Suggested next steps
1. Validate and expand scheme records from official sources; add source and last-verified fields.
2. Connect an authenticated backend with user-specific access controls.
3. Add a secure AI service integration only through server-side secrets, never browser code.
4. Conduct usability testing with Telugu, Hindi and English speakers.
5. Add privacy notices, consent and data deletion controls before a public pilot.

## Project structure
```
src/
  App.jsx
  main.jsx
  data/schemes.js
  lib/i18n.js
  styles.css
```

## GitHub submission checklist
- Keep `.env` files and credentials out of Git.
- Run `npm install` and `npm run build`.
- Test the mobile layout and all three language options.
- Record a short demo showing scheme search, eligibility, checklist and fraud warning.
