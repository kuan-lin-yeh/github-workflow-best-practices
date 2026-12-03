# GitHub Issue — authoring and template best practices

GitHub's published guidance for authoring issues and configuring repository issue templates
and issue forms.

> Guidance below is summarized from the linked official GitHub Docs pages (checked 2026-12-01).
> Deep doc URLs and preview features (such as YAML issue forms) evolve over time — if a link
> 404s or schema behavior changes, re-fetch the linked page and update this doc (per
> [doc-accuracy.md](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md)).

For pull request authoring guidance see [`github-pr-best-practices.md`](github-pr-best-practices.md).
This doc holds only externally-sourced GitHub guidance (per [doc-accuracy.md §8](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md)); project-specific issue title, label, and template conventions belong in the adopting repository's own docs.

---

## 1. Authoring effective issues

From GitHub's [Quickstart for GitHub Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/quickstart)
and [Best practices for Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/best-practices-for-projects):

- **Descriptive title:** Write a title that conveys at a glance what the issue is about.
- **Purposeful description:** Explain why the issue exists and include all details needed to
  resolve it. For bug reports, include steps to reproduce, expected behavior, and actual behavior.
- **Break down large work:** Split large issues into smaller, focused issues (using sub-issues
  for hierarchy and issue dependencies for blocking/blocked-by relationships). Smaller issues
  enable parallel work and lead to smaller, easier-to-review pull requests.
- **Communicate ownership and status with metadata:**
  - **Assignees** communicate responsibility.
  - **Labels** categorize issues (e.g., `bug`, `enhancement`, `question`, `good first issue`) so
    contributors can filter and triage them.
  - **Issue types** classify and manage different types of work across an organization and
    user-owned repositories (up to 25 account-level types; defaults are `Task`, `Bug`, and
    `Feature`).
  - **Milestones** group issues toward a date-based target.
  - **Projects** track status, priority, and iteration metadata in custom views.
- **Maintain a single source of truth:** Track each piece of metadata (such as target ship dates
  or status) in one place rather than duplicating it across multiple fields; Projects
  automatically reflect changes to assignees, milestones, and labels.
- **Link related work:** Type `#` to reference related issues and pull requests, and use
  `@mentions` to notify relevant collaborators or teams.

### Issue types vs. labels

From GitHub's [Managing issue types](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/managing-issue-types),
[About the issue type field](https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields/about-the-issue-type-field),
and [Managing labels](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels):

- **Account-wide vs. repository-scoped:** Issue types are defined at the organization or personal
  user account level (up to 25 types) and apply consistently across all repositories owned by that
  account. Labels are defined per repository (unless an organization configures default labels for
  new repositories) and apply to issues, pull requests, and discussions.
- **Default issue types:** Every organization and user account includes three default types —
  `Task`, `Bug`, and `Feature` — which can be edited, disabled, or deleted.
- **Filtering and Projects integration:** Issue types appear on issue lists and in the issues
  themselves, support searching and filtering with the `type:` qualifier, and can be surfaced in
  GitHub Projects by enabling the `Type` field.
- **Complementary roles:** Use issue types to standardize the high-level classification of work
  across repositories, and use labels (such as `bug`, `documentation`, `enhancement`,
  `good first issue`, `help wanted`, `duplicate`, `invalid`, `question`, `wontfix`) to categorize
  issues, pull requests, and discussions within a repository.

---

## 2. Markdown templates vs. YAML issue forms

From GitHub's [About issue and pull request templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/about-issue-and-pull-request-templates)
and [Configuring issue templates for your repository](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository):

- **Choose the right format:**
  - **Markdown issue templates (`.md`)** provide free-form guidance while letting contributors
    structure the body themselves. Include valid `name:` and `about:` keys in the YAML
    frontmatter to satisfy the community profile checklist.
  - **YAML issue forms (`.yml`)** render structured web form fields (text inputs, textareas,
    dropdowns, checkboxes, file uploads) and convert responses into Markdown on submission. Use
    issue forms when you need consistent, actionable, structured information (such as package
    names, runtime versions, and reproduction steps). *(Note: GitHub Docs marks issue forms and
    the form schema as public preview and subject to change.)*
- **Storage location:** Store all issue templates in `.github/ISSUE_TEMPLATE/` on the
  repository's **default branch**. Templates on non-default branches are not shown to
  contributors.
- **Community profile checklist:** To pass GitHub's community profile check, templates must live
  in `.github/ISSUE_TEMPLATE/` and include valid `name:` and `about:` keys (for `.md`) or
  valid `name:` and `description:` keys (for `.yml`).
