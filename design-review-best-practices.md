# Design Review Best Practices

Research date: 2026-07-23.

This note distils external design-review and architecture-decision guidance. Repository-specific review mechanics belong in the adopting repository's own workflow conventions rather than in this best-practices note.

## Source Basis

- Google Research describes design review as an early software-lifecycle phase where
  stakeholders assess design viability, surface costly mistakes, and find inconsistencies before
  implementation. Their large-scale study of design-review approvals also frames review velocity
  as a workflow problem, not only an individual-reviewer effort problem.
  Source: <https://research.google/pubs/improving-design-reviews-at-google/>
- Google Engineering Practices treats overall design as the most important code-review surface:
  reviewers should ask whether the change belongs in the codebase, integrates with the system,
  and avoids unnecessary complexity. That guidance is code-review-specific, but it explains why
  design defects should be raised early and not deferred until line-by-line review.
  Source: <https://google.github.io/eng-practices/review/reviewer/looking-for.html>
- Google's review navigation guidance says to take a broad view first, then inspect the main
  parts of the change before the rest. Applied to design documents, this means reviewers should
  first validate the problem, scope, decision, and main architectural boundary before polishing
  details.
  Source: <https://google.github.io/eng-practices/review/reviewer/navigate.html>
- Google Documentation Best Practices distinguishes design docs from living implementation
  documentation: design docs are for collecting feedback before implementation, then become
  archives of decisions rather than partially current user docs.
  Source: <https://google.github.io/styleguide/docguide/best_practices.html>
- Google Cloud ADR guidance says an ADR should capture key options, requirements that drive the
  decision, and the decision itself. Their suggested outline includes context, functional and
  non-functional requirements, impacted critical user journeys, key options, and reasons for the
  accepted choice.
  Source: <https://docs.cloud.google.com/architecture/architecture-decision-records>
- Martin Fowler's ADR guidance emphasizes short decision records with context, decision,
  ramifications, serious alternatives with pros and cons, consequences, confidence, and triggers
  for reevaluation.
  Source: <https://martinfowler.com/bliki/ArchitectureDecisionRecord.html>
- Microsoft Azure Well-Architected ADR guidance recommends consistent record anatomy, options
  considered, tradeoffs, confidence, status, visible consequences, context, and rationale. It also
  cautions that decision records should not become full design guides; the decision should stand
  alone and link out to supporting material.
  Source: <https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record>
- Microsoft Azure Well-Architected guidance recommends a pragmatic approach: prioritize practices
  by value, cost, sequencing, team capacity, and tradeoffs. For review, that argues against
  checklist maximalism; review depth should follow risk and reversibility.
  Source: <https://learn.microsoft.com/en-us/azure/well-architected/what-is-well-architected-framework>
- The Architecture Description Standard review checklist is useful as a structured reviewer lens:
  pre-review document readiness, scope clarity, stakeholders, architectural views, quality
  attributes, lifecycle, risks, assumptions, dependencies, consistency, clarity, credibility, and
  explicit decision outcomes.
  Source: <https://archstandard.org/v1/guidance/review-checklist/>

## Design Review Differs From Code Review

Code review can lean on executable evidence: changed lines, tests, compiler/runtime behaviour,
and local conventions. Design review is more abstract because the artifact is a proposed
decision, not the implemented system. A good design review therefore checks whether the decision
is clear, evidence-backed, internally consistent, feasible under known constraints, and testable
later.

The central design-review question is not "is every line correct?" but "would this decision make
future implementation safer, clearer, and less likely to need expensive reversal?"

## Review Order

1. **Document readiness.** Confirm the design document has an owner, status, scope, and no
   placeholder sections. If the executive summary or decision summary is unclear, send it back
   before spending deep review time.
2. **Problem and scope.** Verify that the problem statement names the current failure mode, why it
   matters now, what is in scope, and what is explicitly out of scope.
