# GitHub Pull Request — authoring best practices

GitHub's own published guidance for writing a pull request (PR) that is easy to review,
focused on the **title and description**. It exists so docs and workflows can cite one
place instead of re-deriving the rules.

> Quotes below are reproduced from the linked official pages and attributed to their
> source. Deep doc URLs drift — if a link 404s or the wording no longer matches, re-fetch
> the page and refresh both the quote and the link (per [doc-accuracy.md](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md)).

This doc holds only GitHub's externally-sourced guidance (per [doc-accuracy.md §8](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md)); project-specific PR conventions belong in the adopting repository's own docs.

---

## 1. Official guidance — title, description, scope, self-review

From GitHub's [Helping others review your changes](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/getting-started/helping-others-review-your-changes) (checked 2026-12-01):

> *"Small, focused pull requests are easier to review and safer to merge."* — "Write small pull requests" ("When a change grows large, consider splitting it into smaller pull requests that each serve one purpose.")

> *"A clear title and description help reviewers understand the problem, the approach, and the result."* — "Provide context and guidance"

> *"Reviewing your own pull request before asking others to review it helps you catch mistakes early."* — "Review your own pull request first" ("A self-review can include reading the diff, checking for accidental changes, and making sure relevant builds or tests have run.")

> *"Connecting a pull request to issues or projects shows how the work fits into the larger project."* — "Link to related issues or projects"

The same page also highlights two supporting practices:

- **Review for security:** pay special attention when a PR changes dependencies, authentication, permissions, workflows, or code handling sensitive data; use dependency review and code scanning signals.
- **Highlight status with labels:** use status labels so reviewers know whether a PR is ready for review, blocked, or still in progress.

## 2. What the description should contain

GitHub's PR-template guidance recommends a template that asks for:

> "A reference to a related issue in your repository."
> "A description of the changes proposed in the pull request."
> "@mentions of the person or team responsible for reviewing proposed changes."

If the repo provides a PR template, fill every section rather than deleting it. GitHub
looks for it in several locations — `pull_request_template.md` in the repo root, in `docs/`,
or in a hidden `.github/` directory — and supports multiple named templates under a
`PULL_REQUEST_TEMPLATE/` subdirectory of the root, `docs/`, or `.github/`. Check all of
these before concluding there is no template.

## 3. Linking an issue (and auto-closing when appropriate)

Reference the related issue in the PR **description**. Use a **closing keyword** only when
this PR fully resolves the issue — it then closes the issue automatically on merge. If the
PR merely relates to an issue, or leaves work outstanding, use a plain `#123` reference (no
keyword) so nothing is closed prematurely. GitHub's supported closing keywords are
case-insensitive and accept an optional colon (`Closes #10`, `CLOSES: #10`):

| Keyword family | Forms |
|---|---|
| close | `close`, `closes`, `closed` |
| fix | `fix`, `fixes`, `fixed` |
| resolve | `resolve`, `resolves`, `resolved` |

Auto-close fires only when the PR merges into the repository's **default branch**.
Cross-repo form: `owner/repo#123`.

## 4. Single-commit PRs inherit the commit message

When a PR is opened from a comparison that contains a single commit, GitHub pre-fills the
title and description from that commit's subject and body — so a good commit message gives
you a good PR title by default. This is long-standing GitHub behavior but is **not** stated
on the official authoring pages cited below, so treat it as a convenience, not a documented
guarantee, and still check the result against §1.

---

## 5. Checklist for opening a PR

- [ ] **Scope** — small and single-purpose; split anything that does two things.
- [ ] **Title** — clear and specific enough that a reviewer understands the change at a
      glance (GitHub's clear-title bar, §1).
- [ ] **Description** — explains *why*, summarizes *what* changed, lists how it was
      verified (a Test plan when behaviour changed).
- [ ] **Issue link** — reference the related issue in the **description**; use a closing
      keyword (`Closes` / `Fixes` / `Resolves` #N) only when this PR fully resolves it (it
      auto-closes on merge to the default branch), otherwise a plain `#N` or no link.
- [ ] **Template** — fill the PR template if present (root, `docs/`, or `.github/`; or a
      named template under a `PULL_REQUEST_TEMPLATE/` subdirectory) (§2).
- [ ] **Self-review** — read, build, and test the diff yourself before requesting review.

---

## Reference

- [Helping others review your changes](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/getting-started/helping-others-review-your-changes)
  — small/focused PRs, clear title + description, self-review, link issues.
- [Creating a pull request template for your repository](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository)
  — what a description should contain.
- [Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
  — closing keywords.
