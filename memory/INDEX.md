# Memory Index — 记忆索引

> **原则：给 Agent 一张地图，不是一本手册。**
> 每个项目只记状态和路径，细节去对应文件查。

---

## 项目状态

| 项目 | 状态 | 入口 | 上次查看 |
|------|------|------|---------|
| IP代理平台 | 正常运行（鲸准+牛牛在线） | `memory/projects/ip-proxy-platform.pool.md` | 2026-04-03 |
| OKX交易Bot | 实盘运行中，胜率50% | `memory/projects/okx-bot.pool.md` | 2026-04-03 |
| OpenClaw系统 | 升级到2026.4.2，正常 | `HEARTBEAT.md` | 2026-04-03 |
| 飞书集成 | 143权限，lark-cli正常 | — | 2026-04-03 |
| Outlook自动化 | 暂停（有Capt Solver待接） | `memory/projects/outlook-automation.pool.md` | 2026-03-28 |

---

## 工具与环境

| 工具 | 位置/命令 | 状态 |
|------|-----------|------|
| OpenClaw | `/opt/homebrew/lib/node_modules/openclaw/` | 2026.4.2 ✅ |
| lark-cli | `lark-cli version 1.0.0` | 正常 ✅ |
| 1Password | `op` CLI | 需验证 ✅ |
| Playwright | `/opt/homebrew/bin/playwright` | 正常 ✅ |
| pptxgenjs | `~/ppt-demo/node_modules/pptxgenjs` | 已装 ✅ |
| MiniMax Skills | `~/.agents/skills/` | 14个已装 ✅ |
| Impeccable Skills | `~/.agents/skills/` | 21个已装 ✅ |

---

## 服务器资产

| 名称 | 地址 | 端口 | 用途 | 状态 |
|------|------|------|------|------|
| 鲸准 | 97.64.16.203 | 22 | IP代理+OKX Trader | ✅ 在线 |
| A6 | 154.29.159.155 | 64628 | IP代理V2 | ⚠️ 待确认 |
| 两只牛牛 | 93.179.114.142 | 22 | IP代理V3 | ⚠️ 待确认 |
| Windows测试机 | 100.124.53.9 | 22 | 远程控制 | ❌ SSH超时 |

---

## Skills 目录

| Skill | 路径 | 用途 |
|-------|------|------|
| MiniMax全家桶 | `~/.agents/skills/minimax-*` | PPT/PDF/文档/多模态 |
| Impeccable | `~/.agents/skills/polish\|audit\|typeset...` | 前端设计技能 |
| Lark系列 | `~/.agents/skills/lark-*` | 飞书全家桶API |
| Browser Tools | `~/.openclaw/workspace/skills/` | 浏览器自动化 |

---

## 最近日志

| 日期 | 文件 | 主要内容 |
|------|------|---------|
| 2026-04-03 | `2026-04-03.md` | 今日对话记录 |
| 2026-04-03 | `2026-04-03-openclaw-upgrade.md` | OpenClaw升级记录 |
| 2026-04-01 | `2026-04-01.md` |  |
| 2026-03-30 | `2026-03-30.md` |  |

---

*最后更新：2026-04-03 01:17 CST*
