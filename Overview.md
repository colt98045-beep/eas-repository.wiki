# Overview

EAS Repository is an independent, open-source dashboard for U.S. emergency and weather alerts. It is **for information only**. It is not part of the official Emergency Alert System and is not affiliated with or endorsed by NOAA, the National Weather Service, FEMA, the FCC, or the Global Weather & EAS Society (GWES).

## What it does

- Shows active alerts from the public [GWES Central Alert Repository](https://alerts.globaleas.org) and from NOAA / NWS CAP and api.weather.gov feeds
- Filters, history, notifications, themes, a map and radar, and a simple local login screen
- Runs on your machine with a Python server (`eas_monitor.py`, standard library only)
- The hosted Worker serves the same dashboard behind a Cloudflare Turnstile human check, with a public [privacy policy](Privacy-and-data-retention) at `/privacy`

## What it is not

- Not an official alerting service
- Not a replacement for NOAA Weather Radio, Wireless Emergency Alerts, or local authorities
- The dashboard password screen is a convenience lock, not real authentication

## Licence

Apache License 2.0. See `LICENSE` and `NOTICE` in the repository.

See also [Legal and attribution](Legal-and-attribution) and the [Canada](https://github.com/colt98045-beep/eas-repository-ca/wiki) and [self-host](https://github.com/colt98045-beep/eas-selfhost/wiki) wikis.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

