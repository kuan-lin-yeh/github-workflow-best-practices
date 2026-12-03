# Code Review — best practices

Research date: 2026-11-25.

Externally sourced guidance on **what** a code reviewer should look at and **where** to put the
effort: Google's engineering practices, Microsoft's engineering playbook and review research, and
Apple-led open-source projects. It exists so reviewer docs, review automation, and individual review
comments can cite one place instead of re-deriving the rules. The guides describe review criteria and
priorities; they say little about how a review pass is executed, and nothing here prescribes tooling.

> Quotes below are reproduced verbatim from the linked pages (checked against the published source
> text on the research date; Markdown emphasis is kept as in the source). Deep doc URLs drift — if a
> link 404s or the wording no longer matches, re-fetch the page and refresh both the quote and the
> link (per [doc-accuracy.md](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md)).

This doc holds only externally sourced guidance (per [doc-accuracy.md §8](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md)).
Reviewing a design or spec is covered by [`design-review-best-practices.md`](design-review-best-practices.md);
writing the PR itself by [`github-pr-best-practices.md`](github-pr-best-practices.md).

---

## 1. The approval standard

From Google's [The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html):

> "reviewers should favor approving a CL once it is in a state where it definitely improves the
> overall code health of the system being worked on, even if the CL isn't perfect."

> "there is no such thing as "perfect" code—there is only _better_ code."

The floor is equally explicit, from
[What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html):

> "Don't accept CLs that degrade the code health of the system."

So a review blocks a change for problems that make the code worse, not for the distance between the
change and an ideal version of it. Polish that should not block is labelled as such (§5).

## 2. What to look for, in priority order

Google's [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
orders the review surface; the most important item comes first:

| Aspect | Guidance |
|---|---|
| **Design** | "The most important thing to cover in a review is the overall design of the CL." The guide asks whether the pieces interact sensibly and whether the change belongs in this codebase at all. |
| **Functionality** | Whether the change does what the author intended, and whether that is good for its users — end users and the developers who will use the code later. |
| **Complexity** | ""Too complex" usually means **"can't be understood quickly by code readers."**" Over-engineering is part of it: "Encourage developers to solve the problem they know needs to be solved *now*, not the problem that the developer speculates *might* need to be solved in the future." |
| **Tests** | "Make sure that the tests in the CL are correct, sensible, and useful." "Will the tests actually fail when the code is broken?" |
| **Naming** | A name should communicate what the item is or does without becoming hard to read. |
| **Comments** | "Usually comments are useful when they **explain why** some code exists, and should not be explaining *what* some code is doing." |
| **Style and consistency** | Follow the style guide; where it is silent, stay consistent with the surrounding code; personal style preferences do not block a change. |
| **Documentation** | Docs change when the change alters how code is built, tested, released, or used. |
| **Every line** | "In the general case, look at *every* line of code that you have been assigned to review." Data files, generated code, and large data structures may be scanned. |
| **Context** | Judge the change in the context of the whole file and system, not only the lines in the diff. |

Microsoft's [reviewer guidance](https://microsoft.github.io/code-with-engineering-playbook/code-reviews/process-guidance/reviewer-guidance/)
puts the same weight on design and correctness:

> "Since parts of reviews can be automated via linters and such, human reviewers can focus on
> architectural and functional correctness."

## 3. Reading order

From Google's [Navigating a CL in review](https://google.github.io/eng-practices/review/reviewer/navigate.html):

> "Does the change make sense? Does it have a good description?"

> "Look at the most important part of the change first."

The rest of the change follows once the main part is understood; a change that should not happen at
all is declined early rather than polished line by line. Microsoft's research explains why
understanding comes first (§7).

## 4. What reviewers should not spend time on

- **Anything a tool checks.** Formatting, lint, and compilation belong to automation (Microsoft,
  quoted in §2); reviewer attention goes to design and correctness.
- **Out-of-scope issues.** From Microsoft's
  [reviewer guidance](https://microsoft.github.io/code-with-engineering-playbook/code-reviews/process-guidance/reviewer-guidance/):
  "Don't block the current PR due to issues that are out of scope."
- **Personal preference.** Google: style that the style guide does not require is not a reason to
  block a change (§2, *Style and consistency*).

## 5. Writing review comments

From Google's [How to write code review comments](https://google.github.io/eng-practices/review/reviewer/comments.html):

> "Be kind."

> "Explain your reasoning."

> "Balance giving explicit directions with just pointing out problems and letting the developer
> decide."

> "Encourage developers to simplify code or add code comments instead of just explaining the
> complexity to you."

Label comments that do not block, so the author can prioritise (same page):

> "Nit: This is a minor thing. Technically you should do it, but it won’t hugely impact things."

> "Optional (or Consider): I think this may be a good idea, but it’s not strictly required."

> "FYI: I don’t expect you to do this in this CL, but you may find this interesting to think about
> for the future."

Microsoft's [reviewer guidance](https://microsoft.github.io/code-with-engineering-playbook/code-reviews/process-guidance/reviewer-guidance/)
agrees on tone and labels:

> "Prefix a “point of polish” with “Nit:”."

> "Prefer asking questions above making statements."

## 6. Pushback and "clean it up later"

From Google's [Handling pushback in code reviews](https://google.github.io/eng-practices/review/reviewer/pushback.html):

> "When a developer disagrees with your suggestion, first take a moment to consider if they are
> correct."

When they are not, the reviewer explains again — politely, showing they understood the reply. On
deferring cleanup, the same page is firm:

> "If a CL introduces new complexity, it must be cleaned up before submission unless it is an
> emergency."

## 7. What the research says review is for

Bacchelli and Bird studied code review at Microsoft
([Expectations, Outcomes, and Challenges of Modern Code Review](https://www.microsoft.com/en-us/research/publication/expectations-outcomes-and-challenges-of-modern-code-review/),
ICSE 2013). From the abstract:

> "reviews are less about defects than expected"

> "code and change understanding is the key aspect of code reviewing"

The abstract also names knowledge transfer, team awareness, and alternative solutions as outcomes.
Hence §3: a reviewer who has not understood the change cannot judge its design.

## 8. Apple

Apple publishes no internal code-review guidance that this research found. Its open-source projects
state only a few review rules, all consistent with the above:

- [Swift — Contributing](https://www.swift.org/contributing/): "All significant changes, by all
  developers, must be reviewed before they are committed to the repository." and "Small changes are
  preferred whenever possible."
- [WebKit — Commit and Review Policy](https://webkit.org/commit-and-review-policy/): reviewers are
  expected "to do their best to check for bugs or other problems with the patch."

These are project policies of Apple-led communities, not statements of Apple's internal practice.
