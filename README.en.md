# tgtg-jp

[日本語](README.md) | **English** | [中文](README.zh-CN.md)

[![test](https://github.com/masteren/tgtg-jp/actions/workflows/test.yml/badge.svg)](https://github.com/masteren/tgtg-jp/actions/workflows/test.yml)

A personal tool that regularly checks favorite stores on the food-waste app [Too Good To Go](https://www.toogoodtogo.com/ja) (TGTG)
and gathers "Surprise Bag" stock onto a single-page **stock board**.
Purchasing is not automated; you buy in the official app yourself.

<p>
  <img src="docs/board-light.png" alt="Stock board (light mode)" width="260">
  <img src="docs/board-dark.png" alt="Stock board (dark mode)" width="260">
  <img src="docs/board-stopped.png" alt="Board after stopping on an access denial" width="260">
</p>

From left: the stock board (light / dark) and the board after checks stopped because access was denied.
All images use fictional demo-mode data.

## Status and findings (October 2026)

**In Japan, live mode currently cannot fetch stock.** The tool detects this and stops safely.

| What I checked | Result |
| --- | --- |
| Logging in to the app API | HTTP 403 from both a cloud server (Tokyo) and a home connection |
| Cause of the 403 | The official app verifies the device with a built-in DataDome SDK and sends that proof (a cookie) with its requests; a script has none |
| Public pages without login | The international site has per-store stock pages, but none were found on the Japanese site; share links only point to app downloads |

The dependency tgtg-python can generate device data and obtain a DataDome cookie.
That would mean bypassing bot protection, so this tool **deliberately disables it** (`tgtg_jp/client.py`).
With no route that works without bypassing, stopping on an access denial is the tool's specified behavior.
For stock notifications, use the favorite-store notifications in the official app.

## Demo

No login or config file needed: the same code as live mode runs on fictional Tokyo store data.

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m tgtg_jp demo                      # http://localhost:8787/
.venv/bin/python -m tgtg_jp demo --scenario blocked   # 403 on the 4th check → stops
.venv/bin/python -m tgtg_jp demo --scenario ratelimit # 429 → waits and recovers automatically
```

Only the API client is replaced in the demo. Polling, arrival tracking, error handling and the stock board are the same code as live mode.
Arrivals, sell-outs and restocks happen every 10 seconds, and the board refreshes every minute.

## Design

- **Arrival tracking**　Records when stock goes from "none" to "available" and clears the record when it sells out.
  Restocks and the next day's bags count as new arrivals; records are saved to a file, so they survive restarts.
- **Respecting access control**　On 401/403 it stops checking and shows the reason on the board (the board itself keeps running).
  It tells systemd that a human is needed via exit code 2, so it is not restarted automatically.
- **Gentle polling**　The interval is at least 60 seconds, with configurable random jitter and quiet night hours.
  429 uses exponential backoff; network errors are retried with stepped waits.
- **A web server without extra dependencies**　Served by the standard library's `ThreadingHTTPServer`. The monitor thread and web
  thread share state only by swapping an immutable `Status` object under a lock.
- **Safe defaults**　The board listens only on 127.0.0.1 by default; exposing it requires a password of 12+ characters (Basic auth).
  It sends security headers such as CSP and escapes all external data such as store names.
  Tokens are saved with permission 0600, and tokens or response bodies never appear in logs or errors.

```
tgtg_jp/
├── __main__.py   CLI (login / favorites / run / demo / test-notify)
├── config.py     loading and validating settings
├── client.py     API client, error classification, token storage
├── watcher.py    response parsing and arrival tracking (pure logic)
├── monitor.py    polling, backoff, quiet hours, shared state
├── web.py        stock board (HTML / JSON)
├── demo.py       fictional demo data and scenarios
└── notify.py     Discord webhook (optional)
```

## Tests

```bash
.venv/bin/pip install pytest
.venv/bin/python -m pytest -q
```

The TGTG API and Discord are mocked, so nothing external is contacted (only the web server tests listen on 127.0.0.1).
GitHub Actions runs the tests on Python 3.10 / 3.12.

## Live mode (reference)

For environments that can reach the API. As described above, in Japan it currently stops at the login step.

```bash
cp config.example.yaml config.yaml          # set your email
.venv/bin/python -m tgtg_jp login           # enter the PIN from the email
.venv/bin/python -m tgtg_jp favorites       # list favorites and item_ids
.venv/bin/python -m tgtg_jp run             # start monitoring and the stock board
```

To keep it running, register `deploy/tgtg-jp.service` with systemd. The board listens only inside the server,
so open it from your machine with `ssh -N -L 8787:127.0.0.1:8787 <server>`. To notify Discord, set the
`DISCORD_WEBHOOK_URL` environment variable.

> This uses an unofficial API and is not affiliated with TGTG. Automated access may violate the company's terms of service.

## License

GPL-3.0 (matching the license of the dependency tgtg-python)
