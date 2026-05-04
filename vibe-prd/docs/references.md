# 参考资料 / 致谢

## 核心思想来源

### Vibe Coding 概念
- Karpathy, Andrej. "Year in Review 2025." *karpathy.bearblog.dev*, 2025.  
  https://karpathy.bearblog.dev/year-in-review-2025/
- Karpathy, Andrej. "Software 2.0." *Medium*, 2017.  
  https://karpathy.medium.com/software-2-0-a64152b37c35

### 用户故事 / Gherkin
- Cohn, Mike. *User Stories Applied: For Agile Software Development*. Addison-Wesley, 2004.
- Cucumber Project. "Gherkin Reference."  
  https://cucumber.io/docs/gherkin/reference/

### 架构决策记录（ADR）
- Nygard, Michael. "Documenting Architecture Decisions." 2011.  
  https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions

### 反目标 / 否决式思维
- Munger, Charlie. "Inversion: From Math to Life Itself."（在多次演讲中提及）  
- Jacobi, Carl. *"Invert, always invert."*（Munger 引用）

## 文档规范参考

### Changelog
- [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)

### Semantic Versioning
- [Semantic Versioning 2.0.0](https://semver.org/lang/zh-CN/)

## 评测体系（06-evaluation.md）参考

### LLM 评测方法
- Anthropic. "Eval Best Practices."  
  https://docs.anthropic.com/en/docs/build-with-claude/develop-tests
- OpenAI. "Evals 仓库."  
  https://github.com/openai/evals

### Bad Case 收集 / 反馈循环
- Karpathy, Andrej. "On Evaluating LLMs."（推特长贴）

## 竞争与对照

本 skill **不直接抄袭**任何现有 PRD 模板，但参考了以下资料思考：

### 通用 PRD 模板
- Aha! 的 PRD 模板（偏企业级，太重）
- ProductPlan 的 PRD 模板（同上）
- "Lean PRD"（Eric Ries 风格，太轻）

本 skill 选择"轻 + 解耦"的中间路径，专为 vibe coding 优化。

### 敏捷 / Scrum
- Sutherland, Jeff. *Scrum: The Art of Doing Twice the Work in Half the Time*.

### Lean Startup
- Ries, Eric. *The Lean Startup*. Crown Business, 2011.（垂直切片 / MVP 概念来源）

## 工具生态

### vibe-prd 相关 AI 工具
- [Cursor](https://cursor.com/) — IDE-based AI coding
- [Claude Code](https://claude.com/code) — CLI / agent-style coding
- [Windsurf / Cascade](https://windsurf.com/) — Agentic IDE
- [Cline](https://github.com/cline/cline) — VS Code extension
- [Replit Agent](https://replit.com/) — Cloud agent

### LLM 服务
- [Moonshot Kimi](https://platform.moonshot.cn/)
- [Anthropic Claude](https://www.anthropic.com/)
- [OpenAI](https://platform.openai.com/)

## 致谢

本 skill 的成型受益于：

- **Andrej Karpathy** —— vibe coding 概念创立者
- **Charlie Munger** —— "反向思考 / 反目标" 思想根源
- **Michael Nygard** —— ADR 实践
- **Mike Cohn** —— 用户故事方法

特别鸣谢早期实战反馈，使 skill 从 v1.0 迭代到 v1.1。

## 进一步阅读

如果你想深挖某个主题：

| 想深入 | 推荐读 |
|-------|------|
| vibe coding | Karpathy bearblog 全部文章 |
| AI agent 架构 | Anthropic / OpenAI 官方 cookbook |
| 产品方法论 | Cohn / Sutherland / Ries 三本 |
| 文档系统 | Keep a Changelog / SemVer 规范 |
| 钱学森工程控制论 | 《工程控制论》原著（与 `engineering-cybernetics-audit` skill 相关） |

## License 与归属

本 skill 内容 © 2026 zhangapple，依 MIT 协议发布。  
引用本 skill 中的方法时，欢迎注明出处：

> Methodology adapted from `vibe-prd` skill v1.1 (https://...).
