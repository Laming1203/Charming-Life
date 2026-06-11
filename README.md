<p align="center">
  <h1 align="center">🤖 GitHub Integration Skill</h1>
  <p align="center">强大的 GitHub API 集成工具，支持仓库管理、PR/Issue 操作、代码审查自动化</p>
</p>

<p align="center">
  <a href="#-功能特性">功能特性</a> •
  <a href="#-快速开始">快速开始</a> •
  <a href="#-使用方法">使用方法</a> •
  <a href="#-api-reference">API 参考</a> •
  <a href="#-贡献指南">贡献</a> •
  <a href="#-许可证">许可证</a>
</p>

---

## ✨ 功能特性

### 🔧 仓库管理
- ✅ 创建、克隆、删除仓库
- ✅ 管理分支和标签
- ✅ 查看仓库统计信息
- ✅ 设置权限和保护规则

### 🔄 Pull Request 操作
- ✅ 创建和合并 PR
- ✅ 添加审查者和标签
- ✅ 查看 PR 状态和历史
- ✅ 自动化 PR 审查流程

### 📋 Issue 跟踪
- ✅ 创建和管理 Issue
- ✅ 分配给团队成员
- ✅ 添加里程碑和标签
- ✅ 批量操作和筛选

### 🔍 代码审查
- ✅ 代码差异分析
- ✅ 自动化代码检查
- ✅ 生成审查报告
- ✅ 集成 CI/CD 状态

## 🚀 快速开始

### 安装

#### 方式 1: 克隆到本地 Skills 目录 (推荐)

```bash
# 克隆整个项目
git clone https://github.com/YOUR_USERNAME/github-integration-skill.git

# 复制 Skill 到 Trae skills 目录
cp -r github-integration-skill/.trae/skills/github-integration ~/.trae/skills/
```

#### 方式 2: 直接克隆到 Skills 目录

```bash
git clone https://github.com/YOUR_USERNAME/github-integration-skill.git \
  ~/.trae/skills/github-integration
```

#### 方式 3: 使用 GitHub CLI

```bash
gh repo clone YOUR_USERNAME/github-integration-skill ~/.trae/skills/github-integration
```

### 配置

#### 1. 获取 GitHub Token

