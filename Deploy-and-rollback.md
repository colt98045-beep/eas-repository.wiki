# Deploy and rollback

## Local

Run `python eas_monitor.py` as described in [Getting started](Getting-started). See [DEPLOY.md](https://github.com/colt98045-beep/eas-repository/blob/main/DEPLOY.md) for Docker and other local hosting options.

## Hosted Cloudflare Worker

Pushes to `main` are built and deployed by Cloudflare Workers Builds (`npx wrangler deploy`). GitHub Actions **does not** deploy. CI runs syntax checks, the Worker config guard, Turnstile and API tests, privacy tests, and a Wrangler dry-run.

The Worker entry is `src/index.js`. Assets come from the repository root with `run_worker_first` so the human check cannot be skipped by fetching a static file directly.

Required configuration (set in your own Cloudflare account if you self-host; do not commit secrets):

- A Turnstile site key and the hostname(s) the Worker is served on
- Turnstile and cookie-signing values stored as **Worker secrets**, not as plain variables
- Optional D1 access-log binding and salt, if you want visit logs

For a from-scratch deployment on your own account, use the [self-host kit](https://github.com/colt98045-beep/eas-selfhost/wiki/Deploy-and-rollback).

## After a US deploy

Confirm all of the following on the live hostname:

- `/`, `/api/active`, `/api/noaa`, `/api/noaa/NY` and `/api/nws` return `403` with the Turnstile challenge
- Exact `/privacy` and `/privacy/` return `200` and the policy page (not a challenge)
- `/privacy.html` and `/privacy?x=1` return `403`
- `/manifest.json` returns `200`

The human check and the API routes must not be weakened.

## Rollback

Roll back by deploying a previous Worker version from the Cloudflare dashboard (Workers & Pages → the Worker → Deployments). Do not force-push `main` to rewrite history.

A docs-only README change still triggers Workers Builds because the Worker publishes `index.html` from the same repo. Always re-check the gate after the new version is live.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

