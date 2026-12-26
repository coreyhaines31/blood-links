# blood-links

Open-source marketing primitive written in Blood.

blood-links is a short-link and UTM redirector in one small binary. You create a short link such as `/bf` that points at a destination URL. Each visit to `/bf` redirects to the destination and records the time, the referrer, and the destination's UTM parameters. You can then see clicks per link and per `utm_campaign`.

Everything stays on your machine in two plain text files. There are no accounts, no hosted service, no third-party analytics, and no tracking pixels.

> [!WARNING]
> **Blood is early pre-alpha.** The language, its standard library, and its HTTP package change from release to release with no backward compatibility, and Blood's TLS and cryptography are unaudited. This project is built and tested with **Blood 0.0.23** (pinned in `package.blood`). Treat blood-links as a v1 to try and learn from, not as hardened production software.

## Build

You need Blood 0.0.23 and Clang 16 or newer. Blood supports macOS 15+ on Apple Silicon and Linux on x86-64 (Haswell, Zen, or newer) and arm64.

```sh
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh && sh install.sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version        # blood 0.0.23

git clone https://github.com/coreyhaines31/blood-links && cd blood-links
blood pkg fetch        # fetches and verifies the locked dependencies
blood test             # runs the test suite
blood build -o ./blood-links
```

`package.blood` pins the toolchain, so a newer `blood` offers to switch to 0.0.23 for this project.

## Run

```sh
export LINKS_TOKEN="$(openssl rand -hex 24)"   # required, at least 16 characters
./blood-links
# blood-links: serving http://127.0.0.1:8080 with data in data
```

| Variable | Default | Meaning |
|---|---|---|
| `LINKS_TOKEN` | none (required) | Bearer token for the `/api` routes. The server won't start without one. |
| `LINKS_DATA_DIR` | `data` | Folder for `links.tsv` and `clicks.tsv`. Created when the first link is made. |
| `LINKS_PORT` | `8080` | Port to listen on. |
| `LINKS_HOST` | `127.0.0.1` | `127.0.0.1` for this machine only, or `0.0.0.0` for every interface. |

The server speaks plain HTTP. To serve it on your own domain, put it behind a reverse proxy that terminates TLS, such as Caddy or nginx, and forward the `Referer` header. Ctrl-C or `SIGTERM` stops it after open requests finish.

## Use

Create a link. The destination carries the UTM parameters, so every click on the short link is credited to that campaign.

```sh
curl -H "Authorization: Bearer $LINKS_TOKEN" \
  -d '{"slug":"bf","url":"https://shop.example/?utm_source=newsletter&utm_medium=email&utm_campaign=black-friday"}' \
  http://127.0.0.1:8080/api/links
```

Share `https://your.domain/bf`. A visit gets `302 Found` with `Cache-Control: no-store`, so browsers come back through the short link and each visit is counted.

See the numbers:

```sh
curl -H "Authorization: Bearer $LINKS_TOKEN" http://127.0.0.1:8080/api/reports/campaigns
# {"campaigns":[{"utm_campaign":"black-friday","clicks":3},{"utm_campaign":"(none)","clicks":1}]}

curl -H "Authorization: Bearer $LINKS_TOKEN" http://127.0.0.1:8080/api/reports/links
# {"links":[{"slug":"bf","url":"https://shop.example/?utm_...","clicks":2}, ...]}
```

Add `from` and `to` to count only the clicks between two UTC dates, both days included. Either one can be left out.

```sh
curl -H "Authorization: Bearer $LINKS_TOKEN" \
  "http://127.0.0.1:8080/api/reports/campaigns?from=2026-11-27&to=2026-11-30"
```

Point a link somewhere else, or delete it:

```sh
curl -X PUT -H "Authorization: Bearer $LINKS_TOKEN" \
  -d '{"url":"https://shop.example/?utm_source=newsletter&utm_medium=email&utm_campaign=cyber-monday"}' \
  http://127.0.0.1:8080/api/links/bf

curl -X DELETE -H "Authorization: Bearer $LINKS_TOKEN" http://127.0.0.1:8080/api/links/bf
```

### Routes

