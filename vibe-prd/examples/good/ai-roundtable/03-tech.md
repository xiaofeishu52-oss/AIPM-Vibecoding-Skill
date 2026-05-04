# 03 · 技术约束与决策 —— AI 圆桌讨论会

## 1. 技术栈

| 类别 | 选型 | 版本 | 是否可换 |
|------|------|------|---------|
| 前端框架 | Next.js | 14.2.x (App Router) | 🔒 |
| 编程语言 | TypeScript | 5.x | 🔒 |
| 样式方案 | Tailwind CSS | 3.4.x | 🟡 |
| 状态管理 | Zustand | 5.x | 🟡 |
| 图标 | lucide-react | 0.460.x | 🟡 |
| LLM SDK | openai (OpenAI 兼容) | 4.73.x | 🔒 |
| 字体 | Newsreader + Inter（Google Fonts） | - | 🔒 |
| 部署平台 | Netlify Free | - | 🟡 |
| 数据库 | 无（仅 localStorage） | - | 🔒 不引入 |

## 2. 备选方案与否决理由

### 否决：Python LangGraph 后端
- **方案**：在 Next.js 前端基础上加一个 Python (FastAPI + LangGraph) 后端
- **优点**：多 Agent 编排能力强、生态成熟、可做复杂动态路由
- **被否决原因**：
  1. 双服务架构，本地 dev 要起两个进程
  2. 部署需要两个平台（Netlify + Railway/Render）
  3. 用户为非技术 PM 背景，运维双服务成本高
  4. 当前需求"三人依次发言一次"用 LangGraph 是杀鸡用牛刀
  5. PRD 阶段已选 Next.js，切换需大幅返工
- **重新评估触发**：当圆桌需要"动态路由 / 中途中断恢复 / 主持人调度 / 多轮辩论"等高级编排时

### 否决：直接用 ChatGPT API
- **方案**：替换 Kimi 为 OpenAI gpt-4o
- **优点**：质量更好，工具调用更稳
- **被否决原因**：国内访问需翻墙；中文人物风格 Kimi 反而更地道
- **重新评估触发**：用户量国际化时

## 3. 性能底线

| 指标 | 阈值 | 测量 |
|------|------|------|
| LCP（首屏） | ≤ 2.5s | Lighthouse 移动端 |
| 输入到首字 | ≤ 5s | 客户端埋点 |
| API 单请求超时 | 30s | fetch 配置 |
| 单页 JS Bundle | ≤ 200KB gzipped | next build |
| 100 轮会话内存 | ≤ 100MB | DevTools |

## 4. 安全与隐私底线

- [x] KIMI_API_KEY / TAVILY_API_KEY 仅在服务端使用，客户端 bundle 不含 key（grep 自检）
- [x] `.env.local` 在 `.gitignore`
- [x] 用户输入用 React 默认转义渲染，**禁止 dangerouslySetInnerHTML**
- [x] 服务端日志不记录用户对话原文
- [x] 不引入摄像头/麦克风/位置权限
- [x] localStorage 仅存 Agent 自定义（非 PII）

## 5. 兼容性

| 维度 | 目标 |
|------|------|
| 浏览器 | Chrome / Safari / Edge 最新两版 |
| 屏宽 | ≥ 360px（iPhone SE） |
| 网络 | 4G+ |
| 地区 | 中国大陆访问无须翻墙 |

## 6. 部署与运维

| 项 | 配置 |
|---|------|
| 平台 | Netlify Free |
| 自动部署 | git push main → 自动 build |
| 环境变量 | KIMI_API_KEY、TAVILY_API_KEY 在 Netlify 控制台 |
| 域名 | xxx.netlify.app（暂用） |
| 监控 | Netlify 自带 |
| 日志保留 | 7 天 |

## 7. 第三方依赖白名单

```
runtime:
  - next@14.2.x
  - react@18.3.x
  - typescript@5.7.x
  - tailwindcss@3.4.x
  - zustand@5.0.x
  - openai@4.73.x
  - lucide-react@0.460.x

dev:
  - @types/node
  - @types/react
  - eslint + eslint-config-next
  - postcss + autoprefixer
```

新增依赖必须在 PRD 增补 ADR。

## 8. 开发约束

- 代码风格：默认 ESLint Next.js 规则
- 提交规范：可选（个人项目）
- 分支：单分支 main 直接开发
- 文档：中文为主
- 注释：复杂逻辑必须注释（`/** ... */`）
