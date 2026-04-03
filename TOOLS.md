# TOOLS.md - 环境入口与非敏感配置

只记录会影响执行路径的环境事实，不记录密码、Token、`sshpass` 命令或 API 密钥。
凭据应在运行时从 SSH 配置、系统钥匙串、部署环境变量或用户当前指令中获取。

## 服务器资产速查

| 名称 | 地址 | 用户 | 端口 | 用途 |
|------|------|------|------|------|
| 鲸准 | 97.64.16.203 | root | 22 | IP代理 + OKX Trader + autorenew |
| A6 | 154.29.159.155 | root | 64628 | IP代理 V2 |
| 两只牛牛 | 93.179.114.142 | root | 22 | IP代理 V3 |
| Windows 测试机 | 100.124.53.9 | 9400 | 22 | OpenClaw 远程控制测试 |
| runtu MacBook Air | 192.168.1.230 | runtu | 22 | 本地开发机 |
| AnndeMacBook-Pro | 192.168.31.11 | macbookpro | 22 | 远程控制机 |
| weima Mac | 192.168.1.161 | weima | 22 | 远程办公机 |

## 连接原则

- 优先使用 SSH key、现有登录态或系统保存的凭据
- 连接失败先现场校验网络、端口、SSH 配置和钥匙串，不引用旧密码
- 涉及生产后台、管理口令、API 凭据时，改从运行时来源读取

## GitHub

- 用户名: `clawpaw-beep`
- 邮箱: `qq460593853@outlook.com`
- 认证前先做一次现场校验，例如 `gh auth status` 或当前 SSH 登录态检查

## 浏览器配置

- Chrome DevTools 调试端口: `9333`
- 调试 Profile: `~/.openclaw/browser/chrome-devtools-profile`
- MCP Server: `npx -y chrome-devtools-mcp@latest --browserUrl=http://127.0.0.1:9333`
- 自检: `curl -fsS http://127.0.0.1:9333/json/version`

## 代理配置

- xray 代理配置文件: `~/.openclaw/proxy.json`
- 使用前先现场读取配置，不在文档里重复保存敏感参数
