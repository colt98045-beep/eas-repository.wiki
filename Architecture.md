# Architecture

## Two ways to run it

1. **`eas_monitor.py`** — a local Python HTTP server (standard library only). It serves `index.html`, `manifest.json` and `sw.js`, and proxies `/api/*` to public upstream feeds.
2. **`src/index.js`** — a Cloudflare Worker that serves the same dashboard. On the hosted site, a Cloudflare Turnstile human check sits in front of the dashboard and the API routes. The privacy policy is a static page served at the exact path `/privacy` so it can be read without passing that check.

Static assets published by the Worker are allow-listed in `.assetsignore` (`index.html`, `manifest.json`, `sw.js` only). `assets.run_worker_first` is required so requests go through the Worker first.

## Upstream sources

| Source | Role |
| --- | --- |
| GWES Central Alert Repository (`alerts.globaleas.org`) | `/api/active` JSON |
| NOAA CAP / Atom (`alerts.weather.gov`, with `api.weather.gov` Atom fallback) | `/api/noaa` and `/api/noaa/{ST}` |
| api.weather.gov | `/api/nws` GeoJSON |

The Worker and the Python server send a descriptive User-Agent that includes this repository URL (`EASRepository/1.0`). They do not send `Cache-Control: no-cache` or `Pragma: no-cache` to upstream servers.

## Caching

- `/api/active` (GWES) is cached in memory for about 10 seconds
- NOAA and NWS upstream responses are cached in the Worker for about 90 seconds (in-memory plus the Cloudflare Cache API), so NOAA is not queried once per visitor
- Caching happens only **after** a request has already been allowed through the human check. Challenge responses are not cached as API data

## Turnstile (hosted Worker)

The hosted US site asks visitors to complete a Cloudflare Turnstile check before the dashboard or API responses are served. After a successful check, the browser can use the site for a limited time. The check is there to reduce automated abuse. This wiki does not document how the check is implemented.

The only content meant to be read without passing the check is the privacy policy at `/privacy` (and `/privacy/` with no query string). Other paths, including the APIs, require a successful check.

## Access logs

When a D1 binding is present, the Worker writes visit logs (including IP addresses) for security and operations. See [Privacy and data retention](Privacy-and-data-retention).

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

