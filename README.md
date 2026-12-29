# Logo Art Pro

A browser-based logo and apparel design studio.

## Sign-in demo

The current Gmail-only sign-in is a **visual demo**, not real authentication. It accepts a typed address ending in `@gmail.com`, stores it in the current tab's `sessionStorage`, and reveals the studio. It does not contact Google, verify control of an account, or securely protect the editor. Do not use it to protect private data or production features.

For production, connect a real authentication provider with Google sign-in and enforce authorization on a trusted backend. This repository is a static single-page app and does not include that backend or provider configuration.

The homepage includes sample logo styles and an animated, in-page studio walkthrough. The walkthrough is not a recorded video.

## Gemini design generator

The editor includes a prompt-to-logo flow backed by `worker/index.mjs`. The Gemini API key stays in the Cloudflare Worker and is never placed in the website files. The Worker restricts browser CORS to the GitHub Pages origin in `wrangler.toml` and rate-limits each IP to 8 generation requests per hour.

To connect it:

1. Create a Gemini API key in Google AI Studio and a Cloudflare account with Workers enabled.
2. From the repository root, authenticate Wrangler with `npx wrangler login`.
3. Store the API key as a Worker secret with `npx wrangler secret put GEMINI_API_KEY`.
4. Deploy the Worker with `npx wrangler deploy`.
5. Copy the deployed `workers.dev` URL into `AI_WORKER_URL` in `config.js`, then publish the static site.

If the site uses a different domain, update `ALLOWED_ORIGIN` in `wrangler.toml` before deploying. The Worker requires its configured rate-limit binding. The Gmail sign-in on this static site is only a browser demo and does not authenticate users; the Worker is not tied to that demo login. CORS is not authentication, so the rate limit is a basic cost guard rather than user-level access control.
