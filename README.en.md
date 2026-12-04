# tgtg-jp

[日本語](README.md) | **English** | [中文](README.zh-CN.md)

[![test](https://github.com/masteren/tgtg-jp/actions/workflows/test.yml/badge.svg)](https://github.com/masteren/tgtg-jp/actions/workflows/test.yml)

A personal tool that gathers stock for favorite stores on [Too Good To Go](https://www.toogoodtogo.com/ja) onto a single-page **stock board**. Purchases are made in the official app.

<p>
  <img src="docs/board-light.png" alt="Stock board (light)" width="260">
  <img src="docs/board-dark.png" alt="Stock board (dark)" width="260">
  <img src="docs/board-stopped.png" alt="Board after stopping on an access denial" width="260">
</p>

## Status

In Japan the app API returns HTTP 403 because of bot protection (DataDome), so live mode can't fetch stock. The tool doesn't bypass it; it stops safely on a 403. Demo mode runs the same code.

## Demo

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m tgtg_jp demo                      # http://localhost:8787/
.venv/bin/python -m tgtg_jp demo --scenario blocked   # 403 → stops
```

## Design

- Tracks new arrivals and keeps records across restarts
- Stops checking on 401/403 and tells systemd not to restart it
- Polls no more often than every 60 s; exponential backoff on 429
- Listens on 127.0.0.1 by default; exposing it requires Basic auth

Tests: `pytest` (API and Discord are mocked), run on Python 3.10 / 3.12 in GitHub Actions.

> Uses an unofficial API and is not affiliated with TGTG.

## License

GPL-3.0