3. **Decision first.** Identify the chosen decision in one or two paragraphs. If the reader must
   infer the decision from later detail, that is a review finding.
4. **Architecture boundary.** Check whether the proposed ownership, dependency direction, package
   boundary, API surface, and data/control flow match the existing system architecture.
5. **Alternatives and tradeoffs.** Require serious alternatives, rejected options, and the
   concrete reason each was not chosen. A design with no credible alternative analysis is usually
   an assertion, not a reviewed decision.
6. **Assumptions, risks, and confidence.** Check whether assumptions have owners or closure
   evidence, risks have mitigations and residual risk, and low-confidence decisions are labelled
   rather than hidden.
7. **Quality attributes.** Review reliability, performance, observability, security/privacy,
   maintainability, rollout/rollback, and operational support only to the depth relevant to the
   change's risk.
8. **Verification plan.** Ensure the design explains how implementation will prove the decision:
   which tests fail if the design invariant breaks, which manual/staging checks cover integration,
   and which claims intentionally remain residual risk.
9. **Cross-document consistency.** Sweep the PR/MR description, decision summary, diagrams,
   behavioural sections, test plan, and related docs for stale wording or contradictory
   invariants.
10. **Decision outcome.** End with one of: approved, approved with conditions, deferred pending
    named information, or rejected due to a fundamental issue.

## Review Checks

### Decision quality

- The chosen design is stated directly near the top.
- The decision is scoped to one coherent architectural move; multi-phase or separable decisions
  are split or clearly staged.
- The design names the architectural "why", not only the implementation "what".
- The design explains why the change belongs in this package/module rather than elsewhere.
- The consequences are explicit, including negative consequences and follow-up obligations.

### Evidence and alternatives

- At least one credible alternative is considered for high-risk or high-reversibility-cost
  choices.
- Rejected alternatives have specific tradeoffs, not vague preference language.
- Source-code facts in the design are verified against current code, not memory.
- Design claims that rely on business/product behaviour identify the source of that behaviour.
- Low-confidence or unverified assumptions are labelled with an owner or closure path.

### Architecture fit

- Dependency direction follows repository architecture rules.
- New abstractions remove real complexity or encode a real boundary.
- API changes are no broader than the consumers require.
- The design avoids future-proofing for speculative requirements.
- Data ownership, lifecycle, and invalidation points are named.

### Behavioural invariants

- The most important invariant is testable.
- The verification plan would fail if the invariant regresses.
- Sampling frequency, cache lifetime, retries, cancellation, and re-entry behaviour are explicit
  when the design depends on them.
- Diagrams, summaries, and test plans use the same invariant wording.
- Manual validation covers the real request classes or workflows affected by the decision.

### Operational and lifecycle fit

- Rollout, rollback, and migration are proportional to risk.
- Observability or diagnostics are included when production diagnosis would otherwise be blind.
- Security/privacy/reliability/performance checks are included when the change touches those
  concerns; otherwise they are explicitly out of scope.
- Follow-up work is not hidden inside the approval; it is tracked as conditions, issues, or
  implementation tasks.

## Commenting Guidance

Design-review comments should be anchored to the narrowest line that states the flawed decision,
assumption, diagram, invariant, or verification claim. If no line anchor exists, use a general
note and name the missing section.

Useful comment shape:

```text
Severity: Major — The decision summary says <claim>, but <section/source> defines <different
claim>. That contradiction can lead implementation toward <concrete wrong outcome>. Please align
the summary, PR/MR description, and verification plan around <correct invariant>.
```

For design comments, the reviewer should prefer "this decision is underspecified because..."
over "I would design it differently." Personal design taste is not a finding unless it is tied to
an architectural rule, codebase fact, risk, or violated invariant.

## Applying This Guidance

Repository-specific checks derived from this source basis — the design/spec review pass, summary
outcome, and GitHub review mechanics — belong in the adopting repository's own workflow conventions.
This document stays limited to external principles so reviewers can distinguish external
authority from project policy.
