# Privacy and data retention

The privacy policy is served at **`/privacy`** (and `/privacy/` with no query string) on the hosted Worker, and can be read without passing the Turnstile check. The English source is maintained with the launcher and copied into `src/privacy.js`. Effective date: 24/11/2026.

Cloudflare Turnstile processes visitor data to perform the US human check, as described in Cloudflare's Turnstile privacy documentation.

## What the launcher logs (Cloudflare D1)

When logging is bound, the shared launcher database stores:

| Data | What it is | Automated retention |
| --- | --- | --- |
| Visit logs | Full IP address, a salted hash of the IP, path (no query string), time, country derived from the IP, user agent, HTTP status, and whether the US human check was shown or passed | 30 days, then deleted |
| Admin audit | Panel actions taken by signed-in administrators | 30 days, then deleted |
| Hourly uptime rollups | Aggregated 5-minute availability samples, **no visitor IP addresses** | 35 days, then deleted |
| Incidents and updates | Public status-page incidents, including closed lockouts and manual incidents | 90 days after the incident closes (open incidents stay until resolved, then 90 days) |

A daily scheduled job on the launcher applies that cleanup. Admin sign-in records kept by Cloudflare Access follow Cloudflare's own retention.

Visitors have no accounts. The sites do not use analytics or advertising cookies. After a successful human check, a strictly necessary cookie is set so the check is not repeated for a limited time (up to 12 hours). Dashboard settings stay in your browser only.

The policy on `/privacy` is the authoritative public text, including rights and contact details. It is not legal advice.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

