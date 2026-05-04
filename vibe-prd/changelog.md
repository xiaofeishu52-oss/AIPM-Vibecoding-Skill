# vibe-prd changelog

## v1.1.0 — 2026-05-04

### 封装层（skill 包标准化）

- ✅ 新增 `README.md`（包级，给人看的入口）
- ✅ 新增 `INSTALL.md`（安装 / 升级 / 卸载 / 分享指南）
- ✅ 新增 `LICENSE`（MIT 协议）
- ✅ 新增 `VERSION` 文件（1.1.0）
- ✅ 新增 `manifest.json`（机器可读的 skill 元数据）
- ✅ 新增 `docs/` 目录（相关资料）：
  - `methodology.md` — 设计哲学 + 5 条原则 + 为什么 4 道门
  - `glossary.md` — 30+ 术语表（中英对照）
  - `faq.md` — 19 个常见问题 + 实战反馈区
  - `references.md` — 参考文献 / 致谢 / 进一步阅读

### 用户反馈驱动的三项修复

#### 🔧 修复 1：补全 PRD 撰写流程
- 重写 `SKILL.md` §5：从"6 步线性流程"改为"5 阶段 4 道门"
  - 阶段 0：输入接收 + 上游确认（门 1）
  - 阶段 1：产品架构设计（门 2）
  - 阶段 2：PRD 模块撰写
  - 阶段 3：自查
  - 阶段 4：二次确认 + 冻结（门 3 + 门 4）
- 新增 §5.1「撰写中的重要纪律」
- `checklist.md` 顶部新增「流程纪律」检查项

#### 🔧 修复 2：示例策略改造（防止过精准）
- 新增 `examples/README.md` 总规则，强调"不要照抄内容"
- 新增 `examples/good/_skeleton/`：纯结构骨架，任意项目通用
- 新增 `examples/good/wechat-weekly-report/`：完全不同类型的案例（微信小程序周报，非 AI、简单工具）
  - 含 README + 00 + 01 + 02 + 03 + 04
- `examples/good/ai-roundtable/README.md` 顶部加显眼免责声明

#### 🔧 修复 3：触发词改窄到 vibe coding 场景
- 重写 `triggers.md`：
  - 强触发改为「A 组（PRD 信号）AND B 组（vibe coding 上下文信号）」
  - B 组关键词：vibe coding / Cursor / Claude Code / Windsurf / Cline 等
  - 项目目录信号：`.cursor/` / `.windsurf/` / `CLAUDE.md` / `.cursorrules`
  - 新增「错误启用的代价」章节，纪律：宁可错过弱触发，不要错误强触发
- 同步更新 `SKILL.md` §2

---

## v1.0 — 2026-05-04

### 初版发布
- ✅ SKILL.md：定义、触发、5 模块
- ✅ 5 个必写模块模板（00-04）
- ✅ 2 个可选模块模板（05 数据 / 06 评测）
- ✅ checklist.md：写完自查清单
- ✅ triggers.md：触发词
- ✅ decision-tree.md：项目类型 → 模块组合
- ✅ examples/good/：以 ai-roundtable 项目为 alpha 样本
- ✅ examples/bad/：3 个常见反例
  1. 单文件巨型 PRD
  2. 功能描述模糊
  3. 没有反目标

### 已知限制
- 决策树覆盖 5 种项目类型（W/I/A/M/D/C/B），可能未覆盖你的具体场景
- 评测体系模板偏 LLM Agent，CV / 推荐系统场景需扩展

## 路线图

### v1.1 候选
- [ ] 增加 examples/good/ 至少 2 个其他类型项目（小程序 / 内部工具）
- [ ] 决策树补充 B2B 企业级项目场景
- [ ] 增加 i18n 模块模板

### v2.0 候选
- [ ] 与 `engineering-cybernetics-audit` skill 联动：PRD 字段直接生成审计基线
- [ ] 与 `vertical-slice` skill 联动：04-acceptance.md 自动生成 MVP 切片
