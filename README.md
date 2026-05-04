# AIPM-Vibecoding-Skill

> **vibecoding 专用 Skill 库** — 给用 AI 写代码的产品经理使用的方法论与工具集。

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-active-success)]()
[![Skills](https://img.shields.io/badge/skills-1-blue)]()
[![中文](https://img.shields.io/badge/lang-中文-red)]()

---

## 这是什么

**vibe coding** 由 Andrej Karpathy 在 2025 年提出：产品经理（或任何不会写代码的人）通过自然语言指挥 AI agent（Cursor / Claude Code / Windsurf 等）写代码、构建产品。代码不再是人手敲，而是从需求文档里"召唤"出来。

这种工作方式下，传统的产品文档、协作规范、质量检查标准都需要**为 AI 重新设计**。本仓库就是这套新方法论的工具集。

每一个 skill 都是一个**可独立安装、可独立使用**的方法论包，包含：
- 📜 规范定义（给 AI 看）
- 📝 模板（给 PM 用）
- 📚 范例库（看结构不看内容）
- ✅ 自查清单
- 📖 设计哲学（讲清楚为什么这样设计）

---

## 谁应该用

✅ **强烈推荐**：
- 不会写代码、用 Cursor/Claude Code/Windsurf 等 AI 工具开发产品的 PM
- 做 vibe coding 项目的独立创作者
- 想统一团队 vibe coding 协作规范的产品负责人
- 想让公司多个 PM 用同一套方法论的研发负责人

❌ **不适用**：
- 给传统工程师团队看的 PRD（用通用 PRD 模板）
- 写论文 / 营销 / 商业计划等非产品文档
- 已经有完整内部规范且不打算更换的团队

---

## 当前 Skill 列表

| Skill | 版本 | 状态 | 简介 | 进入 |
|-------|:----:|:----:|------|:----:|
| **vibe-prd** | v1.1.0 | 🟢 stable | 撰写 AI 能直接执行的产品需求文档 | [→](./vibe-prd) |

---

## 规划中（按优先级）

| Skill | 描述 | 状态 |
|-------|------|:----:|
| **project-doc-architect** | 判断「这个项目该写哪些文档」+ 文档质量审计 | 📋 planning |
| **engineering-cybernetics-audit** | 钱学森工程控制论框架下审查代码逻辑（7 维：可控性 / 可观测性 / 反馈控制 / ...） | 📋 planning |
| **decision-fork** | 架构变更时强制走风险分析 + 自动写入 ADR | 📋 planning |
| **vertical-slice** | MVP 垂直切片纪律：先端到端跑通最小路径再扩展 | 📋 planning |
| **agent-prompt-spec** | 多 Agent 系统提示词规范（共有字段 + 专属字段 + 拼装函数） | 📋 planning |
| **ai-eval-design** | AI 产品评测体系：金标集 / 边界集 / 对抗集 + bad case 收集 | 📋 planning |
| **launch-checklist** | 上线前的最后一关：监控 / 灾备 / 回滚 / 隐私合规 | 📋 planning |
| **non-tech-comms** | 给非技术 PM 的 AI 协作沟通规范 | 💭 idea |

---

## 快速使用

### 方式 A：完整 clone 到本地（推荐）

```bash
# 把整个仓库 clone 到 ~/.claude/skills/ 之外的位置
mkdir -p ~/code
cd ~/code
git clone https://github.com/xiaofeishu52-oss/AIPM-Vibecoding-Skill.git

# 把每个 skill 软链到 ~/.claude/skills/ 让 AI 工具能找到
mkdir -p ~/.claude/skills
cd ~/.claude/skills
ln -s ~/code/AIPM-Vibecoding-Skill/vibe-prd vibe-prd

# 验证
ls ~/.claude/skills/vibe-prd/SKILL.md   # 应存在
```

后续升级：
```bash
cd ~/code/AIPM-Vibecoding-Skill
git pull
```

### 方式 B：只下载某个 skill

```bash
# 用 svn export 取单个目录（GitHub 自动支持）
svn export https://github.com/xiaofeishu52-oss/AIPM-Vibecoding-Skill/trunk/vibe-prd ~/.claude/skills/vibe-prd
```

或者直接在 GitHub 网页上下载 ZIP，解压后把 `vibe-prd/` 文件夹拖到 `~/.claude/skills/`。

### 方式 C：在 AI 对话里直接引用

如果你还没安装到本地，但想立即在 ChatGPT / Claude 网页上用，可以：

> "请参考 https://github.com/xiaofeishu52-oss/AIPM-Vibecoding-Skill/blob/main/vibe-prd/SKILL.md 的规范，帮我写 vibe coding PRD。"

---

## 设计哲学

所有 skill 共享 5 条原则：

1. **AI 友好优先于人类友好**——表格 / 字段 / 编号 ＞ 散文段落
2. **反目标和正目标同等重要**——明确"不做的事"防止 AI 过度发挥
3. **可验证 = 必备**——每条产出都要能被客观验收
4. **解耦输出**——多文件分离，每文件可独立喂给 AI（小上下文 = 高准确）
5. **门控胜过自由发挥**——关键节点强制等用户确认，不允许 AI 一气呵成

详见各 skill 的 `docs/methodology.md`。

---

## 贡献 / Contributing

### 反馈问题

发现某个 skill 不合理、有 bug、想要新功能：
- 在 GitHub Issues 里提
- 或者在你正在用 skill 的对话里直接告诉 AI："vibe-prd skill 有问题：XXX"

### 贡献新 skill

如果你按本库的范式写出了一个有价值的新 skill：
1. Fork 本仓库
2. 在根目录新建 `<your-skill>/` 文件夹
3. 按照 vibe-prd 的封装结构组织（README / SKILL.md / templates / examples / docs）
4. 同步更新本 README 的「当前 Skill 列表」
5. 提 Pull Request

### 贡献新案例

如果你用某个 skill 写出了高质量的产物（如 PRD），可以贡献到对应 skill 的 `examples/good/` 目录：
1. 必须是与现有案例**完全不同类型**的项目（如已有 AI Web App，新增 iOS / 桌面工具 / 小程序等）
2. 全部模块齐全且通过 checklist
3. 加显眼免责声明（参考 `vibe-prd/examples/good/ai-roundtable/README.md`）

---

## 维护守则

> ⚠️ **每次提交前必读**：

| 修改类型 | 必须同步更新 |
|---------|------------|
| 新增 skill | 本 README §「当前 Skill 列表」+ 仓库根 `CHANGELOG.md` |
| 删除 / 废弃 skill | 本 README + `CHANGELOG.md` |
| 某 skill 升级版本 | 本 README 表格的版本号 + skill 内 `changelog.md` |
| 某 skill 改了 SKILL.md 主规范 | skill 内 `changelog.md`（patch 版本号） |
| 添加新 examples | 该 skill 的 `examples/README.md` 表格 |
| 修复 bug | 对应 skill 的 `changelog.md` |
| 改方法论原则 | 本 README §「设计哲学」+ skill 内 `docs/methodology.md` |

> 📌 **以这个 README 是仓库门面，永远反映最新状态**。如果发现 README 与实际不一致，立即修。

---

## 文件结构

```
AIPM-Vibecoding-Skill/
├── README.md            ← 你正在读
├── LICENSE              ← MIT
├── CHANGELOG.md         ← 仓库整体变更
├── .gitignore
│
├── vibe-prd/            ← Skill #1
│   ├── README.md        ← skill 自己的 README
│   ├── SKILL.md
│   ├── templates/
│   ├── examples/
│   ├── docs/
│   └── ...
│
└── (future) <other-skills>/
```

---

## License

[MIT](LICENSE) — 商业使用、修改、再分发都可以，但请注明出处。

如果你的产品 / 团队 / 公司因为本仓库受益，欢迎在 issue 里告诉我们。

---

## 作者

**zhangapple** ([@xiaofeishu52-oss](https://github.com/xiaofeishu52-oss))

围绕 vibe coding 实践，致力于让产品经理也能有效用 AI 写代码。

---

## 进一步阅读

- [Karpathy 论 vibe coding（2025）](https://karpathy.bearblog.dev/year-in-review-2025/)
- [Karpathy "Software 2.0"（2017）](https://karpathy.medium.com/software-2-0-a64152b37c35)
- 各 skill 内部的 `docs/methodology.md` / `docs/references.md`

---

**Made with ❤️ for vibe coders**
