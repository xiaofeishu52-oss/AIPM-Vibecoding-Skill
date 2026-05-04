# 02 · 功能契约 —— AI 圆桌讨论会

## 1. 优先级

- **P0**：MVP 必须，缺一不可上线
- **P1**：上线 1-2 周内迭代

## 2. 功能清单

| ID | 名称 | 优先级 | 模块 |
|----|------|--------|------|
| F-001 | 用户提问（输入栏） | P0 | 输入 |
| F-002 | 圆桌串行发言编排 | P0 | 核心引擎 |
| F-003 | LLM 流式生成（单 Agent） | P0 | 核心引擎 |
| F-004 | 联网搜索工具调用 | P0 | 核心引擎 |
| F-005 | 中断生成 | P0 | 操作 |
| F-006 | 清空对话 | P0 | 操作 |
| F-007 | Agent 自定义（设置抽屉） | P0 | 操作 |
| F-008 | 空状态 + 建议 chip | P0 | 显示 |
| F-009 | 持久化 Agent 自定义 | P0 | 数据 |

## 3. 详细描述

### F-001：用户提问

**优先级**：P0  
**模块**：输入

**触发**：
- 用户在底部输入框输入非空字符串并按 Enter（非 IME composing 状态）
- 或点击空状态的建议 chip（自动填入并立即发送）

**输入**：
| 字段 | 类型 | 必填 | 校验 |
|------|------|------|------|
| text | string | ✅ | trim 后 1 ≤ length ≤ 4000 |

**行为**：
1. trim 输入文字
2. 客户端校验通过 → 推入 messages 数组（role=user）
3. 清空输入框
4. 触发 F-002（圆桌串行发言）
5. 设置 isGenerating=true，发送按钮变成停止按钮

**输出**：
- UI：右侧棕色用户气泡立即出现
- 状态：messages.length + 1，isGenerating=true
- 持久化：无（消息不持久化）

**异常**：
| 异常 | 表现 | 处理 |
|------|------|------|
| 输入超长 | length > 4000 | 阻止发送，输入框下方显示"单条不超 4000 字" |
| 输入为空 | trim 后为空 | 发送按钮置灰，不响应 Enter |
| 已在生成中 | isGenerating=true | 输入栏占位符变"正在生成中…"，按钮变停止 |

**验收**：
- [ ] 1-4000 字正常发送
- [ ] 4001 字被阻止
- [ ] 中文输入法 composing 中按 Enter 不发送
- [ ] Shift+Enter 换行不发送
- [ ] 发送后输入框清空
- [ ] 移动端键盘弹出不遮挡输入框

---

### F-002：圆桌串行发言编排

**优先级**：P0  
**模块**：核心引擎（客户端）

**触发**：F-001 完成后自动启动

**输入**：当前 messages 数组（含刚发送的用户消息）

**行为**：
1. 按预定顺序遍历：munger → adler → karpathy
2. 每位 Agent：
   a. 在 messages 末尾插入空气泡（role=assistant, agentId=X, streaming=true）
   b. 调用 F-003（流式生成单 Agent）
   c. 等待该 Agent 完成 done 事件
   d. 把完整发言追加到 history（带前缀「【Agent 名】 …」给后续 Agent 看）
3. 全部完成后 isGenerating=false

**输出**：messages 末尾依次新增 3 条 assistant 消息

**异常**：
| 异常 | 表现 | 处理 |
|------|------|------|
| 单位 Agent 报错 | 该气泡显示「[发言失败：xxx]」 | 后续 Agent 不再启动 |
| 用户中断 | AbortController.abort() | 当前流停止，后续不启动，已生成保留 |
| 整体超时 | > 90s 无任何 token | 显示通用错误 |

**验收**：
- [ ] 三人严格按顺序，前一人完成才下一人
- [ ] 后发言 Agent 收到的 prompt 含前者发言（带前缀）
- [ ] 任一中断都能干净停下，UI 状态一致

---

### F-003：LLM 流式生成（单 Agent）

**优先级**：P0  
**模块**：API Route + 客户端 SSE 消费

**触发**：F-002 调用

**输入**：
```ts
{
  agentId: AgentId,
  messages: Array<{role, agentId?, content}>,
  systemPromptOverride?: string
}
```

**行为**（服务端）：
1. 取出对应 agentId 的 systemPrompt（如有 override 用之）
2. 把 messages 历史前缀化为「【Agent 名】 …」让模型识别
3. 调用 Kimi Chat Completions（带 web_search tool，tool_choice=auto，temperature=0.7）
4. 若返回 tool_calls：执行 F-004（搜索） → 把结果加入 messages → 第二次调用（不带 tool）
5. 流式返回 chunk
6. 最终发送 done 事件

**输出**（SSE）：
- `data: {"type":"delta", "content":"..."}` （多次）
- `data: {"type":"tool_call_start", "query":"..."}` （0-N 次）
- `data: {"type":"tool_call_done", "query":"..."}` （0-N 次）
- `data: {"type":"done"}`（一次）

