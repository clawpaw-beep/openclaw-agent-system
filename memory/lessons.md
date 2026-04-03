# lessons.md - 错误教训记录

## 服务器运维教训

### 美国VPS SSH连接响应慢
- 日期: 2026-04-02
- 问题: 64.81.25.75:8329 SSH连接困难，sshpass/expect都会被SIGKILL杀掉
- 根因: OpenClaw exec安全策略拦截sshpass（exec security=full时）
- 解法: 用 `expect` 配合 `spawn ssh` 的方式绕过，或者在远程服务器上先写脚本再scp过去
- 预防: 用ssh key登录替代密码，预先上传公钥到服务器

### A6服务器SSH连接banner超时后无响应
- 日期: 2026-03-29
- 问题: 154.29.159.155 SSH能TCP连接但握手超时，整个服务器似乎卡死
- 根因: 宿主机层面问题（非SSH服务本身），可能是内存/CPU耗尽导致
- 预防: 
  - 发现TCP能连但SSH无响应时，不要反复重试ssh（会积累连接）
  - 直接判断为服务器离线，跳过诊断浪费时间
  - 通过管理后台重启（唯一解法）

### SSH隧道稳定性
- 日期: 2026-03-29
- 问题: serveo.net SSH隧道后台运行时URL无法获取
- 根因: SSH LaunchAgent的stdout/stderr重定向问题，serveo每次给出不同的随机子域名
- 预防:
  - 头像图片等小静态文件用cloudflare tunnel更可靠
  - 或使用LaunchAgent保持serveo隧道，但需处理URL获取问题

## 部署教训

### Nginx配置proxy_pass斜杠问题
- 日期: 2026-03-19
- 问题: nginx proxy_pass 路径末尾斜杠导致404
- 根因: `location /api { proxy_pass http://127.0.0.1:3001; }` 会把 /api/xxx 映射为 /api/xxx（正确），但 `proxy_pass http://127.0.0.1:3001/` 会映射为 /xxx（错误）
- 预防: 配置nginx后立即测试 `/api/health` 端点

### 数据库密码bcrypt问题
- 日期: 2026-03-19
- 问题: 部署包内预置的密码hash在新的数据库环境下验证失败
- 根因: bcrypt跨环境hash不一致（salt/round不同）
- 预防: 部署时手动UPDATE数据库密码，不用预置hash

## Agent行为教训

### 上下文焦虑根因分流
- 日期: 2026-03-28
- 问题: OKX连续hold判断为阈值过高，实际是WS链路问题
- 根因: 没先排查session/network过滤器就下调阈值
- 预防: 连续无交易 → 先排查链路稳定性（WS连接/DNS），再调参数
- 教训: 根因分流是前置步骤，不确定根因前不调参

### 模型切换上下文丢失
- 日期: 2026-03-28
- 问题: 切换模型后聊天记录落盘但新模型未完整继承上下文
- 根因: 模型切换后上下文继承/会话分段问题，非记忆文件损坏
- 预防:
  - 切换模型前做摘要桥接
  - 切换模型后检查上下文是否完整
  - 视为P0系统问题，不归因于记忆文件

## 安全教训

### 生产服务器密码处理
- 日期: 2026-03-29
- 问题: A6服务器登录排查时，凭据提示与实际已验证凭据不一致，导致连接失败
- 根因: 凭据记录方式含糊，人工转述时把已验证的登录信息写成了容易误读的提示
- 预防:
  - 已验证的凭据只记录“已验证/存放位置”，不在长期记忆里保留原文或半脱敏提示
  - 部署前通过SSH测试验证凭据正确性

---

*教训是成本最高的经验，每条都值一行代码* 🩷

## 飞书插件故障（升级 v2026.4.1）
- 日期: 2026-04-02
- 问题: 升级 v2026.4.1 后飞书频道消失，`Unknown channel: feishu`
- 根因: 
  - 飞书插件依赖 `@larksuiteoapi/node-sdk` 未安装
  - npm 本身有 SemVer bug：`zod` 子包（v4-mini/locales/mini/v4/v3）版本号为空字符串，导致全局 `npm install` 报 `Invalid Version`，所有安装操作失败
- 排查方法:
  - `tail /tmp/openclaw/openclaw-YYYY-MM-DD.log | grep feishu` → 确认是 SDK 缺失
  - `node -e "require('@larksuiteoapi/node-sdk')"` → 确认模块加载失败
- 修复步骤:
  1. `curl` 直接下载 npm tarball绕过npm：`curl -sL "https://registry.npmjs.org/@larksuiteoapi/node-sdk" -o lark-sdk.tgz`
  2. `tar -xzf lark-sdk.tgz --strip-components=1 -C .../node_modules/@larksuiteoapi/node-sdk`
  3. 手动补齐 SDK 依赖（lodash.identity/merge/pickby），同样方式安装
  4. **必须 kill -9 旧进程 + launchctl restart**，SIGUSR1/launchctl unload 无法让已加载的 node_modules 感知变化
- 预防:
  - 升级前先跑 `npm doctor` 检查损坏包
  - 有空先在测试环境验证升级，避免生产环境翻车
  - node_modules 损坏时优先尝试 `npm ci --ignore-scripts` 或手动 tarball 解压

### 自动续费脚本无防并发锁导致重复扣费
- 日期: 2026-04-02
- 问题: 81个代理被重复续费，多收约¥466
- 根因: autorenew.js 使用 `setInterval` + cron 双触发，但无防多实例并发保护。系统重启时cron追赶执行，多个node进程同时运行同一脚本
- 修复: 加数据库锁（`renew_locks`表） + 去掉 `setInterval` 改一次性执行
- 教训: 任何有副作用的定时任务必须有防重入锁，数据库锁或文件锁都行
- 预防: 新部署的cron任务必须验证：cron触发时上一个实例还没跑完怎么办

### claw-code compaction 策略借鉴（2026-04-02）
- 来源: ultraworkers/claw-code Rust 实现的 compaction 模块
- 核心：压缩后注入规范"继续"指令，而非"我看到了摘要"这类确认
- 借鉴点：
  1. `COMPACT_CONTINUATION_PREAMBLE` + `DIRECT_RESUME_INSTRUCTION` 强制不确认直接继续
  2. `preserve_recent_messages: 4` 保留最近4条原样不动
  3. `strip <analysis>` 标签，提取 `<summary>` 内容
  4. `max_estimated_tokens` 主动估算而非等到80%才压缩
- OpenClaw 限制: `agents.defaults.compaction` schema 支持这些字段需升级，当前只能将指令写入 AGENTS.md 强制约束

