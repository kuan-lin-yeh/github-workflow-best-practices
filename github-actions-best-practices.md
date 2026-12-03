# GitHub Actions Workflow — Best Practices

Externally sourced guidance for authoring secure, fast, and maintainable GitHub Actions
workflows. It synthesizes official GitHub Actions documentation, OpenSSF Scorecard security
checks (cited directly by GitHub's own security reference), and observed workflow patterns from
major open-source repositories maintained by Apple, Google, and Microsoft.

> Quotes formatted as `> *"..."*` are reproduced verbatim from the linked official pages. Deep
> doc URLs drift — if a link 404s or the wording no longer matches, re-fetch the page and refresh
> both the quote and the link (per [doc-accuracy.md](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md)).

This document contains only externally sourced practices and observed industry evidence (per
[doc-accuracy.md §8](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md)). Project-specific CI pipeline details belong in the adopting repository's own docs.

---

## 1. Security hardening (GitHub Docs + OpenSSF Scorecard)

### 1.1 Principle of least privilege for `GITHUB_TOKEN`

From GitHub's [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use):

> *"It's good security practice to set the default permission for the GITHUB_TOKEN to read access only for repository contents. The permissions can then be increased, as required, for individual jobs within the workflow file."*

OpenSSF Scorecard's `Token-Permissions` check similarly awards its highest score when top-level
`permissions:` is restricted (`contents: read` or `{}`) and any write permission is granted only
at the individual job level. Declaring top-level `permissions:` prevents a newly added job from
silently inheriting broader repository defaults.

### 1.2 Pin third-party actions and keep them updated

From GitHub's [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use):

> *"Pin references to actions to a commit SHA in your workflow files. This helps mitigate the risk of a bad actor adding a backdoor to the action's repository, as they would need to generate a SHA-1 collision for a valid Git object payload."*

> *"The best measure is to lock your workflow dependencies with a lockfile. This records the exact commit for every action your workflows depend on, including transitive dependencies, and verifies the identity of each source repository at run time. This is the strongest protection available, and supersedes SHA pinning for repositories that adopt it."*

When pinning by commit SHA, place the release tag as an inline comment on the same line (for
example, `actions/checkout@<sha> # v7.0.1`) so both humans and Dependabot can track the version;
GitHub documents that Dependabot updates inline version comments when bumping SHA-pinned actions.

> *"You can use Dependabot to ensure that references to actions and reusable workflows used in your repository are kept up to date."*

OpenSSF Scorecard's
[`Pinned-Dependencies`](https://github.com/ossf/scorecard/blob/main/docs/checks.md#pinned-dependencies)
check also treats a `uses:` reference to a tag as pinned when that tag is backed by a published
GitHub [immutable release](https://docs.github.com/en/actions/how-tos/create-and-publish-actions/using-immutable-releases-and-tags-to-manage-your-actions-releases).

### 1.3 Mitigate script injection

From GitHub's [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use):

> *"For inline scripts, the preferred approach to handling untrusted input is to set the value of the expression to an intermediate environment variable."*

Never interpolate `${{ ... }}` expressions carrying untrusted or event-derived values (such as
PR titles, branch names, commit messages, or comment bodies) directly into `run:` shell scripts.
Pass them through step `env:` variables and double-quote the shell variable expansion (`"$VAR"`).

### 1.4 Avoid dangerous triggers and untrusted code checkouts

From GitHub's [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use):

> *"Avoid using the pull_request_target workflow trigger if it's not necessary. For privilege separation between workflows, workflow_run is a better trigger. Only use these workflow triggers when the workflow actually needs the privileged context."*

Workflows triggered by `pull_request_target` or `workflow_run` run in a privileged context (with
write-capable defaults, access to secrets, and the default branch's cache scope). They must not
check out and execute untrusted fork code; artifacts crossing from an untrusted job to a
privileged job must be treated as untrusted input.

### 1.5 Minimize credential persistence on checkout

When jobs do not need to push commits or tags back to the repository, pass
`persist-credentials: false` to `actions/checkout` so the Git token is not left in `.git/config`
for subsequent steps. (Observed across Google's `google/guava` and `google/osv-scanner`
workflows.)

### 1.6 Protect workflow files and scan workflows statically

GitHub's [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)
recommends using `CODEOWNERS` to require designated reviewer approval on `.github/workflows`,
enabling GitHub Code Scanning (CodeQL) for GitHub Actions, and running OpenSSF Scorecards to
catch vulnerable workflow patterns. Static workflow linters such as `actionlint` (paired with
`shellcheck`) complement these checks by catching invalid expressions, context misuse, and shell
bugs before merge.

---

## 2. Correctness and required status checks

### 2.1 Avoid workflow-level `paths:` filters on required workflows

From GitHub's [Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks):

- When a workflow is skipped by path filtering, branch filtering, or a commit message, associated
  required checks remain in a `"Pending"` state and block merging. GitHub's guidance:

  > *"Avoid requiring workflows that can be skipped."*

- By contrast, a **job** skipped by an `if:` conditional reports `"Success"` (GitHub treats
  `success`, `skipped`, and `neutral` as passing check statuses).

### 2.2 Aggregate parallel or conditional jobs into one stable required check

From GitHub's [Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks):

- If a dependent job only uses `needs:` without `always()`, a failure in an upstream job causes
  the dependent job to be skipped, which may not block merging. GitHub's guidance:

  > *"Use always() with needs for required checks that depend on other jobs."*

Combining job-level `if:` path classification with a single final aggregator job
(`if: always() && !cancelled()`) lets branch protection require one stable check name while
safely skipping irrelevant jobs on docs-only or tooling-only PRs and still failing if any
upstream job failed or was cancelled.

### 2.3 Support `merge_group` when using merge queues

GitHub's [Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)
and [Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)
specify that if a repository enables merge queues, workflows reporting required checks must also
listen to the `merge_group` event, or the merge queue will wait indefinitely for the check.

---

## 3. Reliability, resource limits, and concurrency

### 3.1 Control concurrency — cancel stale PR runs, not default-branch runs

GitHub's [Control workflow concurrency](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)
documents using `concurrency:` with a dynamic `group:` key (including `github.workflow` and the
PR number or ref) and `cancel-in-progress:` to prevent redundant runs from consuming runner
capacity.

Standard practice for CI workflows is to cancel in-progress runs on `pull_request` events (so
rapidly pushed commits do not queue stale checks) while **not** cancelling `push` runs on the
default branch (so post-merge verification and cache/artifact updates complete cleanly).

### 3.2 Set explicit `timeout-minutes` on every job

GitHub Actions defaults each job's timeout to 360 minutes (6 hours). Setting explicit, tight
`timeout-minutes` per job (for example, 5 minutes for lightweight checks and 15–20 minutes for
build/test jobs) prevents hung processes from burning runner minutes and stalling PR feedback.

### 3.3 Set explicit `defaults.run.shell` and strict shell flags

Setting `defaults: run: shell: bash` at the workflow level ensures consistent shell behavior
across jobs and platforms. For multi-line Bash scripts, enabling strict mode (`set -euo pipefail`)
ensures unbound variables and pipeline failures abort the step immediately (GitHub's default Bash
invocation passes `-eo pipefail`, which does not enable `-u`).

### 3.4 Set explicit `retention-days` on uploaded artifacts

`actions/upload-artifact` defaults to the repository's retention period (up to 90 days). Setting
an explicit `retention-days` appropriate to the artifact's purpose (for example, 1 day for
ephemeral cross-job handoffs and 7–14 days for CI test results or preview packages) avoids
unbounded storage accumulation.

---

## 4. Performance and cost optimization

### 4.1 Right-size runners: `ubuntu-slim` for lightweight jobs

GitHub's [GitHub-hosted runners reference](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)
and [Choosing the runner for a job](https://docs.github.com/en/actions/using-jobs/choosing-the-runner-for-a-job)
document single-CPU container runners (`ubuntu-slim`: 1 vCPU, 5 GB RAM, 14 GB SSD, x64) designed
for lightweight automation tasks, issue handling, and short-running jobs rather than heavy CI/CD
builds. Because `ubuntu-slim` runs in an unprivileged container rather than a full VM, it is
well-suited for path classifiers, linters, status aggregators, and API-publishing jobs that rely
on standard CLI tools (`bash`, `git`, `curl`, `jq`, `python3`, and `shellcheck` were listed as
preinstalled in
[`actions/runner-images` `ubuntu-slim-Readme.md`](https://github.com/actions/runner-images/blob/main/images/ubuntu-slim/ubuntu-slim-Readme.md)
when verified on 2026-11-26; check the image manifest if relying on additional packages).

### 4.2 Cache dependencies deliberately and avoid cache-save races

From GitHub's [Dependency caching reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching):

- Cache keys should incorporate the runner OS and a `hashFiles(...)` digest of the dependency
  manifests or lockfiles so a new cache is created automatically when dependencies change.
- Caches are immutable once written; on a cache miss, `actions/cache` saves the cache at job
  completion.
- Caches created on a pull request are scoped to the PR's merge ref (`refs/pull/.../merge`) and
  cannot be read by the default branch or sibling PRs; a trusted default-branch workflow keeps the
  shared base cache warm.
- When multiple parallel jobs share the same cache key, having only the job that restores the full
  dependency superset save the cache — and using `actions/cache/restore` in read-only sibling
  jobs — prevents a faster partial-restore job from racing on a miss and writing an incomplete
  cache under the shared key.

### 4.3 Parallelize independent jobs of similar duration; skip unnecessary work

- Independent checks of comparable runtime (for example, format, unit tests, packaging) should
  fan out in parallel to minimize wall-clock PR latency rather than chaining sequentially.
- Skip redundant setup steps when not needed (for example, skipping `actions/checkout` in a
  path-classifier job on non-PR events, or setting `check-latest: false` / `skip-lts-prepass: true`
  in `actions/setup-dotnet` when preinstalled runner runtimes already satisfy the requirement).
- Extract repeated multi-step setup (SDK installation + cache restore) into a local composite
  action under `.github/actions/` or a reusable workflow (`workflow_call`) so changes stay in one
  place.

---

## 5. Observed patterns in flagship open-source repositories

The table below records concrete workflow patterns observed in public repositories maintained by
Apple, Google, and Microsoft (inspected 2026-11-26 via the GitHub API). Following [doc-accuracy.md §8](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md), these are cited as representative industry evidence, not
as vendor-authored standards documents.

| Organization | Repositories inspected | Notable workflow patterns observed |
|---|---|---|
| **Microsoft** | `microsoft/TypeScript` (`.github/workflows/ci.yml`) | Top-level `permissions: contents: read`; full commit-SHA pinning with `# vX.Y.Z` comments; workflow-level `defaults.run.shell: bash`; local composite actions (`./.github/actions/setup-go`); `merge_group` trigger; `ubuntu-slim` for lightweight jobs (`package-feed-proxy`). |
| **Google** | `google/guava` (`.github/workflows/ci.yml`), `google/osv-scanner` (`.github/workflows/checks.yml`), `google/googletest` (`.github/workflows/ci.yml`) | Top-level `permissions: {}` with explicit per-job grants (`osv-scanner`); `persist-credentials: false` on `actions/checkout`; full commit-SHA pinning with `# vX.Y.Z` comments; PR-only concurrency cancellation (`guava`); staggered `cron` minute (`40 * * * *`) to avoid top-of-the-hour runner spikes (`googletest`); reusable workflows (`./.github/workflows/bazel.yml`); `if: failure()` diagnostic reporting (`guava`). |
| **Apple** | `apple/swift-collections` (`.github/workflows/pull_request.yml`), `apple/swift-nio` (`.github/workflows/pull_request.yml`), `swiftlang/github-workflows` | Top-level `permissions: contents: read`; explicit `pull_request.types: [opened, reopened, synchronize]`; centralized organization-level reusable workflows (`workflow_call` in `swiftlang/github-workflows`) to keep CI uniform across packages; `strategy.fail-fast: false` on multi-version matrices (`swift-nio`). |

---

## References

- [Secure use reference — GitHub Docs](https://docs.github.com/en/actions/reference/security/secure-use)
- [Troubleshooting required status checks — GitHub Docs](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)
- [Control workflow concurrency — GitHub Docs](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)
- [Dependency caching reference — GitHub Docs](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching)
- [GitHub-hosted runners reference — GitHub Docs](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)
- [Managing a merge queue — GitHub Docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)
- [OpenSSF Scorecard Checks (`Token-Permissions`, `Pinned-Dependencies`, `Dangerous-Workflow`)](https://github.com/ossf/scorecard/blob/main/docs/checks.md)
