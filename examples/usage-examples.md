# 基础使用示例

## 示例 1: 仓库管理

### 克隆仓库
```bash
# 使用 GitHub CLI 克隆
gh repo clone octocat/Hello-World

# 或使用 Git
git clone https://github.com/octocat/Hello-World.git
```

### 创建新仓库
```bash
gh repo create my-new-repo --public --description "My new repository"
```

## 示例 2: Pull Request 工作流

### 完整的 PR 流程
```bash
# 1. 从 main 分支创建新分支
git checkout -b feature/add-login-page

# 2. 进行代码修改
echo "Login page implementation" >> README.md

# 3. 提交更改 (使用 Conventional Commits 格式)
git add .
git commit -m "feat: add login page"

# 4. 推送到远程仓库
git push origin feature/add-login-page

# 5. 创建 Pull Request
gh pr create \
  --title "Add login page" \
  --body "## 概述\n\n添加用户登录页面功能。\n\n## 变更内容\n\n- 新增登录表单组件\n- 集成认证 API\n- 添加单元测试\n\n## 测试情况\n\n- [x] 本地测试通过\n- [x] 单元测试覆盖\n- [ ] 手动测试完成"
```

### 审查和合并 PR
```bash
# 查看 PR 列表
gh pr list --state open

# 审查特定 PR
gh pr review 42 --approve --body "代码质量良好，可以合并"

# 合并 PR (squash 方式)
gh pr merge 42 --squash --delete-branch
```

## 示例 3: Issue 管理

### 创建 Issue
```bash
gh issue create \
  --title "Bug: 用户无法重置密码" \
  --body "## 问题描述\n\n用户在点击'忘记密码'链接后，没有收到重置邮件。\n\n## 复现步骤\n\n1. 登录页面点击'忘记密码'\n2. 输入注册邮箱\n3. 点击发送\n4. **未收到邮件**\n\n## 期望行为\n\n应该收到包含重置链接的邮件。\n\n## 环境\n\n- 浏览器: Chrome 120\n- 操作系统: macOS Sonoma" \
  --label "bug,priority-high" \
  --assignee @me
```

### 批量管理 Issue
```bash
# 查看所有开放的 Issue
gh issue list --state open --limit 20

# 按标签筛选
gh issue list --state open --label "bug"

# 关闭已解决的 Issue
gh issue list --state open --label "resolved" --json number --jq '.[].number' | xargs -I {} gh issue close {}
```

## 示例 4: 代码审查自动化

### 使用 Python SDK 进行自动化审查
```python
from github_integration import GitHubClient, CodeReviewer

def auto_review_pr(pr_number: int):
    """自动审查 Pull Request"""
    
    # 初始化客户端
    client = GitHubClient(token="your_github_token")
    
    # 获取 PR 信息
    pr = client.get_pull_request(
        owner="your-org",
        repo="your-repo",
        number=pr_number
    )
    
    # 执行代码分析
    reviewer = CodeReviewer()
    analysis_result = reviewer.analyze_changes(pr)
    
    # 如果发现问题，添加评论
    if analysis_result.has_issues:
        for issue in analysis_result.issues:
            client.create_review_comment(
                pr_number=pr_number,
                body=issue.description,
                path=issue.file_path,
                line=issue.line_number
            )
        
        # 请求修改
        client.request_changes(
            pr_number=pr_number,
            body=f"发现 {len(analysis_result.issues)} 个问题需要修复"
        )
    else:
        # 通过审查
        client.approve_pr(
            pr_number=pr_number,
            body="✅ 代码审查通过！"
        )

# 使用示例
auto_review_pr(42)
```

## 示例 5: 仓库统计分析

### 获取贡献者信息
```bash
# 获取 Top 10 贡献者
gh api repos/owner/repo/contributors | jq '.[:10] | .[] | "\(.login): \(.total_commits) commits"'

# 查看最近一周的提交活动
gh api repos/owner/repo/commits?since=$(date -v-7d +%Y-%m-%dT%H:%M:%SZ) | jq '.[] | .commit.message'
```

### 生成项目报告
```bash
#!/bin/bash
# generate_report.sh - 生成项目状态报告

REPO="owner/repo"
DATE=$(date +%Y-%m-%d)

echo "📊 项目报告 - $DATE"
echo "=========================="

# 统计 Issues
OPEN_ISSUES=$(gh issue list --state open --limit 1000 | wc -l)
CLOSED_ISSUES=$(gh issue list --state closed --limit 1000 | wc -l)
echo "📋 Issues: $OPEN_ISSUES 开放 / $CLOSED_ISSUES 已关闭"

# 统计 PRs
OPEN_PRS=$(gh pr list --state open --limit 1000 | wc -l)
MERGED_PRS=$(gh pr list --state merged --limit 1000 | wc -l)
echo "🔄 PRs: $OPEN_PRS 开放 / $MERGED_PRS 已合并"

# 最近活跃度
RECENT_COMMITS=$(gh api repos/$REPO/commits?per_page=5 | jq length)
echo "📝 最近提交: $RECENT_COMMITS 次"

echo ""
echo "报告生成完成!"
```

## 高级技巧

### 使用 GitHub Actions 自动化工作流
```yaml
# .github/workflows/auto-review.yml
name: Auto Code Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run automated review
        uses: github-integration-skill/auto-review@v1
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          pr-number: ${{ github.event.pull_request.number }}
```

### 批量操作脚本
```python
import subprocess
from typing import List

class BatchOperations:
    def __init__(self, token: str):
        self.token = token
    
    def close_stale_issues(self, days: int = 30):
        """关闭超过指定天数未更新的 Issue"""
        import datetime
        
        stale_date = datetime.datetime.now() - datetime.timedelta(days=days)
        
        issues = self._run_gh_command([
            'issue', 'list',
            '--state', 'open',
            '--json', 'number,updatedAt'
        ])
        
        for issue in issues:
            updated_at = datetime.datetime.fromisoformat(issue['updatedAt'].replace('Z', '+00:00'))
            if updated_at < stale_date:
                self._run_gh_command(['issue', 'close', str(issue['number'])])
                print(f"Closed stale issue #{issue['number']}")
    
    def _run_gh_command(self, args: List[str]):
        cmd = ['gh'] + args + ['--token', self.token]
        result = subprocess.run(cmd, capture_output=True, text=True)
        return json.loads(result.stdout)

# 使用示例
batch = BatchOperations(token="your_token")
batch.close_stale_issues(days=60)
```

## 最佳实践建议

1. **始终使用分支**: 不要直接在 main/master 分支上开发
2. **写清晰的 Commit 信息**: 使用 Conventional Commits 格式
3. **保持 PR 小而聚焦**: 每个 PR 只做一件事
4. **及时响应审查**: 不要让 PR 悬挂太久
5. **使用标签组织**: 合理使用 Issue 和 PR 标签
6. **编写测试**: 确保代码变更可验证
7. **文档同步更新**: 代码和文档一起维护
