# FAQ

**Is this official?**  
No. It is an independent project for information only, not part of the official Emergency Alert System.

**Do I need an API key?**  
No. GWES and NOAA / NWS feeds used here are public.

**Does the site scrape NOAA?**  
No. It requests the public APIs and sends a descriptive User-Agent with the repository URL.

**Why is there a human check on the hosted US site?**  
To reduce automated abuse of the dashboard and API proxies. The privacy policy remains readable at `/privacy`.

**Can I run this without Cloudflare?**  
Yes. `python eas_monitor.py` serves the dashboard locally with no Turnstile check and no visit logs.

**How do I run US, Canada and a status page together?**  
Use the [self-host kit](https://github.com/colt98045-beep/eas-selfhost/wiki).

**Where is the privacy policy?**  
`/privacy` on the hosted Worker, and [Privacy and data retention](Privacy-and-data-retention) in this wiki.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

