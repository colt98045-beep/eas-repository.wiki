# Incidents and status page

The US dashboard does not host the status page. Uptime, incidents and banners come from the **EAS launcher**, a separate Worker.

- Public status page: [eas-launcher.colt98045.workers.dev/status](https://eas-launcher.colt98045.workers.dev/status)
- Public incidents API: `/api/incidents` on the launcher
- The launcher home can show a banner of active incidents

Incident types include health-check outages, site lockouts, and manual incidents (for example a security incident, outage, degraded performance, maintenance, or other). Manual incidents never lock a site. Admins post timestamped updates (Investigating, Identified, Monitoring, Resolved).

A Turnstile challenge (`403`) on the US site is counted as **Up, gated** — the Worker is up, and the status checker does not pass the human check or read API bodies.

To run your own status page, see the [self-host kit](https://github.com/colt98045-beep/eas-selfhost/wiki/Incidents-and-status-page).

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

