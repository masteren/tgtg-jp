# tgtg-jp

[日本語](README.md) | [English](README.en.md) | **中文**

[![test](https://github.com/masteren/tgtg-jp/actions/workflows/test.yml/badge.svg)](https://github.com/masteren/tgtg-jp/actions/workflows/test.yml)

把 [Too Good To Go](https://www.toogoodtogo.com/ja) 收藏店铺的库存汇总到一个页面的**库存看板**的个人工具。购买在官方应用里完成。

<p>
  <img src="docs/board-light.png" alt="库存看板（浅色）" width="260">
  <img src="docs/board-dark.png" alt="库存看板（深色）" width="260">
  <img src="docs/board-stopped.png" alt="被拒绝访问后停止时的显示" width="260">
</p>

## 现状

在日本，应用 API 会因反爬机制（DataDome）返回 HTTP 403，正式模式拿不到库存。工具不做绕过，收到 403 就安全停止。演示模式可以运行同一套代码。

## 演示

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m tgtg_jp demo                      # http://localhost:8787/
.venv/bin/python -m tgtg_jp demo --scenario blocked   # 403 → 停止
```

## 设计

- 跟踪上架，重启后记录不丢
- 收到 401/403 就停止检查，不让 systemd 自动重启
- 轮询间隔不低于 60 秒，429 用指数退避
- 默认只监听 127.0.0.1，对外公开必须设置 Basic 认证

测试：`pytest`（API 和 Discord 都是 mock），GitHub Actions 在 Python 3.10 / 3.12 上运行。

> 使用非官方 API，与 TGTG 公司无关。

## 许可证

GPL-3.0