1. 访问 [GitHub Settings > Personal Access Tokens](https://github.com/settings/tokens)
2. 点击 **"Generate new token (classic)"**
3. 勾选以下权限：
   - `repo` - 完整仓库访问
   - `read:org` - 读取组织信息
   - `workflow` - 工作流操作
4. 复制生成的 Token

#### 2. 设置环境变量

```bash
# 添加到 ~/.zshrc 或 ~/.bashrc
export GITHUB_TOKEN="your_personal_access_token_here"

# 使配置生效
source ~/.zshrc
```

#### 3. 验证安装

```bash
# 测试 Token 是否有效
gh auth status
```

## 📖 使用方法

### 基础用法

#### 克隆仓库

```bash
# 使用 GitHub CLI (推荐)
gh repo clone owner/repo-name

# 或使用 Git
git clone https://github.com/owner/repo-name.git
```

#### 创建 Pull Request

```bash
# 1. 创建并切换到新分支
git checkout -b feature/amazing-feature

# 2. 进行代码修改
# ... 编辑文件 ...

# 3. 提交更改
git add .
git commit -m "Add amazing feature"

# 4. 推送到远程
git push origin feature/amazing-feature

# 5. 创建 PR
gh pr create \
  --title "Amazing new feature" \
  --body "## 变更说明\n\n- 新增功能 A\n- 修复问题 B\n\n## 测试\n\n- [x] 单元测试通过\n- [x] 手动测试完成"
```

#### 管理 Issue

```bash
# 创建新 Issue
gh issue create \
  --title "Bug: 功能异常" \
  --body "## 问题描述\n\n详细描述 bug...\n\n## 复现步骤\n\n1. 执行 ...\n2. 看到 ...\n\n## 期望行为\n\n应该发生..."

# 查看分配给我的 Issue
gh issue list --state open --assignee @me

# 关闭 Issue
gh issue close 123
```

### 高级功能

#### 自动化代码审查

```python
from github_integration import GitHubClient, CodeReviewer

# 初始化客户端
client = GitHubClient(token="your_token")

# 获取 PR 变更
pr = client.get_pull_request(repo_owner="owner", repo_name="repo", pr_number=42)

# 执行代码审查
reviewer = CodeReviewer()
review_result = reviewer.analyze(pr)

# 生成审查报告
report = reviewer.generate_report(review_result)
print(report)
```

#### 仓库统计分析

```bash
# 获取贡献者列表
gh api repos/owner/repo/contributors | jq '.[].login'

# 查看最近提交
gh api repos/owner/repo/commits | jq '.[].commit.message'

# 统计 Issues 数量
echo "Open Issues: $(gh issue list --state open --limit 1000 | wc -l)"
echo "Closed Issues: $(gh issue list --state closed --limit 1000 | wc -l)"
```

#### 批量操作

```bash
# 批量关闭所有已解决的 Issue
gh issue list --state open --label "resolved" --limit 100 \
  --json number \
  --jq '.[].number' \
  | xargs -I {} gh issue close {}

# 批量添加标签
gh pr list --state open --limit 50 \
  --json number \
  --jq '.[].number' \
  | xargs -I {} gh pr edit {} --add-label "needs-review"
```

## 📚 API 参考

### 主要函数

| 函数名 | 参数 | 返回值 | 说明 |
|--------|------|--------|------|
| `create_repo(name, description)` | name, description: string | Repository | 创建新仓库 |
| `clone_repo(owner, repo)` | owner, repo: string | void | 克隆仓库 |
| `create_pr(title, body, head, base)` | title, body, head, base: string | PullRequest | 创建 PR |
| `merge_pr(pr_number, method)` | pr_number: number, method: string | void | 合并 PR |
| `create_issue(title, body, labels)` | title, body: string, labels: array | Issue | 创建 Issue |
| `review_code(pr_number)` | pr_number: number | ReviewResult | 代码审查 |
| `get_repo_stats(owner, repo)` | owner, repo: string | RepoStats | 统计信息 |

### 错误处理

| 错误码 | 原因 | 解决方案 |
|--------|------|----------|
| `401 Unauthorized` | Token 无效或权限不足 | 检查 Token 和权限设置 |
| `404 Not Found` | 资源不存在 | 确认 owner/repo 是否正确 |
| `403 Forbidden` | API 限制或权限不足 | 检查账户权限或等待重置 |
| `429 Too Many Requests` | 触发速率限制 | 降低请求频率或升级 Token |

## 🎯 使用场景

### 场景 1: 团队协作工作流

```bash
# 开发者 A 创建功能分支并提交 PR
git checkout -b feature/user-auth
# ... 开发 ...
git push origin feature/user-auth
gh pr create --title "Add user authentication"

# 开发者 B 自动收到通知并进行代码审查
gh pr review 42 --approve --body "LGTM! 小建议：可以添加更多单元测试"

# 项目负责人合并 PR
gh pr merge 42 --squash
```

### 场景 2: 开源项目管理

```bash
# 处理社区提交的 Issue
gh issue list --state open --label "help wanted"
gh issue create --title "Good first issue" --label "good first issue"

# 管理外部贡献者的 PR
gh pr list --state open --author "!@me"
gh pr review 45 --request-changes --body "请添加测试用例"
```

### 场景 3: DevOps 自动化

```python
# CI/CD 流水线集成
def on_pr_created(event):
    pr = event.pull_request

    # 自动运行代码检查
    run_linter(pr)

    # 更新 PR 状态
    update_commit_status(pr.head.sha, "success", "Code check passed")
```

## ⚙️ 配置选项

### 环境变量

| 变量名 | 必填 | 默认值 | 说明 |
|--------|------|--------|------|
| `GITHUB_TOKEN` | ✅ | - | GitHub Personal Access Token |
| `GITHUB_API_URL` | ❌ | `https://api.github.com` | GitHub API 地址 (企业版需修改) |
| `GITHUB_REPO_OWNER` | ❌ | - | 默认仓库所有者 |
| `GITHUB_REPO_NAME` | ❌ | - | 默认仓库名称 |

### 高级配置

```yaml
# .github/integration-config.yml
github:
  api_version: "2022-11-28"
  timeout_seconds: 30
  max_retries: 3
  rate_limit:
    requests_per_hour: 5000
    retry_after: 60

review:
  auto_approve:
    enabled: false
    conditions:
      min_reviews: 2
      all_tests_pass: true

  checks:
    - name: "code-style"
      enabled: true
    - name: "security-scan"
      enabled: true
    - name: "test-coverage"
      threshold: 80
```

## 🧪 测试

```bash
# 运行单元测试
pytest tests/

# 运行集成测试 (需要真实 Token)
pytest tests/integration/ --env=staging

# 生成覆盖率报告
pytest --cov=github_integration --cov-report=html
```

## 🤝 贡献指南

我们欢迎所有形式的贡献！无论是新功能、Bug 修复、文档改进还是问题反馈。

### 如何贡献

1. **Fork 本仓库**
   ```bash
   gh repo fork YOUR_USERNAME/github-integration-skill --clone
   ```

2. **创建特性分支**
   ```bash
   git checkout -b feature/your-amazing-feature
   ```

3. **进行更改**
   ```bash
   # 编写代码
   # 添加测试
   # 更新文档
   ```

4. **提交更改**
   ```bash
   git add .
   git commit -m "feat: add amazing feature"
   ```

5. **推送到 Fork**
   ```bash
   git push origin feature/your-amazing-feature
   ```

6. **开启 Pull Request**
   ```bash
   pr_url=$(gh pr create --base main --head feature/your-amazing-feature)
   echo "PR created: $pr_url"
   ```

### 代码规范

- 遵循 PEP 8 Python 风格指南
- Commit message 使用 [Conventional Commits](https://www.conventionalcommits.org/) 格式
- 为新功能添加测试用例
- 保持文档同步更新

### 开发环境搭建

```bash
# 克隆项目
git clone https://github.com/YOUR_USERNAME/github-integration-skill.git
cd github-integration-skill

# 创建虚拟环境
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or
venv\Scripts\activate     # Windows

# 安装依赖
pip install -r requirements-dev.txt

# 运行测试
pytest
```

## 📋 Changelog

### [v1.0.0] - 2026-06-12

#### ✨ 新增
- 初始版本发布
- 仓库管理功能 (CRUD 操作)
- Pull Request 完整生命周期管理
- Issue 跟踪和管理
- 代码审查自动化框架
- GitHub CLI 集成
- Python SDK 封装

#### 📝 文档
- 完整的 README 文档
- API 参考手册
- 使用示例和最佳实践
- 贡献指南

## 📄 许可证

本项目基于 [MIT License](LICENSE) 开源。

```
MIT License

Copyright (c) 2026 YOUR_NAME

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 🙏 致谢

- [GitHub](https://github.com) - 提供强大的开发平台
- [PyGithub](https://github.com/PyGithub/PyGithub) - Python SDK
- [GitHub CLI](https://cli.github.com/) - 命令行工具
- 所有贡献者和用户

## 📞 支持

- 📖 [文档](https://github.com/YOUR_USERNAME/github-integration-skill/wiki)
- 🐛 [Issue 反馈](https://github.com/YOUR_USERNAME/github-integration-skill/issues)
- 💬 [讨论区](https://github.com/YOUR_USERNAME/github-integration-skill/discussions)

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/YOUR_USERNAME">Your Name</a>
</p>

<p align="center">
  <strong>⭐ 如果这个项目对你有帮助，请给一个 Star 支持一下！⭐</strong>
</p>

[![Star History Chart](https://api.star-history.com/svg?repos=YOUR_USERNAME/github-integration-skill&type=Date)](https://star-history.com/#YOUR_USERNAME/github-integration-skill&Date)
