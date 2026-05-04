# 05 · 数据模型契约（可选模块）

> ⚠️ 何时需要本文件：项目涉及 ≥ 3 个核心数据实体、有持久化、有 API 跨服务交互。
> 不需要时可删除本文件。

## 1. 实体清单

| 实体名 | 用途 | 持久化方式 |
|--------|------|-----------|
| User | [描述] | [PostgreSQL / localStorage / 无] |
| Conversation | [描述] | |
| Message | [描述] | |
| ... | | |

## 2. 实体定义（每个实体一节）

### Entity: `Message`

**用途**：[一句话]

**字段**：
| 字段 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| id | string | ✅ | uuid | 唯一标识 |
| role | enum("user" \| "assistant") | ✅ | - | |
| content | string | ✅ | "" | |
| createdAt | number | ✅ | Date.now() | Unix ms |
| streaming | boolean | ❌ | false | |

**关系**：
- belongsTo: Conversation (1:N)

**约束**：
- content 长度 1-4000
- 历史消息不可修改（追加模式）

**TypeScript 定义**（必须与字段表一致）：
```ts
interface Message {
  id: string;
  role: "user" | "assistant";
  content: string;
  createdAt: number;
  streaming?: boolean;
}
```

---

### Entity: [...]

[同上结构]

## 3. API 契约

> 列出所有 HTTP 接口的契约。**端点 / 方法 / 请求体 / 响应体 / 错误码**全部要写。

### POST `/api/chat`

**用途**：[一句话]

**请求头**：
```
Content-Type: application/json
```

**请求体**（JSON）：
```json
{
  "agentId": "munger",
  "messages": [
    { "role": "user", "content": "..." }
  ],
  "systemPromptOverride": "可选"
}
```

**响应**：
- Content-Type: `text/event-stream`
- 每个事件：`data: <JSON>\n\n`

**事件类型**：
```ts
type Event =
  | { type: "delta"; content: string }
  | { type: "tool_call_start"; query: string }
  | { type: "tool_call_done"; query: string }
  | { type: "done" }
  | { type: "error"; message: string };
```

**错误码**：
| HTTP Code | 含义 | 客户端处理 |
|-----------|------|----------|
| 400 | 请求格式错 | 提示用户检查输入 |
| 401 | API key 无效 | 提示联系管理员 |
| 429 | 频率限制 | 等待 60s 重试 |
| 500 | 服务端错误 | 显示通用错误 |

---

### [其他端点……]

## 4. 数据流图

```
用户输入
   ↓
ChatStore (内存)
   ↓
POST /api/chat → Kimi API → SSE 流
   ↓
ChatStore.appendDelta(...)
   ↓
React 重新渲染
   ↓
（会话结束）→ localStorage（仅 agent 自定义）
```

## 5. 数据生命周期

| 数据 | 创建 | 持久化 | 删除时机 |
|------|------|-------|---------|
| Message | 用户输入或流式生成 | 内存（刷新即丢） | 用户清空 |
| Agent Override | 用户在设置抽屉编辑 | localStorage | 用户重置 |

## 6. 隐私分级

| 数据 | 是否含 PII | 是否上送服务端 | 是否日志记录 |
|------|----------|--------------|------------|
| Message.content | 🟡 可能 | ✅（必须） | ❌ 不记录 |
| Agent Override | ❌ | ❌ | ❌ |
