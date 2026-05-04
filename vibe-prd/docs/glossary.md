# 术语表

> 按字母 + 拼音排序。新人开 skill 前先扫一眼，避免一边写一边查。

## A

### ADR（Architecture Decision Record）
架构决策记录。每个重大架构选择留一份简短记录：背景、选项、决定、后果。  
PRD 冻结后，新决策走 ADR 而不是直接改 PRD。  
源自 Michael Nygard 的实践。

### Anti-Goals（反目标）
**vibe-prd 核心概念**。明确"不做的事"，每条带"为什么不做"。防止 AI 过度发挥。  
位置：`00-overview.md` §3。

## B

### BRD（Business Requirement Document）
商业需求文档。PRD 的上游。回答："为什么要做这个产品？商业价值在哪？"  
**不属本 skill 范围**——本 skill 只管 PRD 这层。

## D

### DoD（Definition of Done）
完成定义。一个功能 / 项目"算做完了"的客观标准清单。  
位置：`04-acceptance.md` §5。

## F

### Feature Contract（功能契约）
本 skill 对功能描述的强制格式：**触发 → 输入 → 行为 → 输出 → 异常**五段式。  
区别于传统的散文式功能描述。

## G

### Gate（门 / 门控）
**vibe-prd 核心概念**。撰写流程中的强制确认节点，必须等用户显式回复才能进入下一阶段。共 4 道：  
- 门 1：上游确认  
- 门 2：架构设计  
- 门 3：交叉验证  
- 门 4：用户终审

### Gherkin
BDD（行为驱动开发）使用的描述格式：`Given … When … Then …`。本 skill 用于写用户故事的验收条件。

### Golden Set（金标集）
AI 评测中的标准问题集，含期望答案要点。用于回归测试。  
位置：`06-evaluation.md` §2.1。

## I

### ICP（Ideal Customer Profile）
理想客户画像。包含年龄、职业、设备、痛点等 8 个维度。  
位置：`01-users.md` §1。

### IME（Input Method Editor）
输入法。中文输入时存在 composing 状态——这时按 Enter 不应触发提交。功能契约里要单独考虑。

## L

### LCP（Largest Contentful Paint）
最大内容绘制。Web 性能指标，理想 ≤ 2.5s。  
本 skill 在 `03-tech.md` §3 性能底线常用。

## M

### MRD（Market Requirement Document）
市场需求文档。PRD 上游。回答："市场大小？竞品如何？谁会买？"  
**不属本 skill 范围**。

### MVP（Minimum Viable Product）
最小可行产品。在 vibe-prd 里特指**垂直切片**——能端到端跑通的最小用户路径，不是"半成品功能列表"。

## P

### P0 / P1 / P2
功能优先级。  
- P0：MVP 必须有，缺一即不能上线  
- P1：上线后 1-2 周迭代  
- P2：长期 backlog，可能永远不做

### PM（Product Manager）
产品经理。本 skill 的目标用户。

### PRD（Product Requirement Document）
产品需求文档。本 skill 关心的核心。

### Prompt Engineering / Prompt Spec
提示词工程 / 提示词规范。AI 项目的 system prompt 怎么写。  
本 skill 不直接覆盖，请用 `agent-prompt-spec` skill（规划中）。

## R

### ReAct
LLM 工具调用模式：Reasoning + Acting，循环思考与行动。  
跟本 skill 关系不大，主要是 LLM 实施细节。

## S

### Software 1.0 / 2.0 / 3.0
Karpathy 提出。  
- 1.0：传统人手写代码  
- 2.0：神经网络权重（数据集"编译"成模型）  
- 3.0：自然语言提示（vibe coding）  

本 skill 服务于 3.0 范式。

### SSE（Server-Sent Events）
服务端事件流。本 skill 在 `05-data.md` 的 API 契约模板里有示范。

### system prompt
LLM 的系统提示词。给模型设定角色、风格、边界。AI 项目核心。

## T

### Token（LLM 上下文）
LLM 输入输出的最小单位。粗略：1 个汉字 ≈ 1.3 token，1 个英文单词 ≈ 1.3 token。  
重要性：长 PRD 喂给 LLM 会用掉大量 token，留给生成的空间不够 → 本 skill 强制解耦 5+ 文件。

## U

### User Story（用户故事）
Mike Cohn 格式：**作为 [谁]，我想要 [什么]，以便 [价值]**。  
本 skill 在 `01-users.md` §3 强制使用，并附 Gherkin 验收条件。

## V

### Vertical Slice（垂直切片）
跨越所有架构层的最小功能片。如：用户输入 → API → 数据库 → 返回 → UI 显示，每层都覆盖一点。  
跟"水平切片"（先做完全部 API 再做 UI）相对。  
vibe-prd 推崇垂直切片作为 MVP。

### Vibe Coding
**本 skill 的存在前提**。Andrej Karpathy 提出（2025）：用自然语言指挥 AI agent 写代码。  
"You're directing the vibe rather than typing the code."

## W

### WCAG
Web 内容无障碍指南。本 skill 在 `04-acceptance.md` 验收用 WCAG AA 作为对比度底线。

## 中英对照速查

| 中文 | 英文 |
|------|------|
| 反目标 | Anti-Goals |
| 用户故事 | User Story |
| 功能契约 | Feature Contract |
| 验收条件 | Acceptance Criteria |
| 完成定义 | Definition of Done (DoD) |
| 垂直切片 | Vertical Slice |
| 用户画像 | ICP / Persona |
| 多元思维模型 | Latticework of Mental Models |
| 课题分离 | Task Separation |
| 上下文窗口 | Context Window |
