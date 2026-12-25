# HTTP Security Headers Lab

Scan a web server, find missing security headers, fix them, and scan again.

**Credit:** the scanner is by [CarterPerez-dev](https://github.com/CarterPerez-dev/Cybersecurity-Projects/tree/main/PROJECTS/foundations/http-headers-scanner) (AGPL-3.0). The original README is kept as `UPSTREAM_README.md`.

**Added on top of the original:** a `Dockerfile`, a `compose.yaml` with two local web servers, and a hardened nginx configuration (`lab/hardened.conf`).

## Run it

```bash
docker compose up -d --build
docker compose run --rm scanner                                    # tests
docker compose run --rm scanner headers http://default-web         # before
docker compose run --rm scanner headers http://hardened-web        # after
docker compose down
```

## Find, fix, verify

| Stage | Server | Grade | Score |
|---|---|---|---|
| Find | nginx with default settings | F | 0 / 100 |
| Verify | nginx with `lab/hardened.conf` | A | 100 / 100 |

![Default server](screenshots/02-default.png)

![Hardened server](screenshots/03-hardened.png)

The "What's next" lines in the first screenshot are Docker's own tip. It appears because the scanner returns a non-zero exit code for a failing grade.

## What each header does

| Header | Protects against |
|---|---|
| `Strict-Transport-Security` | Connections being downgraded to plain HTTP |
| `Content-Security-Policy` | Injected scripts (XSS) |
| `X-Content-Type-Options` | The browser guessing a file's type |
| `X-Frame-Options` | Clickjacking through hidden frames |
| `Referrer-Policy` | URLs leaking to other sites |
| `Permissions-Policy` | Unwanted camera, microphone or location use |

## A real site and the tests

![github.com](screenshots/04-github.png)

![Tests passing](screenshots/01-tests.png)

## Limitations

- The lab servers use plain HTTP, where browsers ignore `Strict-Transport-Security`. The A grade shows the header is sent, not that HTTPS is enforced.
- For most headers the scanner only checks that they exist. A weak Content-Security-Policy would still pass.
- A grade covers six headers only. It does not mean a site is secure.

## What I learned

Fixing a finding is only half the job: scanning again shows the fix took effect. Default web server settings sent none of the six headers, and a few lines of configuration added all of them. A good grade also has limits, because this scanner checks that headers are present more than how strict they are.
