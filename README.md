# tgtg-jp

**日本語** | [English](README.en.md) | [中文](README.zh-CN.md)

[![test](https://github.com/masteren/tgtg-jp/actions/workflows/test.yml/badge.svg)](https://github.com/masteren/tgtg-jp/actions/workflows/test.yml)

[Too Good To Go](https://www.toogoodtogo.com/ja) のお気に入り店舗の在庫を 1 ページの**在庫ボード**にまとめる個人用ツール。購入は公式アプリで行う。

<p>
  <img src="docs/board-light.png" alt="在庫ボード（ライトモード）" width="260">
  <img src="docs/board-dark.png" alt="在庫ボード（ダークモード）" width="260">
  <img src="docs/board-stopped.png" alt="アクセス拒否で停止したときの表示" width="260">
</p>

## 現状

日本ではアプリ用 API がボット対策（DataDome）で HTTP 403 を返すため、本番モードでは在庫を取得できない。回避はせず、403 を受けたら安全に停止する設計にしている。デモモードで同じコードを動かせる。

## デモ

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m tgtg_jp demo                      # http://localhost:8787/
.venv/bin/python -m tgtg_jp demo --scenario blocked   # 403 → 停止
```

## 設計

- 入荷を追跡し、再起動しても記録を保持
- 401/403 で確認を止め、systemd に自動再起動させない
- 60 秒以上の間隔、429 は指数バックオフ
- 既定は 127.0.0.1 のみで待ち受け、外部公開には Basic 認証が必須

テスト：`pytest`（API と Discord はモック）。GitHub Actions で Python 3.10 / 3.12 を実行。

> 非公式 API を利用しており、TGTG とは無関係です。

## ライセンス

GPL-3.0
