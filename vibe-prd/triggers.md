# 触发词清单

> ⚠️ 本 skill **仅服务于 vibe coding 场景**——产品经理通过自然语言指挥 AI agent 写代码构建产品。
> 传统给工程师团队看的 PRD **不属于本 skill 范围**，应使用 `prd-development`（如已安装）或其他通用 PRD skill。

---

## 强触发条件（满足任一即启用）

必须**同时满足 A 组任一 + B 组任一**，才视为强触发：

### A 组：产品需求信号
- "写 PRD"、"产品需求文档"、"产品规格"
- "立项"、"项目立项"、"我要做一个 [X]"
- "需求文档"、"产品文档"、"PRD 模板"

### B 组：vibe coding 上下文信号（**关键，缺这条就不触发**）
- 出现关键词：`vibe coding` / `vibe code` / `AI coding`
- 出现工具名：`Cursor` / `Claude Code` / `Windsurf` / `Cascade` / `Cline` / `Copilot Workspace` / `Replit Agent`
- 出现意图："让 AI 写代码"、"AI 实现"、"AI 帮我做"、"AI agent 开发"、"AI 自动开发"
- 项目目录已存在 `.cursor/` 或 `.windsurf/` 或 `CLAUDE.md` 或 `.cursorrules`
- 用户明确表示"我不会写代码，要 AI 帮我做"

---

## 弱触发（必须先询问用户后再决定）

满足以下任一信号，**不要自动启用**，先用 1 句话问用户：

> "你写这份 PRD 是用来给 AI agent（Cursor/Claude Code 等）直接实施的吗？  
> ✅ 是 → 我用 `vibe-prd` skill 帮你；  
> ❌ 否，是给工程师团队看的 → 用通用 PRD 模板。"

弱触发信号：
- 仅有 A 组信号但无 B 组（如纯说"写 PRD"，未提工具或上下文）
- 用户在新建项目目录但目录里既无 `.cursor/` 也无 `CLAUDE.md`
- 用户问"我应该怎么写需求文档"
- 用户描述需求超过 200 字且未结构化

---

## 一定不要启用本 skill

| 场景 | 原因 | 应当调用的 skill |
|------|------|-----------------|
| 用户在写 BRD / MRD / 商业计划 | 这是 PRD 的上游 | `project-doc-architect` |
| 用户在做用户调研 | 这是上游 | `customer-research` |
| 用户在写技术方案 / API 设计 | 不是 PRD | `tech-design`（如已建） |
| 用户在改代码 / 调试 | 不是文档阶段 | `engineering-cybernetics-audit` |
| 用户在做架构变更 | 是决策不是写 PRD | `decision-fork` |
| 用户在 review 他人的 PRD | 是审计不是撰写 | `prd-review` 或 `vibe-prd checklist.md` 单独使用 |
| 用户写"给老板看的产品介绍" | 是营销文档 | 不属本 skill |
| 用户写技术博客 / 文章 | 不属本 skill | - |

---

## 上下文识别（自动判断）

启用前优先扫描项目目录与对话历史：

| 信号 | 强度 |
|------|------|
| 项目根有 `.cursor/` 或 `.cursorrules` | 强 |
| 项目根有 `.windsurf/` 或 `windsurf_deployment.yaml` | 强 |
| 项目根有 `CLAUDE.md` | 强 |
| 用户最近 5 条消息提到 "AI 写"、"AI 实施"、"agent 帮" | 强 |
| 项目有 `package.json` 但无 `.git/` | 中（典型 vibe coding 痕迹） |
| 用户对话里提到"我不懂代码" | 中 |

如果**无任何强信号**，即使用户说"写 PRD"，也按弱触发处理（先问一句）。

---

## 已存在 PRD 的处理

如果用户的项目目录已存在 `docs/prd/`：

| 状态 | 行为 |
|------|------|
| 完整且 README 标注 🟢 已冻结 | **不启用**，提醒用户走 ADR 流程 |
| 完整但 🟡 编写中 | 启用，但跳到对应阶段 |
| 部分文件缺失 | 启用，**只补缺失模块**，已存在的不动 |
| 仅有单文件 `docs/PRD.md`（传统格式） | 启用，先问用户是否迁移到解耦格式 |

---

## 链式触发（完成本 skill 后建议）

完成 vibe-prd 后，主动建议下一步 skill：
- → `project-doc-architect`：审查整体文档完备性
- → `vertical-slice`：决定 MVP 第一刀切哪
- → `agent-prompt-spec`（仅 AI 项目）：写 system prompt
- → `engineering-cybernetics-audit`：实施开始后做工程审计

---

## 错误启用的代价

如果在以下场景错误启用本 skill：
- 给传统团队的 PRD → 团队看到结构化字段会觉得"过度形式化"，反弹
- 给营销文档 → 反目标和功能契约这类字段不适用
- 在 BRD 阶段 → 倒逼用户做未到时机的决策，伤害项目

→ 所以**宁可错过弱触发，也不要错误强触发**。
