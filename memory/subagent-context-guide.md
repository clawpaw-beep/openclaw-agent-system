# Sub-Agent 上下文递减原则

> 借鉴 OpenAI "情境是一种稀缺资源" 经验。

## 核心原则

每次给 Sub-Agent 的 context 要「递减」：
- 第一次给最多，但不塞满
- 后续每次只补充增量，不重复已给的信息
- 保留 token 缓冲

---

## 递减层级（按任务复杂度）

### Level 1 — 简单指令（< 5步）
```
直接给任务 + 交付标准
不需要读任何文件
```

### Level 2 — 中等任务（5~15步）
```
只读：
- EXECUTION_RULES.md（若涉及CLI/权限）
- MEMORY.md（若涉及服务器/账号）

本次任务所需的最小 context
```

### Level 3 — 复杂任务（> 15步 / 跨系统）
```
读取顺序（按需，不全量）：
1. MEMORY.md — 长期配置
2. memory/projects/<relevant>.pool.md — 项目状态
3. memory/lessons.md — 踩过的坑
4. skills/<relevant>.md — 操作 SOP

完成后 → 写 memory/YYYY-MM-DD.md 记录进展
```

---

## 递减示例

### ❌ 错误：大满灌
```
你是一个AI助手，用户让我部署IP代理系统到服务器...
[这里塞了200行历史记录和所有技术细节]
现在请执行以下操作...
```

### ✅ 正确：渐进披露
```
任务：部署 IP代理系统 到 97.64.16.203
交付物：PM2 显示 ip-proxy-system online
验证方式：curl http://97.64.16.203:3001/health 返回 200

背景（按需）：
- 服务器已通（上次 2026-04-03 确认）
- 部署脚本在 ~/deploy/ip-proxy.sh
- 需要先看 memory/projects/ip-proxy-platform.pool.md 的最新配置

执行，完成后写 memory/2026-04-04.md
```

---

## 保留 Token 缓冲

| 任务类型 | reserveTokens 下限 |
|---------|------------------|
| 简单查询/操作 | 80,000 |
| 中等任务（5~15步） | 100,000 |
| 复杂任务（>15步/多系统） | 120,000 |
| 压缩前最后兜底 | 150,000 |

---

## Sub-Agent 任务完成后必须做的事

1. **写 memory/YYYY-MM-DD.md**：记录做了什么、结果、下一步
2. **判断是否要写 SKILL**：新类型任务 → 沉淀到 skills/
3. **不把关键结论只留在对话里**：写到文件才算记着

---

*基于 OpenAI Harness Engineering 经验：情境是一种稀缺资源，不要用满，要按需递减。*
