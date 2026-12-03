# GitHub Workflow Best Practices

Cross-project objective best practices for code review, design review, GitHub issues/templates, pull requests, GitHub Actions security/performance, and repository folder layouts.

## Contents

- [`code-review-best-practices.md`](code-review-best-practices.md) — Externally sourced code-review guidance (Google, Microsoft, Apple-led OSS).
- [`design-review-best-practices.md`](design-review-best-practices.md) — Externally sourced design-review and architecture-decision guidance.
- [`github-issue-best-practices.md`](github-issue-best-practices.md) — GitHub's official issue authoring and YAML issue form / template best practices.
- [`github-pr-best-practices.md`](github-pr-best-practices.md) — GitHub's official PR authoring best practices (title, description, scope, self-review).
- [`github-actions-best-practices.md`](github-actions-best-practices.md) — GitHub Actions security hardening, SHA pinning, concurrency, caching, and OSS patterns.
- [`repo-layout-reference.md`](repo-layout-reference.md) — Observed repository folder layouts across Microsoft, Google, and Apple flagship repos.

## Usage via `git subtree`

Add to a repository:

```bash
git subtree add --prefix=docs/best-practices/github-workflow https://github.com/kuan-lin-yeh/github-workflow-best-practices.git main --squash
```

Pull updates:

```bash
git subtree pull --prefix=docs/best-practices/github-workflow https://github.com/kuan-lin-yeh/github-workflow-best-practices.git main --squash
```

> Note: Merge PRs containing `git subtree add` / `pull` using **Create a merge commit** so Git preserves the `git-subtree-*` trailers for future pulls.