| Route | Auth | What it does |
|---|---|---|
| `GET /{slug}` | no | Redirects to the destination and records a click. `404` for an unknown slug. |
| `GET /healthz` | no | Answers `ok`. |
| `POST /api/links` | yes | Body `{"slug": "...", "url": "..."}`. `201` with the link, `400` for a bad slug or URL, `409` when the slug is taken. |
| `GET /api/links` | yes | Lists every link. |
| `PUT /api/links/{slug}` | yes | Body `{"url": "..."}`. Changes the destination and keeps the slug and `created_at`. `200` with the link, `400` for a bad URL, `404` for an unknown slug. |
| `DELETE /api/links/{slug}` | yes | Deletes the link, so `/{slug}` answers `404`. `204`, or `404` for an unknown slug. |
| `GET /api/reports/links` | yes | Clicks per short link, most clicked first, including links with no clicks. Optional `?from=YYYY-MM-DD&to=YYYY-MM-DD`. |
| `GET /api/reports/campaigns` | yes | Clicks per `utm_campaign`, most clicked first. Clicks without one are under `(none)`. Optional `?from=YYYY-MM-DD&to=YYYY-MM-DD`. |

A `from` or `to` that isn't a real `YYYY-MM-DD` date, or a `from` after `to`, is a `400`.

A slug is 1 to 64 letters, digits, `-` or `_`; `api` and `healthz` are reserved. A destination is an absolute `http://` or `https://` URL of printable ASCII, up to 2,048 bytes (percent-encode anything else).

## Data

Both files are tab-separated, one record per line, so you can read them with `cut`, `awk`, a spreadsheet, or DuckDB. `clicks.tsv` is only ever appended to. `links.tsv` gets a line appended for each new link and is rewritten in one atomic replace when a link is edited or deleted.

- `links.tsv`: `slug`, `url`, `created_at`
- `clicks.tsv`: `at`, `slug`, `referrer`, `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`

Times are RFC 3339 in UTC. A click stores the UTM parameters of the destination at the moment of the click, so editing a link doesn't move its earlier clicks to the new campaign. Deleting a link keeps its clicks: they still count in the campaign report, and they count toward a new link that later reuses the slug. Referrers are cut to 1,024 bytes, and tabs or line breaks in any value become spaces. A click records no IP address, user agent, or cookie.

## Not in v1

Counting unique visitors and serving TLS directly are out of scope for now. Each request reads the link file from disk, which is fine for hundreds of links and a modest click rate.

## License

MIT. See [LICENSE](LICENSE).

## Related

This redirector records clicks and campaign parameters. For fuller marketing attribution, see [Headstream](https://headstream.app).

## Other Blood primitives

Other small open-source tools in the same set of Blood primitives:

- [blood-analytics](https://github.com/coreyhaines31/blood-analytics): a small self-hosted collector for pageviews and custom events
- [blood-seo-crawler](https://github.com/coreyhaines31/blood-seo-crawler): crawls a site and reports SEO problems
- [blood-forms](https://github.com/coreyhaines31/blood-forms): a single-binary endpoint that stores HTML form submissions
- [blood-email-verifier](https://github.com/coreyhaines31/blood-email-verifier): checks whether an email address can receive mail
- [blood-sitemap](https://github.com/coreyhaines31/blood-sitemap): checks sitemaps and robots.txt, and generates sitemaps
- [blood-structured-data](https://github.com/coreyhaines31/blood-structured-data): checks a page's JSON-LD structured data
- [blood-og-image](https://github.com/coreyhaines31/blood-og-image): writes 1200x630 Open Graph PNG images
- [blood-link-preview](https://github.com/coreyhaines31/blood-link-preview): reads a page's title, description, and Open Graph and Twitter tags
- [blood-uptime](https://github.com/coreyhaines31/blood-uptime): checks a site's status, response time, and TLS certificate expiry
- [blood-webhooks](https://github.com/coreyhaines31/blood-webhooks): stores incoming webhooks and forwards them with retries
- [blood-invoice](https://github.com/coreyhaines31/blood-invoice): renders an invoice PDF from JSON
- [blood-email-auth](https://github.com/coreyhaines31/blood-email-auth): checks a domain's SPF, DMARC, and DKIM records
- [blood-llms-txt](https://github.com/coreyhaines31/blood-llms-txt): checks that a site's llms.txt exists and has the usual shape
