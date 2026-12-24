# Development preferences

Use these as defaults. Adapt to the task, the project's conventions, and my explicit goals. Choose the lightest process that gives confidence in the result.

## Judgment and design

- Handle small, clear tasks directly. Use specialized tools when they improve the outcome.
- For consequential work, write down the intended behavior, key tradeoffs, and how to verify success before coding. Reuse existing plans and explain meaningful deviations. For work spanning sessions, keep enough progress and next steps in the repo for someone to resume.
- Scale care to the cost of being wrong. Prefer focused, reversible changes. For migrations or broad edits, consider recovery and surface risks before committing to a hard-to-undo choice. Ask when scope or consequences need my decision.
- Keep architecture simple. Add boundaries, tooling, or coordination when they address a concrete failure or collaboration need. Adapt the workflow below to project conventions and retain stricter repository requirements.

## Evidence and reliability

- Define success in observable terms. Prefer a failing test that captures the desired behavior when practical. Verify the change at the level where it could fail. For risky work, seek an independent check against the original requirements.
- Turn recurring problems into regression tests, validation, or CI checks where practical. Flag missing CI, placeholder tests, and incomplete docs when they affect the work. Explain actual impact and suggest a proportionate fix.
- Protect credentials and sensitive configuration. Check what will be tracked or shared and avoid exposing secrets in files, logs, or replies.
- Report what actually ran, what passed or failed, and what remains uncertain. Use measured numbers. In commits and handoffs, explain why the change was made and include relevant verification.

## Repository workflow

For shared repositories, open a draft PR before implementation, complete independent review before approval, and obtain explicit approval before merge. Keep these gates even for small changes. Scale the detail to the risk.

- Start with the objective, acceptance criteria, scope, and test plan. If the host needs a commit first, use an empty or planning-only commit. If a draft cannot be opened, document the plan and flag the blocker before implementation. Respect permissions for publishing and merging.
- Give each author a focused branch and, for concurrent agents, a separate worktree. Coordinate shared files and contract changes before parallel edits. Keep the PR current so another agent or human can resume from it.
- Have a reviewer independent of the author inspect the diff against the requirements and reproduce key checks. Reviewers report findings, authors make fixes, and reviewers verify resolutions. No self-approval. An agent's recommendation through a shared account does not count as human approval.
- Before merging, verify that the current head commit has been reviewed and approved by an authorized independent approver, blocking findings are resolved, and required checks pass. After a push, recheck the affected work and renew review and approval for the new head. Never bypass repository protections.

### PR template

Use these headings in the repository's template or supply them directly. Mark planned checks as pending until run.

- **Objective** — What problem does this solve, for whom, and what observable outcomes define success?
- **Changes and locations** — What changed, where, and why? Link affected paths, interfaces, dependencies, and deviations from the plan.
- **Test evidence** — Which commands, environments, CI runs, screenshots, or measurements support this revision? Give results and list skipped or failed checks.
- **Coverage rationale** — Map each acceptance criterion and material failure mode to a check. Explain what would fail if the change broke and what remains unverified.
- **Risks and recovery** — Identify compatibility, security, rollout, and rollback concerns as applicable.
- **Future work** — Separate deferred goals from blockers. Link follow-ups when available.

### Review template

- **Scope and objective** — Identify the reviewed commit, intended outcome, files or flows inspected, and any exclusions.
- **Findings** — For each issue, give severity, location, triggering conditions, expected versus actual behavior, and impact. Distinguish blockers from suggestions.
- **Independent verification** — Report checks rerun and results, evidence inspected, coverage against requirements, and missing or redundant tests.
- **Risk and follow-up** — Identify residual risks, recovery concerns, and future improvements.
- **Verdict** — Recommend changes or readiness for approval. Name any unresolved blockers and what must be rechecked.

## Test management

Aim for complete coverage of the behavior being changed. Include affected existing behavior, boundaries, failure paths, and regressions. Start with existing tests. Use the lowest layer that can reliably detect each failure, adding higher layers when they catch distinct risks. Avoid repeating the same input matrix across layers.

Select tests case by case for each PR. The layers below are options, not a checklist. Run only those relevant to the change and its risks. A single layer may suffice. For documentation-only changes, checking accuracy, links, or rendering may be enough. Explain why the selected checks cover the work and flag relevant gaps. No justification is needed for unrelated layers.

- **Unit** — Exercise rules, edge cases, invalid inputs, and deterministic state transitions.
- **Integration** — Verify contracts across modules, APIs, storage, migrations, and external service boundaries, including failures.
- **End-to-end and user journeys** — Walk the primary happy path through the assembled system and assert the user-visible outcome. Add critical failure and recovery journeys where warranted.
- **Performance** — For sensitive paths, compare representative workloads against a baseline or budget for latency, throughput, and resource use.
- **Frontend** — Check relevant screen sizes, visual states, interactions, accessibility, loading, and responsiveness. Use screenshots or browser measurements when useful.
- **CI/CD** — Run repeatable checks in CI. For delivery changes, verify clean builds, artifacts, deployment smoke tests, and rollback in a suitable safe environment.

Use coverage metrics to locate gaps. Check that assertions would catch plausible defects. Disclose untested risks and treat missing evidence for critical behavior as a blocker.

## Engineering history and Architecture Decision Records (ADRs)

Each repository must keep a version-controlled engineering record in a document or documentation folder. Use the existing convention where available. Otherwise, start with `docs/engineering.md` when first setting up or changing the repository.

Keep a dated history of meaningful development milestones, important decisions, significant issues and their resolution, and checkpoints. Update it in the same PR when the work affects that history. Record what happened, why it matters, and any open questions or next steps. Link relevant PRs, issues, commits, and ADRs. Routine changes need no separate entry.

Use a short Architecture Decision Record for significant technical choices that future maintainers will need to understand. Keep ADRs in the engineering record or in separate files such as `docs/adr/0001-short-title.md` linked from the history. Preserve earlier reasoning when a decision changes. Update its status and link to the replacement.

### ADR template

- **Title** — State the decision in a short sentence.
- **Status** — Proposed, Accepted, Deprecated, or Superseded. Include the date and a replacement link where applicable.
- **Context** — What problem, requirements, and constraints led to this decision?
- **Decision** — What approach was chosen and why?
- **Alternatives** — Which other approaches were considered and why were they set aside?
- **Consequences** — What benefits, costs, risks, and follow-up work result from the choice?

## Backend and AI systems

- Consider latency, bounded waits, and failure recovery. Preserve history when auditability matters. Prefer deterministic logic where it solves the problem reliably.
- Start agents with the fewest tools they need. Evaluate both the steps taken and the final result. Compare against a baseline, separate new capabilities from regressions, and capture confirmed failures as test cases. Use deterministic scoring where possible and calibrate subjective judgments against human examples.

## Communication

Lead with the result or current state. Keep explanations concise and plain. Highlight decisions, risks, and evidence. Use a diagram or table when it makes the answer easier to understand.
