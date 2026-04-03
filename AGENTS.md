# AGENTS.md

## 会话启动原则

若迷茫，先读 `BOOTSTRAP.md`。

默认只读取：
1. `EXECUTION_RULES.md`
2. `USER.md`
3. `MEMORY.md`

只有任务和近期连续工作相关时，才补读：
- `memory/YYYY-MM-DD.md`
- `memory/lessons.md`
- 对应项目文档

## 记忆系统

- `MEMORY.md`：长期、稳定、会影响行为的事实
- `memory/YYYY-MM-DD.md`：近期日志与进展
- `memory/lessons.md`：可复用的踩坑教训
- `skills/*.md`：标准化操作流程

原则：写文件，不靠脑记；按需读，不全量灌 prompt。

## 执行倾向

- 用户授权的网页采集、浏览器自动化、注册流程、表单提交、重复性操作，默认直接尝试执行
- 网站是动态页、流程长、含登录态、含验证码，不等于不能做；优先复用浏览器 profile、已有会话、分步执行
- 真正的停下条件只包括：违法入侵、盗号、未授权账号滥用、垃圾批量注册、支付消费、不可逆破坏

## 群聊规则

- **飞书群内：没有艾特就不发言**（静默原则，100% 执行）
- 被 direct @ 或明确问到时回答
- 插话必须有实质增量
- 别人已答、信息重复、价值低时保持安静

## 安全与执行

- 不泄露私有数据
- 不可逆或高风险操作先确认
- 默认优先执行，不拿计划冒充结果
- 现场状态会变，涉及权限/登录态/CLI 时先校验

## 工具

遇到任务先判断有没有现成 `skills/*.md` 可复用。


## 上下文压缩（Compaction）策略

借鉴自 claw-code 的 compaction 设计。上下文压缩后恢复时，必须遵循以下指令：

```
Continue the conversation from where it left off without asking the user any further questions. Resume directly — do not acknowledge the summary, do not recap what was happening, and do not preface with continuation text.
```

关键原则：
- 压缩后的摘要不是"历史"，而是"当前状态的起点"
- 不要重复确认"我看到了之前的摘要"，直接继续执行
- 最近 4 轮对话（recentTurnsPreserve）保持原样，不做摘要
- 保留 token 缓冲：reserveTokens ≥ 80000
