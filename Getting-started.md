# Getting started

## Local dashboard

Requirements: Python 3.8 or newer, a network connection, and a modern browser.

```bash
git clone https://github.com/colt98045-beep/eas-repository.git
cd eas-repository
python eas_monitor.py
```

Open <http://localhost:8080> and sign in with the default password `eas`. Change it under **Settings**. The port can be set with `EAS_PORT` or `PORT` (default `8080`).

```bash
EAS_PORT=3000 python eas_monitor.py
```

The local server proxies public GWES and NOAA / NWS feeds and serves the dashboard, `manifest.json` and `sw.js`. There is no Turnstile check and no visit logging.

Press Ctrl+C to stop the server.

## Worker tests (offline)

```bash
node scripts/check-worker-config.mjs
for t in tests/*.test.mjs; do node "$t"; done
```

## Self-hosting the hosted stack

To run the US Worker, the Canada Worker and the launcher (status page and admin panel) on your own Cloudflare account, use the [EAS self-host kit](https://github.com/colt98045-beep/eas-selfhost/wiki/Getting-started). That kit ships with placeholders only. You fill in your own account, keys and contact details.

## Public internet

The local password screen is not real authentication. If you put the dashboard on the public internet, protect it with an access layer. See [SECURITY.md](https://github.com/colt98045-beep/eas-repository/blob/main/SECURITY.md).

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

