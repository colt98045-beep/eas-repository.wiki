# API reference

All API routes are `GET` (and `HEAD`). Other methods return `501`. Unknown `/api/*` paths return `404`. Successful responses include `Access-Control-Allow-Origin: *`.

On the **hosted Worker**, every `/api/*` route is behind the Turnstile human check. A request without a valid check receives a `403` HTML challenge page, not JSON or XML. The **local Python server** exposes the same paths with no Turnstile check.

## `/api/active`

- Upstream: `https://alerts.globaleas.org/api/v2/alerts/active`
- Response: JSON array of active alerts
- Cache: about 10 seconds in memory. If the upstream feed is down, the last successful payload is returned when one exists

## `/api/noaa`

- Upstream: NOAA national CAP / Atom feed (`alerts.weather.gov`), falling back to the equivalent Atom feed on `api.weather.gov`
- Response: `application/xml`
- Worker cache: about 90 seconds for a successful upstream body

## `/api/noaa/{ST}`

- `ST` must be a two-letter state or territory code (for example `/api/noaa/FL`). Longer or shorter values return `404`
- Upstream: the NOAA state CAP feed, with an `api.weather.gov` Atom fallback
- Response: `application/xml`
- Worker cache: about 90 seconds

## `/api/nws`

- Upstream: `https://api.weather.gov/alerts/active`
- Request includes `Accept: application/geo+json` and the project User-Agent
- Response: GeoJSON (`application/json`)
- Worker cache: about 90 seconds. If the upstream feed later returns an error, a still-fresh cached body may be served

## Upstream errors

If every upstream URL for a proxy route fails, the Worker or local server returns `502` with the plain-text body `Upstream feed unavailable`.

## Other hosted paths

| Path | Behaviour |
| --- | --- |
| `/privacy`, `/privacy/` | Public privacy policy, `200`, no human check (exact path, no query string) |
| `/`, `/index.html`, `/sw.js` | Dashboard and service worker; hosted site requires the human check |
| `/manifest.json` | Web app manifest, published as a static asset |

Query-string look-alikes of `/privacy` (for example `/privacy?x=1`) and files such as `/privacy.html` are not the public policy page.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

