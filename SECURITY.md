# SYSCOM security notes

Last reviewed: 2026-12-09

## Architecture and trust boundaries

- The public static site is published through GitHub Pages; `CNAME` identifies `syscom.sbs`.
- The chat API is a separate Cloudflare Worker endpoint. The browser calls the Worker on `workers.dev`; CORS permits only HTTPS origins `syscom.sbs` and `www.syscom.sbs`.
- DNS, domain registration, GitHub Pages custom-domain settings, and certificate issuance are external configuration. Repository changes alone cannot prove or repair them.

## Controls present in the chat Worker

- Only `POST` and CORS preflight `OPTIONS` are accepted at `/chat`.
- Request bodies are limited to 20,000 bytes, including a check after reading the body.
- The message array is limited to 1–12 entries; each accepted message is trimmed and capped at 1,200 characters.
- The Gemini credential is read from the `GEMINI_API_KEY` Worker secret, not embedded in browser code.
- Upstream failures fall back to a local response and do not return provider error bodies to visitors.

## Open risks and operational requirements

- **Rate limiting is not implemented in application code.** CORS is not an abuse-control mechanism. Configure a Cloudflare rate limit/WAF rule for the Worker endpoint, or introduce a shared Durable Object counter before treating the API as protected against automated abuse. An in-memory per-isolate counter is not an adequate substitute.
- **CSP is not configured.** The current page contains inline scripts and loads Google Analytics, Tag Manager, AdSense, Google Fonts, Supabase, and other external resources. Inventory and test a report-only policy before enforcing CSP; do not add a restrictive policy blindly.
- The static GitHub Pages response headers are controlled outside the Worker code path. Worker-side API headers do not prove that the public HTML has equivalent headers.
- TLS and redirect health must be checked independently for all four URLs: `http://www.syscom.sbs`, `https://www.syscom.sbs`, `http://syscom.sbs`, and `https://syscom.sbs`. Record each redirect hop, final URL, certificate hostname coverage, trust chain, and expiry. Do not mark HTTPS resolved until all four reach the canonical HTTPS URL with valid TLS.
- Do not put provider keys, user data, or credentials in the repository, issues, build logs, or reports.

## CI and deployment

The GitHub Pages workflow pins third-party actions to immutable commit SHAs and uses explicit permissions. Checkout credential persistence is disabled. A successful Pages workflow confirms that GitHub completed its deployment job; it does not validate external DNS, custom-domain TLS, or application security.

## Safe verification

Use the repository's CI checks and bounded public requests. Do not run exploit payloads against production, brute-force endpoints, or load tests. Record the difference between a finding, a code change, and an externally verified correction.
