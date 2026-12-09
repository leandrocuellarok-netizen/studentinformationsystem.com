# SYSCOM security notes

Last reviewed: 2026-12-09 (review 6)

## Architecture and trust boundaries

- The public static site is published through GitHub Pages; `CNAME` identifies `syscom.sbs`.
- The chat API is a separate Cloudflare Worker endpoint. The browser calls the Worker on `workers.dev`; CORS permits only HTTPS origins `syscom.sbs` and `www.syscom.sbs`.
- DNS, domain registration, GitHub Pages custom-domain settings, and certificate issuance are external configuration. Repository changes alone cannot prove or repair them.

## Controls present in the chat Worker

- Only `POST` and CORS preflight `OPTIONS` are accepted at `/chat`.
- Request bodies are capped at 20,000 bytes while streaming: the Worker counts each chunk and cancels the reader as soon as the limit is exceeded. A declared `Content-Length` above the limit is rejected before reading.
- The message array is limited to 1–12 entries; each accepted message is trimmed and capped at 1,200 characters.
- The Gemini credential is read from the `GEMINI_API_KEY` Worker secret, not embedded in browser code.
- Upstream failures fall back to a local response and do not return provider error bodies to visitors.
- The Worker validates the parsed JSON top-level value before accessing `messages`, so valid JSON primitives such as `null` produce a controlled 400 response instead of an uncaught property-access error.
- The Worker does not automatically retry an upstream 429/503 response against a second model. It immediately returns the local fallback to avoid amplifying upstream load and potential API spend. This is not a substitute for a Cloudflare rate-limit rule.

## Open risks and operational requirements

- **Rate limiting is not implemented in the Worker.** CORS and request-size limits are not abuse controls. Configure a Cloudflare rate-limit/WAF rule for the Worker endpoint, or introduce a shared Durable Object counter before treating the API as protected against automated abuse. An in-memory per-isolate counter is not an adequate substitute.
- The Pages workflow deploys the static site only. The Worker is a separate Cloudflare deployment using `wrangler.jsonc`; a successful Pages run does not prove that a Worker code change is live. Confirm the Worker deployment separately after any `src/worker.js` change.
- **CSP is not configured.** The current page contains inline scripts and loads Google Analytics, Tag Manager, AdSense, Google Fonts, Supabase, and other external resources. Inventory and test a report-only policy before enforcing CSP; do not add a restrictive policy blindly.
- The static GitHub Pages response headers are controlled outside the Worker code path. Worker-side API headers do not prove that the public HTML has equivalent headers.
- TLS and redirect health must be checked independently for all four URLs: `http://www.syscom.sbs`, `https://www.syscom.sbs`, `http://syscom.sbs`, and `https://syscom.sbs`. Record each redirect hop, final URL, certificate hostname coverage, trust chain, and expiry. Do not mark HTTPS resolved until all four reach the canonical HTTPS URL with valid TLS.
- Do not put provider keys, user data, or credentials in the repository, issues, build logs, or reports.

## CI and deployment

The GitHub Pages workflow pins third-party actions to immutable commit SHAs and uses explicit permissions. Checkout credential persistence is disabled. A successful Pages workflow confirms that GitHub completed its deployment job; it does not validate external DNS, custom-domain TLS, or application security.

## Safe verification

Use the repository's CI checks and bounded public requests. Do not run exploit payloads against production, brute-force endpoints, or load tests. Record the difference between a finding, a code change, and an externally verified correction.
