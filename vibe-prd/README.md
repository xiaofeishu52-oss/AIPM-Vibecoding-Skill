# vibe-prd

> **撰写「AI 能直接执行」的产品需求文档**——给用 Cursor / Claude Code / Windsurf 等 AI agent 写代码的产品经理使用的 skill 包。

[![Version](https://img.shields.io/badge/version-1.1.0-blue)]() [![License](https://img.shields.io/badge/license-MIT-green)]() [![Status](https://img.shields.io/badge/status-stable-success)]()

---

## 这是什么

一个可复用的 PRD 撰写方法论 + 模板 + 范例库 + 自查清单。核心不同：

| 传统 PRD | Vibe Coding PRD |
|---------|----------------|
| 写给工程师看 | **写给 AI agent 看** |
| 一份长文档 | **多文件解耦** |
| 自然语言段落 | 表格 / 字段 / 编号 |
| 「做什么」 | **「做什么 + 不做什么 + 怎么算做对了」** |

## 谁应该用

✅ **强烈推荐**：
- 用 Cursor / Claude Code / Windsurf / Cline 等 AI 工具构建产品的产品经理
- 不熟悉代码、靠自然语言指挥 AI 实现产品的非技术用户
- 公司内多个 PM 想统一 vibe coding 的协作规范

❌ **不适用**：
- 给传统工程师团队的 PRD（他们不需要这种结构）
- BRD / MRD / 调研报告（这是 PRD 的上游材料）
- 给老板看的产品介绍 / 营销文档

## 5 分钟上手

```bash
# 1. 这个 skill 已安装在你的 ~/.claude/skills/vibe-prd/

# 2. 在你的项目目录里
mkdir -p docs/prd
cp ~/.claude/skills/vibe-prd/templates/*.md docs/prd/

# 3. 让 AI（Claude Code / Cursor / 等）参考本 skill 帮你填
#    AI 看到关键词「vibe coding」「我要用 AI 做 X」会自动启用
```

或者直接在对话里跟 AI 说：

> "我要用 Cursor 做一个 [项目名]，请按 vibe-prd skill 的 5 阶段流程帮我写 PRD。"

AI 会按 5 阶段 4 道门走：上游确认 → 架构设计 → 模块撰写 → 自查 → 二次确认。

## 5 个必写模块

| # | 文件 | 作用 |
|---|------|------|
| 0 | `00-overview.md` | 目标与反目标 |
| 1 | `01-users.md` | 用户与核心场景 |
| 2 | `02-features.md` | 功能契约 |
| 3 | `03-tech.md` | 技术约束与决策 |
| 4 | `04-acceptance.md` | 验收 + MVP 切片 |

可选：
- `05-data.md`（数据复杂时）
- `06-evaluation.md`（AI 项目）

## 包内容速览

| 路径 | 你需要看吗 |
|------|----------|
| `README.md`（本文件） | ✅ 第一站 |
| `INSTALL.md` | 🟡 安装 / 升级 / 分享时 |
| `SKILL.md` | 🟡 想理解工作机制时 |
| `templates/` | ✅ 写 PRD 时用这里起手 |
| `examples/good/` | 🟡 看结构参考（**不要照抄内容**） |
| `examples/bad/` | ✅ 看反例避坑 |
| `checklist.md` | ✅ 写完自查 |
| `triggers.md` | 🟢 给 AI 看的，人不用读 |
| `decision-tree.md` | 🟢 给 AI 看的 |
| `docs/methodology.md` | 🟡 想懂"为什么这样设计" |
| `docs/glossary.md` | 🟡 术语表 |
| `docs/faq.md` | ✅ 用之前先扫一眼 |
| `docs/references.md` | 🟢 进一步阅读 |

## 设计哲学

> 详见 [`docs/methodology.md`](docs/methodology.md)

简版：
1. **AI 友好优先于人类友好**（结构 > 散文）
2. **反目标和正目标同等重要**（防 AI 过度发挥）
3. **可验证 = 必备**（每条需求都要能验收）
4. **解耦输出**（一个文件一个职责，互不污染上下文）
5. **门控胜过自由发挥**（4 道门防止 AI 自作主张）

## 与其他 skill 的关系

```
brainstorming
   ↓
project-doc-architect ←─ 决定要写哪些文档
   ↓
【vibe-prd】          ←─ 你在这里
   ↓
vertical-slice        ←─ 决定 MVP 怎么切
   ↓
agent-prompt-spec     ←─ AI 项目才需要
   ↓
engineering-cybernetics-audit
```

> 上述部分 skill 仍在规划，会逐步发布。

## 分享给同事

完整方法见 [`INSTALL.md`](INSTALL.md)。简版：
1. 把整个 `vibe-prd/` 文件夹拷给同事
2. 同事放到 `~/.claude/skills/vibe-prd/`
3. 同事的 AI 工具自动识别启用

## 版本

当前 **v1.1.0**。版本历史见 [`changelog.md`](changelog.md)。

## License

[MIT](LICENSE)

## 反馈与贡献

发现 skill 的问题、想加新案例、想优化流程？

- 发现 bug → 在你下次用本 skill 时直接告诉 AI："vibe-prd skill 有问题：XXX"，让 AI 帮你打补丁
- 加新案例 → 把高质量 PRD 放到 `examples/good/<your-case>/`，遵循 `examples/README.md` 规则
- 重大改动 → 改 SKILL.md 时同步更新 `changelog.md`

---

**Made for vibe coding · 让产品经理用得起 AI 写代码**
