---
name: commit-generator
description: "Generate a Git commit message based on staged changes, following the project's commit format conventions. This skill should be used when the user asks to generate a commit message, write a commit, or summarize staged changes for commit. Trigger keywords: commit, commit message, 提交信息, staged changes, 暂存更改."
---

# Commit Message Generator

Generate concise and well-formatted Git commit messages by analyzing staged changes
(`git diff --cached`) against the project's commit history conventions.

## Commit Format Convention

The project uses the following commit message format:

```
type(scope): #issue-number：description
```

- `type` — one of: `feat`, `fix`, `refactor`, `chore`, `style`, `docs`, `test`
- `scope` — module/component name, common scopes include:
  - `modelDesigner` — 数据建模设计器
  - `graph` — 画布/图形相关
  - `entity` — 实体相关
  - `graphTabStore` — 画布标签状态管理
  - `数据建模` — 数据建模中文 scope (less common)
- `issue-number` — the issue/task number (e.g. `#50604`)
- `description` — short Chinese description of what was changed (imperative mood)

## Workflow

To generate a commit message, follow these steps:

1. **Check git history** to confirm the current format convention:
   ```bash
   git log --oneline -20
   ```

2. **Get staged changes summary** to understand which files changed:
   ```bash
   git diff --cached --stat
   ```

3. **Get detailed diff** to understand the nature of changes:
   ```bash
   git diff --cached
   ```

4. **Analyze the changes** to determine:
   - The primary **type** of change (`feat` for new features, `fix` for bug fixes, `refactor` for code restructuring)
   - The appropriate **scope** based on which module/directory the changes affect
   - The **issue number** from the branch name or recent commits
   - A concise **description** summarizing the core change in Chinese

5. **Produce the final commit message** and present it to the user along with a brief change summary table.

## Guidelines

- Prefer extracting the issue number from the branch name or recent commit messages.
- If multiple files are changed, identify the dominant theme for the description.
- Keep the description under 20 Chinese characters when possible.
- Use `refactor` when changes primarily restructure code without adding features or fixing bugs.
- Use `feat` when new functionality is added.
- Use `fix` when bugs are resolved.
- When in doubt about the scope, default to the module directory name.