**异常**：
| 异常 | 表现 | 处理 |
|------|------|------|
| 缺 KIMI_API_KEY | 抛中文 Error | data:{"type":"error","message":"未检测到 KIMI_API_KEY"} |
| 401 | API key 无效 | 同上，错误码透出 |
| 429 | 频率限制 | 同上，提示稍后再试 |
| 网络中断 | TCP 断开 | 客户端重新读取报错 |

**验收**：
- [ ] 不带 tool 的简单问题流式正常
- [ ] 带 tool 的问题搜索完后续打字
- [ ] 输入故意错的 KIMI_API_KEY 看到友好错误

---

### F-004：联网搜索工具调用

**优先级**：P0  
**模块**：服务端

**触发**：模型决定调用 web_search 函数（function calling）

**输入**：`{ query: string }`，length ≤ 200

**行为**：
1. 调 Tavily POST /search（search_depth=basic, max_results=5, include_answer=true）
2. 拼装 answer + 5 个来源摘要为字符串
3. 作为 tool message 返回给模型

**输出**：拼装好的搜索结果字符串

**异常**：
| 异常 | 表现 | 处理 |
|------|------|------|
| 缺 TAVILY_API_KEY | 不调用搜索 | 返回 "[搜索不可用：未配置 TAVILY_API_KEY]" |
| Tavily 报错 | 5xx | 返回 "[搜索失败：500 …]" |
| 网络异常 | catch | 返回 "[搜索异常：xxx]" |

**验收**：
- [ ] 包含具体事实的问题会触发搜索
- [ ] 搜索失败时 Agent 仍能基于自身知识回答
- [ ] 搜索过程中 UI 显示「搜索中: xxx」骨架

---

### F-005：中断生成

**优先级**：P0  
**模块**：操作

**触发**：用户点击底部停止按钮（生成中显示）

**输入**：无

**行为**：
1. AbortController.abort()
2. 终止当前 fetch 流
3. 跳过后续 Agent
4. isGenerating=false

**输出**：当前流式立即停止，已生成内容保留

**验收**：
- [ ] 第一位 Agent 进行中点中断 → 第二、三位不启动
- [ ] 第二位进行中点中断 → 第三位不启动，前两位完整保留
- [ ] 中断后输入栏立即可用

---

### F-006：清空对话

**优先级**：P0

**触发**：用户点击顶栏 🗑️ 图标

**行为**：
1. 弹原生 confirm 二次确认
2. 确认后：清空 messages、abort 当前流、保留 Agent 自定义

**验收**：
- [ ] 二次确认必须存在
- [ ] 清空后回到空状态
- [ ] 自定义不丢

---

### F-007：Agent 自定义（设置抽屉）

**优先级**：P0  
**模块**：操作

**触发**：用户点击顶栏 ⚙️ 图标

**输入**：
- 名称（string，1-20 字）
- Emoji（string，1-6 字）
- systemPrompt（string，无字数上限）

**行为**：
1. 抽屉打开，默认显示第一位 Agent
2. 上方 tabs 可切换 munger/adler/karpathy
3. 字段下方"重置"按钮：清空 override 回到默认
4. 保存按钮：写入 localStorage

**异常**：
| 异常 | 处理 |
|------|------|
| Emoji 输入超长 | maxlength 限制 |
| 名称留空 | 保存时回退到默认 |

**验收**：
- [ ] 修改后保存立即生效（下次发言用新 prompt）
- [ ] 刷新浏览器不丢
- [ ] 重置回默认时 localStorage 中清空对应 key

---

### F-008：空状态 + 建议 chip

**优先级**：P0

**触发**：messages.length === 0

**行为**：
1. 显示大标题"三位思想家，与你同桌讨论。"
2. 副标题介绍三人
3. 显示 3 个建议 chip
4. 点击 chip：等同于在输入栏输入并按 Enter

**验收**：
- [ ] 移动端 chip 自适应换行
- [ ] 点击 chip 立即发送（不只是填入）

---

### F-009：持久化 Agent 自定义

**优先级**：P0

**触发**：F-007 保存按钮点击

**行为**：写 zustand persist 到 `ai-roundtable-agent-overrides` localStorage key

**验收**：
- [ ] 改完刷新仍在
- [ ] 清空浏览器数据后回到默认
- [ ] 多 tab 一致

## 4. 暂不实施清单

| 功能 | 不做的原因 | 重新评估 |
|------|----------|---------|
| 导出对话为 PDF | 增加 PDF 库依赖，先验证核心 | 上线 1 个月看用户呼声 |
| 邀请朋友 / 分享 | 涉及账户，超出 MVP | 商业化阶段 |
| 多语言切换 | 提示词需重写 | 用户量到 1000+ |
| 投票/反驳的复杂编排 | 当前栈不支持优雅实现 | 评估 LangGraph 时再开 |
| 暗色模式 | 设计需要额外打磨 | v0.2 |
| 语音输入/输出 | 多模态成本与隐私 | 长期 backlog |
