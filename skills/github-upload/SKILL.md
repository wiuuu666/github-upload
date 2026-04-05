---
name: github-upload
description: Use this skill when the user wants to upload a local project to GitHub, push code to a new or existing repository, create a GitHub repo via API, or mentions "上传到github"、"push到github"、"创建仓库"等关键词. Requires a GitHub Personal Access Token.
version: 1.0.0
---

# /github-upload — 上传本地项目到 GitHub

帮助用户将本地项目上传到 GitHub，包括创建仓库、初始化 git、提交和推送代码。

---

## 前提条件

**需要 GitHub Personal Access Token (PAT)**

用户需要提供一个具有 `repo` 权限的 token。

获取方式：
1. 去 https://github.com/settings/tokens/new
2. 选择 `repo` 权限
3. 生成 token 并提供给 Claude

---

## 执行步骤

### 1. 确认项目目录

询问用户要上传的项目目录路径，或使用当前工作目录。

验证目录存在：
```bash
ls -la <项目目录>
```

### 2. 获取 GitHub 信息

询问用户：
- **GitHub 用户名**（可从 token 获取）
- **仓库名称**（默认使用目录名）
- **是否公开**（public 或 private）
- **仓库描述**（可选）

### 3. 检查是否已有 git 仓库

```bash
cd <项目目录> && git status
```

- 如果已有 `.git` 目录，跳过初始化
- 如果没有，执行初始化

### 4. 初始化 git（如果需要）

```bash
cd <项目目录>
git init
git add .
```

检查是否有 `.gitignore`，如果没有建议创建：
```
# Dependencies
node_modules/

# OS files
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/

# Environment
.env
.env.local

# Build
dist/
build/
```

### 5. 创建 GitHub 仓库（通过 API）

```bash
curl -X POST \
  -H "Authorization: token <TOKEN>" \
  -H "Accept: application/vnd.github.v3+json" \
  -H "Content-Type: application/json" \
  https://api.github.com/user/repos \
  --data-raw '{"name":"<REPO_NAME>","public":true}'
```

对于私有仓库：
```bash
--data-raw '{"name":"<REPO_NAME>","private":true}'
```

解析返回结果，获取：
- `html_url` — 仓库页面地址
- `clone_url` — 克隆地址

### 6. 配置 git 用户（如果需要）

检查是否已配置：
```bash
git config user.name && git config user.email
```

如果没有，使用 GitHub 用户名设置：
```bash
git config user.name "<USERNAME>"
git config user.email "<USERNAME>@users.noreply.github.com"
```

### 7. 提交代码

```bash
cd <项目目录>
git commit -m "Initial commit

<可选描述>

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

### 8. 推送到 GitHub

添加远程仓库并推送：
```bash
cd <项目目录>
git remote add origin https://github.com/<USERNAME>/<REPO_NAME>.git
git branch -M main
git push -u origin main
```

如果需要 token 认证推送：
```bash
git remote set-url origin https://<TOKEN>@github.com/<USERNAME>/<REPO_NAME>.git
git push -u origin main
# 推送后移除 token
git remote set-url origin https://github.com/<USERNAME>/<REPO_NAME>.git
```

### 9. 确认成功

告诉用户仓库地址：
- 仓库页面：https://github.com/<USERNAME>/<REPO_NAME>
- 克隆地址：https://github.com/<USERNAME>/<REPO_NAME>.git

---

## 完整示例流程

假设用户要上传 `~/my-project`，token 为 `ghp_xxx`，用户名为 `wiuuu666`：

```bash
# 1. 进入项目目录
cd ~/my-project

# 2. 初始化 git
git init
git add .

# 3. 创建 .gitignore（如果没有）
echo "node_modules/\n.DS_Store\n.env" > .gitignore

# 4. 配置 git 用户
git config user.name "wiuuu666"
git config user.email "wiuuu666@users.noreply.github.com"

# 5. 提交
git commit -m "Initial commit"

# 6. 创建 GitHub 仓库
curl -X POST \
  -H "Authorization: token ghp_xxx" \
  -H "Accept: application/vnd.github.v3+json" \
  -H "Content-Type: application/json" \
  https://api.github.com/user/repos \
  --data-raw '{"name":"my-project","public":true}'

# 7. 推送
git remote add origin https://github.com/wiuuu666/my-project.git
git branch -M main
git push -u origin main
```

---

## 错误处理

### 仓库已存在

如果 API 返回 `"Repository creation failed"` 或类似错误：
- 建议用户换一个仓库名称
- 或者直接推送到现有仓库（跳过创建步骤）

### 推送失败

检查：
- 远程仓库 URL 是否正确
- Token 是否有效
- 是否有权限推送

---

## 安全提醒

**Token 安全**：
- 不要在公开对话中暴露 token
- 推送完成后，从 git remote URL 中移除 token
- 建议用户定期更新 token

---

## 文件结构检查清单

上传前建议检查：
1. ✅ 有 `.gitignore` 文件
2. ✅ 没有 `node_modules/` 等大型目录被追踪
3. ✅ 没有 `.env` 等敏感文件
4. ✅ 有 `README.md` 说明文件
5. ✅ 有 `LICENSE` 许可证文件（可选）

---

## 用户对话触发词

- "帮我上传到 GitHub"
- "把这个项目 push 到 GitHub"
- "创建一个 GitHub 仓库"
- "上传本地项目到我的 GitHub"
- "初始化 git 并推送"