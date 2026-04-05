# github-upload

一个 Claude Code skill，帮助用户将本地项目上传到 GitHub。

## 功能

- 通过 GitHub API 创建仓库
- 自动初始化 git 仓库
- 自动创建 `.gitignore` 文件
- 提交并推送代码到 GitHub
- 支持公开/私有仓库

## 安装

```bash
# 克隆仓库
git clone https://github.com/wiuuu666/github-upload.git

# 复制到 Claude Code 插件目录
cp -r github-upload ~/.claude/plugins/local/github-upload
```

## 使用方法

### 通过 /skills 触发

输入 `/skills`，选择 `github-upload`。

### 直接对话触发

说以下任意语句即可自动触发：
- "帮我上传到 GitHub"
- "把这个项目 push 到 GitHub"
- "创建一个 GitHub 仓库"
- "上传本地项目到我的 GitHub"

### 需要的信息

使用此 skill 需要提供：
1. **GitHub Personal Access Token** — 获取地址：https://github.com/settings/tokens/new（需要 `repo` 权限）
2. **项目目录路径** — 要上传的本地目录
3. **仓库名称** — 默认使用目录名
4. **是否公开** — public 或 private

## 工作流程

```
1. 确认项目目录
2. 检查/初始化 git
3. 创建 .gitignore（如果需要）
4. 配置 git 用户
5. 提交代码
6. 通过 API 创建 GitHub 仓库
7. 推送到 GitHub
8. 返回仓库地址
```

## 示例

用户："帮我把 ~/my-app 上传到 GitHub"

Claude 会：
1. 检查 `~/my-app` 目录
2. 询问仓库名称和是否公开
3. 请求 GitHub Token
4. 自动完成所有步骤
5. 返回 `https://github.com/<username>/my-app`

## 文件结构

```
github-upload/
├── .claude-plugin/
│   └── plugin.json       # 插件元数据
├── skills/
│   └── github-upload/
│       └── SKILL.md      # Skill 定义
├── gitignore-template    # .gitignore 模板
├── README.md
└── LICENSE
```

## 安全提醒

- Token 仅用于 API 调用和推送
- 推送完成后会从 git remote URL 中移除 token
- 建议定期更新 GitHub Token

## 许可证

MIT License