- **Template ordering:** GitHub lists templates alphanumerically, grouped by file type with
  `.yml` files appearing before `.md` files. Prefix filenames with zero-padded numbers (e.g.,
  `01-bug-report.yml`, `02-feature-request.yml`, `03-documentation.yml`) to control chooser
  order.

---

## 3. Issue form syntax and form schema

From GitHub's [Syntax for issue forms](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms)
and [Syntax for GitHub's form schema](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-githubs-form-schema):

### Top-level keys

Every `.yml` issue form must start with `name`, `description`, and `body`:

| Key | Required | Notes |
|---|---|---|
| `name` | Yes | Unique across all templates (`.yml` and `.md`). |
| `description` | Yes | Shown in the template chooser UI. |
| `body` | Yes | Array of form elements (`markdown`, `input`, `textarea`, `dropdown`, `checkboxes`, `upload`). |
| `title` | No | Default title pre-populated in the submission form (GitHub's sample uses `"[Bug]: "`). |
| `labels` | No | Array or comma-delimited string. Only labels that **already exist** in the repository are applied automatically. |
| `assignees` | No | Array or comma-delimited string of GitHub usernames. |
| `type` | No | Account-level issue type applied automatically (GitHub's *Syntax for issue forms* doc still phrases this as organization-level, while *Managing issue types* documents availability across both organization and user-owned repositories). |
| `projects` | No | Array or comma-delimited string (`OWNER/NUMBER`). The person opening the issue must have write permissions for the specified projects (if contributors lack write access, GitHub Docs suggests enabling the project's auto-add workflow). |

### Form elements and validations

- **`id` attribute:** Optional unique identifier (alphanumeric, `-`, `_`) on any non-`markdown`
  element; serves as the canonical key for URL query-parameter prefills.
- **Element types:**
  - `markdown`: Static explanatory text (`attributes.value`); not submitted with the issue body.
    Quote strings starting with `#` so YAML does not treat them as comments.
  - `input`: Single-line text field (`label`, `description`, `placeholder`, `value`).
  - `textarea`: Multi-line text field (`label`, `description`, `placeholder`, `value`, `render`).
    Setting `render: <language>` formats the submitted text as a fenced code block (and disables
    file-attachment expansion in that field).
  - `dropdown`: Select menu (`label`, `description`, `options`, `multiple`, `default`). Options
    must be non-empty and distinct. If `default` (0-based index) is set, `options` cannot contain
    `"None"` or `"n/a"`.
  - `checkboxes`: List of checkable items (`label`, `description`, `options` with per-option
    `label` and `required`). Supports inline Markdown links and emphasis.
  - `upload`: File upload control (`label`, `description`, `validations.accept` comma-separated
    extensions, `validations.required`), subject to GitHub's documented per-category size limits.
- **Validations:** `required: true` (enforced on **public repositories only**) and `min_length`
  (non-negative integer on `input` and `textarea`).

---

## 4. Configuring the template chooser (`config.yml`)

From [Configuring issue templates for your repository](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository):

Add `.github/ISSUE_TEMPLATE/config.yml` on the default branch to customize the chooser:

- **`blank_issues_enabled: false`:** Hides the "Open a blank issue" option for contributors
  with Read or Triage access, guiding them into structured templates. Users with Write,
  Maintain, or Admin access still see the blank-issue option (labeled *Maintainers only*).
- **`contact_links`:** Redirects out-of-scope requests (such as Q&A discussions or external
  security reporting) to the appropriate URL with a `name`, `url`, and `about` description.

---

## 5. Checklist for repository issue templates

- [ ] Templates live in `.github/ISSUE_TEMPLATE/` on the repository's default branch.
- [ ] Filenames use numeric prefixes (`01-...`, `02-...`) to control chooser order.
- [ ] Every YAML form has unique `name`, `description`, and `body`.
- [ ] Every label listed in `labels:` already exists in the repository.
- [ ] `config.yml` sets `blank_issues_enabled: false` and directs out-of-scope requests to
      external sites via `contact_links` where appropriate.
- [ ] Bug report templates ask for steps to reproduce, expected behavior, and actual behavior.

---

## Reference

- [Quickstart for GitHub Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/quickstart)
- [Managing issue types](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/managing-issue-types)
- [About the issue type field](https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields/about-the-issue-type-field)
- [Managing labels](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels)
- [Best practices for Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/best-practices-for-projects)
- [About issue and pull request templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/about-issue-and-pull-request-templates)
- [Configuring issue templates for your repository](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository)
- [Syntax for issue forms](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms)
- [Syntax for GitHub's form schema](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-githubs-form-schema)
