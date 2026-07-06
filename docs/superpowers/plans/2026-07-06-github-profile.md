# GitHub 个人资料主页实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 为 GitHub 用户 `Ljx-78` 创建并发布一个简洁的考研主题个人资料主页。

**Architecture:** 使用 GitHub 特殊同名公开仓库 `Ljx-78`。仓库根目录的 `README.md` 是唯一页面源文件，由 GitHub 自动渲染到用户个人资料页；本地 Git 负责版本管理，GitHub 远端负责公开展示。

**Tech Stack:** Markdown、Git、GitHub

---

## 文件结构

- `README.md`：公开展示的个人资料主页，只包含已确认的非敏感介绍内容。
- `docs/superpowers/specs/2026-07-06-github-profile-design.md`：已批准的设计说明。
- `docs/superpowers/plans/2026-07-06-github-profile.md`：本实施计划。

### Task 1: 创建个人资料 README

**Files:**
- Create: `README.md`

- [ ] **Step 1: 验证 README 尚不存在**

Run:

```bash
test ! -e README.md
```

Expected: 命令退出码为 `0`，证明测试针对的是尚未创建的新文件。

- [ ] **Step 2: 创建最小主页内容**

创建 `README.md`，内容必须完全为：

```markdown
# 你好，我是 Ljx-78 👋

🎓 正在准备考研

📚 当前学习：英语、数学、专业课

🎯 目标：坚持学习，顺利上岸
```

- [ ] **Step 3: 验证文件内容和隐私要求**

Run:

```bash
test -f README.md
rg -Fx '# 你好，我是 Ljx-78 👋' README.md
rg -Fx '🎓 正在准备考研' README.md
rg -Fx '📚 当前学习：英语、数学、专业课' README.md
rg -Fx '🎯 目标：坚持学习，顺利上岸' README.md
test "$(wc -l < README.md | tr -d ' ')" = 7
```

Expected: 所有命令退出码均为 `0`；输出只包含四行约定文本，没有邮箱、密码、学校或住址。

- [ ] **Step 4: 提交 README**

```bash
git add README.md
git commit -m "feat: add exam preparation profile"
```

Expected: Git 创建一个只新增 `README.md` 的提交。

### Task 2: 检查本地仓库

**Files:**
- Verify: `README.md`
- Verify: `docs/superpowers/specs/2026-07-06-github-profile-design.md`
- Verify: `docs/superpowers/plans/2026-07-06-github-profile.md`

- [ ] **Step 1: 检查分支、提交和工作区**

Run:

```bash
git branch --show-current
git log --oneline -3
git status --short
```

Expected: 当前分支为 `main`；历史中存在设计、计划和 README 提交；`git status --short` 没有输出。

- [ ] **Step 2: 检查最终公开内容**

Run:

```bash
sed -n '1,20p' README.md
```

Expected: 输出仅为 Task 1 中约定的七行 Markdown，不包含敏感信息。

### Task 3: 创建 GitHub 公开仓库并上传

**Files:**
- Remote repository: `https://github.com/Ljx-78/Ljx-78`

- [ ] **Step 1: 在执行上传前取得用户确认**

向用户明确说明：即将创建名为 `Ljx-78` 的公开仓库，并把本地提交上传到 GitHub。只有用户确认后才能继续。

- [ ] **Step 2: 创建远端并推送**

使用已登录的 GitHub Desktop 或 GitHub 网页创建公开仓库 `Ljx-78`，不要自动生成新的 README、`.gitignore` 或许可证。然后在本地运行：

```bash
git remote add origin https://github.com/Ljx-78/Ljx-78.git
git push -u origin main
```

Expected: 推送成功，并建立本地 `main` 对 `origin/main` 的跟踪关系。

- [ ] **Step 3: 验证远端配置**

Run:

```bash
git remote get-url origin
git status --short --branch
```

Expected: 远端 URL 为 `https://github.com/Ljx-78/Ljx-78.git`，分支显示 `main...origin/main`，工作区干净。

- [ ] **Step 4: 验证个人资料页**

打开：

```text
https://github.com/Ljx-78
```

Expected: 页面显示“你好，我是 Ljx-78”、考研状态、当前学习内容和学习目标；页面中没有敏感信息。
