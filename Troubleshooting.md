# Troubleshooting

## The hosted site shows a human check, not the dashboard

That is expected until you complete the Turnstile check. The privacy policy at `/privacy` should load without it. If `/privacy` also shows a challenge, the Worker may be misconfigured or an older version may be live.

## API requests return HTML instead of JSON or XML

On the hosted Worker, `/api/*` is behind the same human check. A browser or script that has not passed the check receives a `403` challenge page. The local Python server does not do this.

## `/api/noaa` or `/api/nws` is stale or briefly old

The Worker caches successful NOAA / NWS responses for about 90 seconds, and `/api/active` for about 10 seconds, to reduce load on upstream feeds. Wait a cache window, or check the [status page](https://eas-launcher.colt98045.workers.dev/status).

## Upstream feed unavailable (`502`)

The public GWES or NOAA / NWS feed did not return a usable body (and there was no fresh cache). Check those services directly, then try again.

## Local server will not start

Confirm Python 3.8+ and that the port (`8080`, or `EAS_PORT` / `PORT`) is free. The login password defaults to `eas` and is stored in the browser, not on the server.

## CI failed on a test with an "expected back" time

A lockout overlay test used a fixed clock time. If that happens again, the expected time should be relative to now, not a hard-coded date.

## I need to self-host

See the [self-host kit](https://github.com/colt98045-beep/eas-selfhost/wiki/Troubleshooting).

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

