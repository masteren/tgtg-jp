# tgtg-jp

[日本語](README.md) | [English](README.en.md) | **中文**

[![test](https://github.com/masteren/tgtg-jp/actions/workflows/test.yml/badge.svg)](https://github.com/masteren/tgtg-jp/actions/workflows/test.yml)

定期检查减少食物浪费的应用 [Too Good To Go](https://www.toogoodtogo.com/ja)（下称 TGTG）中收藏的店铺，
把「惊喜袋」的库存汇总到一个页面的**库存看板**上的个人工具。
不自动购买，由本人在官方应用里下单。

<p>
  <img src="docs/board-light.png" alt="库存看板（浅色模式）" width="260">
  <img src="docs/board-dark.png" alt="库存看板（深色模式）" width="260">
  <img src="docs/board-stopped.png" alt="被拒绝访问后停止时的显示" width="260">
</p>

从左到右：库存看板（浅色／深色），以及被拒绝访问后停止检查时的显示。
图片全部是演示模式的虚构数据。

## 现状与调查结果（2026 年 10 月）

**目前在日本，正式模式无法获取库存。** 工具会检测到这一情况并安全停止。

| 检查内容 | 结果 |
| --- | --- |
| 登录应用 API | 云服务器（东京）和家里网络都返回 HTTP 403 |
| 403 的原因 | 官方应用通过内置的 DataDome SDK 验证设备，并在请求中带上验证凭证（Cookie），脚本没有这个凭证 |
| 无需登录的公开页面 | 海外版网站有各店铺的库存页面，日本版网站上没有找到；分享链接只是应用下载引导 |

依赖库 tgtg-python 有生成设备信息、获取 DataDome Cookie 的功能。
这属于绕过反爬机制，所以本工具**有意禁用**了这一功能（`tgtg_jp/client.py`）。
既然没有不绕过就能用的途径，被拒绝访问就停止，是本工具的设计规格。
库存通知请使用官方应用中收藏店铺的通知功能。

## 演示

不需要登录和配置文件，用虚构的东京店铺数据运行与正式模式相同的代码。

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m tgtg_jp demo                      # http://localhost:8787/
.venv/bin/python -m tgtg_jp demo --scenario blocked   # 第 4 次检查返回 403 → 停止
.venv/bin/python -m tgtg_jp demo --scenario ratelimit # 429 → 等待后自动恢复
```

演示只替换了 API 客户端。轮询、上架跟踪、错误处理和库存看板都是与正式模式相同的代码。
每 10 秒发生一次上架、售罄或补货，看板每分钟自动刷新。

## 设计

- **跟踪上架**　记录库存从「无」变成「有」的时间，售罄后清除记录。
  补货和第二天的商品按新上架处理；记录保存在文件里，重启后也不会丢失。
- **尊重访问控制**　收到 401/403 就停止检查，并在看板上显示原因（看板本身继续显示）。
  通过退出码 2 告诉 systemd 需要人工处理，不会自动重启。
- **克制的轮询**　间隔限制在 60 秒以上，可设置随机抖动和夜间静默时段。
  429 使用指数退避，网络错误分阶段等待后重试。
- **不增加依赖的 Web**　用标准库的 `ThreadingHTTPServer` 提供页面。监控线程和 Web 线程之间
  只通过在锁内替换不可变对象 `Status` 来共享状态。
- **安全的默认值**　看板默认只监听 127.0.0.1，对外公开必须设置 12 位以上的密码（Basic 认证）。
  加上 CSP 等安全响应头，店铺名等外部数据全部转义。
  令牌以 0600 权限保存，日志和错误信息中不输出令牌和响应正文。

```
tgtg_jp/
├── __main__.py   命令行（login / favorites / run / demo / test-notify）
├── config.py     读取并校验配置
├── client.py     API 客户端、错误分类、令牌保存
├── watcher.py    解析响应与跟踪上架（纯逻辑）
├── monitor.py    轮询、退避、静默时段、共享状态
├── web.py        库存看板（HTML / JSON）
├── demo.py       演示用虚构数据和场景
└── notify.py     Discord Webhook（可选）
```

## 测试

```bash
.venv/bin/pip install pytest
.venv/bin/python -m pytest -q
```

TGTG API 和 Discord 都用 mock 替换，不会连接外部（只有 Web 服务器的测试会监听 127.0.0.1）。
GitHub Actions 在 Python 3.10 / 3.12 上运行测试。

## 正式模式（参考）

适用于能访问 API 的环境。如上所述，目前在日本会在登录阶段停止。

```bash
cp config.example.yaml config.yaml          # 设置 email
.venv/bin/python -m tgtg_jp login           # 输入邮件里的 PIN
.venv/bin/python -m tgtg_jp favorites       # 显示收藏店铺和 item_id
.venv/bin/python -m tgtg_jp run             # 开始监控和库存看板
```

需要常驻时，把 `deploy/tgtg-jp.service` 注册到 systemd。看板只在服务器内部监听，
用 `ssh -N -L 8787:127.0.0.1:8787 <服务器>` 从本机打开。需要 Discord 通知时，设置环境变量
`DISCORD_WEBHOOK_URL`。

> 本工具使用非官方 API，与 TGTG 公司无关。自动访问可能违反该公司的使用条款。

## 许可证

GPL-3.0（与依赖库 tgtg-python 的许可证一致）
