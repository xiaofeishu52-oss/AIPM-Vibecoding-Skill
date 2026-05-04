# 安装 / 升级 / 卸载 / 分享

## 安装

### 前置条件

- macOS / Linux / Windows（任一）
- 你使用的 AI 工具支持读取 `~/.claude/skills/`（Claude Code、Cursor 等通常支持）

### 方式一：本地直接复制（最简单）

把 `vibe-prd/` 整个文件夹放到 `~/.claude/skills/`：

```bash
# macOS / Linux
mkdir -p ~/.claude/skills
cp -R /path/to/vibe-prd ~/.claude/skills/

# Windows (PowerShell)
mkdir $HOME\.claude\skills -Force
Copy-Item -Recurse /path/to/vibe-prd $HOME\.claude\skills\
```

### 方式二：从 git 仓库（团队共享）

如果你们公司有内部 git：

```bash
cd ~/.claude/skills
git clone <your-repo>/vibe-prd.git
```

升级时：
```bash
cd ~/.claude/skills/vibe-prd
git pull
```

### 验证安装

```bash
# 确认目录存在
ls ~/.claude/skills/vibe-prd

# 应该看到：
# README.md  SKILL.md  INSTALL.md  LICENSE  VERSION
# manifest.json  changelog.md  checklist.md  triggers.md
# decision-tree.md  templates/  examples/  docs/
```

打开 Claude Code / Cursor，新建一个对话试试：

> "我想用 Cursor 做一个 [测试项目]"

AI 应该识别到 vibe coding 上下文，自动启用 `vibe-prd` 流程。如果没识别到，把这句话加在前面：

> "请用我安装的 vibe-prd skill 帮我写 PRD"

---

## 升级（v1.0 → v1.1）

### 升级方式

```bash
# 备份当前安装
mv ~/.claude/skills/vibe-prd ~/.claude/skills/vibe-prd.backup

# 安装新版
cp -R /path/to/new/vibe-prd ~/.claude/skills/

# 验证 VERSION 文件
cat ~/.claude/skills/vibe-prd/VERSION   # 应该输出: 1.1.0
```

### v1.0 → v1.1 主要变化

参见 `changelog.md`。简版：
- ⭐ 流程从「6 步线性」升级为「5 阶段 4 道门」（强制按节奏走）
- ⭐ 新增第 2 个完全不同类型的范例（微信小程序工具）
- ⭐ 触发词从宽泛改为「必须含 vibe coding 上下文信号」
- ⭐ checklist 顶部新增「流程纪律」检查项

### 自定义内容保留方法

如果你之前在 vibe-prd 上做过自定义（改了某个模板字段），升级前先备份：

```bash
# 备份你的自定义
cp -R ~/.claude/skills/vibe-prd/templates ~/templates-backup
cp -R ~/.claude/skills/vibe-prd/examples ~/examples-backup
```

升级后用 diff 工具对比合并自定义内容。

---

## 卸载

```bash
rm -rf ~/.claude/skills/vibe-prd
```

如果要保留备份：
```bash
mv ~/.claude/skills/vibe-prd ~/Desktop/vibe-prd-removed-$(date +%Y%m%d)
```

---

## 分享给团队

### 场景 A：同事单独安装

把整个 `vibe-prd/` 文件夹打包发给同事：

```bash
# 你这边打包
cd ~/.claude/skills
tar -czf vibe-prd-v1.1.0.tar.gz vibe-prd/

# 同事这边解压
mkdir -p ~/.claude/skills
tar -xzf vibe-prd-v1.1.0.tar.gz -C ~/.claude/skills/
```

### 场景 B：公司内部 git 仓库统一管理

推荐做法（适合 ≥ 3 人团队）：

1. 在公司 git（GitLab / Coding 等）建一个仓库 `internal-skills`
2. 把 `vibe-prd/` 提交到该仓库
3. 团队成员 clone 到本地 `~/.claude/skills/`
4. 任何更新由维护者 push，团队成员定期 pull

```bash
# 团队成员一次安装
cd ~/.claude/skills
git clone git@your-gitlab.com:tools/internal-skills.git
ln -s internal-skills/vibe-prd vibe-prd
```

### 场景 C：飞书/钉钉/Notion 文档分享

如果团队没有 git 习惯，把 `vibe-prd/` 文件夹打包后传到飞书云文档/钉钉/网盘：

- 命名建议：`vibe-prd-v1.1.0-2026-05-04.zip`
- 同时附带本 INSTALL.md 给同事看

---

## 常见安装问题

### Q1: AI 工具识别不到这个 skill

可能原因：
- 路径不对：必须在 `~/.claude/skills/` 而不是其他位置
- 文件名大小写：必须是 `SKILL.md`（大写）不是 `skill.md`
- AI 工具版本太老：升级到最新

排查：
```bash
ls -la ~/.claude/skills/vibe-prd/SKILL.md   # 必须存在
```

### Q2: 多 AI 工具如何共用？

`~/.claude/skills/` 是 Claude 的约定目录。如果你同时用 Cursor 等其他工具：

- Cursor 的 skill 目录通常在 `.cursorrules` 或项目内部
- 解决办法：在每个项目根放一个 `CLAUDE.md` 或 `.cursorrules`，其中**引用**本 skill 的关键内容

```bash
# 在你的项目根
echo "本项目 PRD 撰写遵循 ~/.claude/skills/vibe-prd/SKILL.md 规范" > CLAUDE.md
```

### Q3: 我能改 skill 内容吗？

✅ 可以，本 skill 是 MIT 协议。建议：
- 改之前先 fork 到自己仓库
- 团队共用版本不要随意改，自己用的版本随便改
- 改了请同步更新 `changelog.md`

### Q4: skill 升级会覆盖我的 PRD 吗？

❌ **不会**。skill 是工具，安装在 `~/.claude/skills/`。
你写的 PRD 在自己项目里 `<project>/docs/prd/`，两者隔离。

---

## 联动其他 skill

如果你的 `~/.claude/skills/` 还有其他 skill：

```
~/.claude/skills/
├── vibe-prd/                          ← 本 skill
├── project-doc-architect/             ← (规划中) 文档架构师
├── engineering-cybernetics-audit/     ← (规划中) 工程审计
├── brainstorming/                     ← (已有) 头脑风暴
└── ...
```

它们之间的协作关系见 `README.md` §「与其他 skill 的关系」。

---

## 还有问题？

看一眼 [`docs/faq.md`](docs/faq.md)。如果还没解决，记录问题反馈给维护者。
