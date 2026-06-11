---
name: "github-integration"
description: "GitHub API 集成工具，支持仓库管理、PR 操作、Issue 跟踪、代码审查自动化。当用户需要操作 GitHub 仓库、处理 Pull Request、管理 Issue 或进行代码审查时调用。适用于 DevOps 工作流、团队协作和开源项目管理场景。"
---

# GitHub Integration Skill

完整的 GitHub API 集成工具，提供仓库管理、PR/Issue 操作、代码审查和自动化工作流功能。

## 功能特性

### 1. 仓库管理
- 创建、克隆、删除仓库
- 管理分支和标签
- 查看仓库统计信息
- 设置仓库权限和保护规则

### 2. Pull Request 操作
- 创建和合并 PR
- 添加审查者和标签
- 查看 PR 状态和历史
- 自动化 PR 审查流程

### 3. Issue 跟踪
- 创建和管理 Issue
- 分配给团队成员
- 添加里程碑和标签
- 批量操作和筛选

### 4. 代码审查
- 代码差异分析
- 自动化代码检查
- 生成审查报告
- 集成 CI/CD 状态

## 触发条件

当用户提到以下关键词或需求时，应立即调用此 Skill：

**关键词触发：**
- `github` / `gh` / `仓库` / `repo`
- `pull request` / `pr` / `合并请求`
- `issue` / `问题` / `工单`
- `code review` / `代码审查`
- `clone` / `fork` / `star`

**场景触发：**
- 用户想操作 GitHub 仓库
- 需要管理 PR 或 Issue
- 进行代码审查或质量检查
- 自动化开发工作流
- 团队协作和项目跟踪

## 使用方法

### 基础用法示例

#### 克隆仓库
```bash
# 使用 GitHub CLI
gh repo clone owner/repo-name

# 或使用 Git
git clone https://github.com/owner/repo-name.git
```

#### 创建 Pull Request
```bash
# 创建新分支并提交
git checkout -b feature/new-feature
git add .
git commit -m "Add new feature"

# 推送并创建 PR
git push origin feature/new-feature
gh pr create --title "New Feature" --body "Description"
```

#### 管理 Issue
```bash
# 创建 Issue
gh issue create --title "Bug found" --body "Description of the issue"

# 查看 Issue 列表
gh issue list --state open --assignee @me

# 关闭 Issue
gh issue close 123
```

### 高级功能

#### 代码审查自动化
```python
# 示例：自动审查 PR
def review_pull_request(pr_number):
    # 获取 PR 变更
    changes = get_pr_changes(pr_number)

    # 分析代码质量
    review_result = analyze_code_quality(changes)

    # 生成审查评论
    generate_review_comments(pr_number, review_result)
```

#### 仓库统计分析
```bash
# 获取仓库贡献者
gh api repos/owner/repo/contributors

# 查看提交历史
gh api repos/owner/repo/commits?per_page=10

# 统计 Issues 和 PRs
gh issue list --state all --limit 100 | wc -l
```

## 配置要求

### 必需配置
- **GitHub Token**: 用于 API 认证（建议使用 GitHub App 或 Personal Access Token）
- **权限范围**: `repo`, `read:org`, `workflow`

### 可选配置
- **GitHub CLI**: 安装 `gh` 命令行工具以获得更好的体验
- **Webhook**: 配置 Webhook 以实现实时通知

### 环境变量设置
```bash
export GITHUB_TOKEN="your_personal_access_token"
export GITHUB_REPO_OWNER="your-username"
export GITHUB_REPO_NAME="your-repo-name"
```

## API 参考

### 主要函数

| 函数名 | 参数 | 返回值 | 说明 |
|--------|------|--------|------|
| `create_repo(name, description)` | name: string, description: string | Repository object | 创建新仓库 |
| `create_pr(title, body, head, base)` | title, body, head, base: string | PullRequest object | 创建 Pull Request |
| `create_issue(title, body, labels)` | title, body: string, labels: array | Issue object | 创建 Issue |
| `review_code(pr_number)` | pr_number: number | ReviewResult | 审查指定 PR |
| `get_repo_stats(owner, repo)` | owner, repo: string | RepoStats | 获取仓库统计 |

### 错误处理

常见错误及解决方案：
- **401 Unauthorized**: 检查 Token 是否有效且权限足够
- **404 Not Found**: 确认仓库/资源是否存在
- **Rate Limit exceeded**: 降低请求频率或增加 Token 权限

## 最佳实践

1. **安全性**
   - 不要在代码中硬编码 Token
   - 使用环境变量或密钥管理服务
   - 定期轮换访问令牌

2. **性能优化**
   - 批量操作减少 API 调用
   - 使用分页获取大量数据
   - 缓存频繁访问的数据

3. **团队协作**
   - 为 PR 和 Issue 使用清晰的模板
   - 及时响应审查意见
   - 保持 commit 信息规范

## 依赖项

- Python ≥ 3.8 (如需脚本执行)
- PyGithub 或 requests 库 (Python SDK)
- GitHub CLI (可选，推荐)

## 版本历史

- v1.0.0 (2026-06-12): 初始版本，包含核心功能
