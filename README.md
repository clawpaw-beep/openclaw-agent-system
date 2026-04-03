# OpenClaw Agent — 记忆与工作流系统

> 小爪（吴旭）的 OpenClaw 个人助理配置仓库。
> 涵盖记忆系统、自我修复运营规范、Skills 合集。

---

## 目录结构

```
.
├── AGENTS.md              # Agent 行为规范（启动原则 + 群聊规则）
├── BOOTSTRAP.md           # 启动最小集读取顺序
├── EXECUTION_RULES.md     # 硬执行标准
├── HEARTBEAT.md           # 自动巡检 + Self-Healing 规范 (v2.2)
├── MEMORY.md              # 长期记忆最小集
├── SOUL.md                # 人格设定
├── USER.md                # 用户偏好
├── TOOLS.md               # 环境入口（服务器/工具/端口）
├── memory/
│   ├── INDEX.md           # 记忆地图（项目状态/工具/服务器索引）
│   ├── subagent-context-guide.md  # Sub-Agent 递减上下文原则
│   ├── lessons.md         # 踩坑经验教训
│   └── projects/          # 项目记忆池（不公开）
└── skills/               # Skills 合集（按需安装）
```

---

## 核心特性

### 记忆系统（结构化索引）
- 启动只读最小集（`BOOTSTRAP.md` → `EXECUTION_RULES` → `USER` → `MEMORY`）
- `memory/INDEX.md` 作为地图入口，按需读取，不全量灌
- 遵循「给地图，不给手册」原则

### Self-Healing 运营
- **Cron Job 失败**：失败 → 重试1次 → 成功记录"自愈" → 3次失败才告警
- **服务离线**：自动尝试 PM2 重启 → 重启失败才通知
- 规则详见 `HEARTBEAT.md`

### Sub-Agent 递减上下文
- 借鉴 OpenAI Harness Engineering 经验
- 简单任务直接给指令，复杂任务才读文件
- 详见 `memory/subagent-context-guide.md`

---

## 安装 Skills

```bash
# MiniMax AI Skills（14个：PPT/PDF/文档/多模态）
npx skills add https://github.com/MiniMax-AI/skills -y -g

# Impeccable 设计技能（21个：/polish /audit /typeset 等）
git clone --depth=1 https://github.com/pbakaus/impeccable.git /tmp/impeccable
cp -r /tmp/impeccable/source/skills/* ~/.agents/skills/
```

---

## GitHub

- 用户：`clawpaw-beep`
- 邮箱：`qq460593853@outlook.com`
