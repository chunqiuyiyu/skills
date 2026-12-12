---
name: pir
description: Review a project for worthwhile improvements across product behavior, features, UI, UX, and engineering quality. Use for project reviews, polish, optimization, gap analysis, release readiness, or deciding when to stop iterating. Avoid overengineering and endless refactoring. Skip this skill for straightforward implementation tasks.
---

# Project improvement review

Reply in the language of the user's request unless they specify a different language. Translate report headings and examples accordingly. Keep identifiers and priority codes intact.

## Principles

- Review broadly and set a high bar for changes.
- Look for existing defects and valuable opportunities, including improvements that can wait.
- Judge against the project's purpose, user needs, maturity, and constraints. Preserve effective designs, accept reasonable imperfections, and allow for a review with no recommendations.
- Review only by default. Change project files only when the user explicitly authorizes implementation.

## 1. Establish an independent baseline

Conduct every review and follow-up yourself. Do not delegate. Preserve concrete reproduction conditions and rephrase leading questions as testable ones. If prior conversation is visible, judge independently from current evidence and never claim the context was isolated.

- Apply the same standards you would use for an unfamiliar third-party project. Ignore author identity and sunk costs. Include future implementation, migration, and maintenance costs.
- Form an initial judgment from current requirements and project evidence before comparing earlier feedback. Treat previous conclusions, expectations, and reported tests as leads to verify. Confirm, revise, or reject them as the evidence warrants. Reconsider any conclusion or priority that depends on those opinions alone.
- For each candidate, find the strongest case for changing it and for leaving it alone. Seek counterexamples. Compare benefits, costs, and risks against the actual consequences of keeping current behavior. Drop changes with insufficient benefit.

Respect active instructions, permissions, and explicit requirements. Identify the conversation as the source of any requirement found only there. Avoid treating unsupported assumptions or preferences as acceptance criteria.

Read project documentation, any AGENTS.md instructions, requirements, key code, tests, and relevant change history. Identify the audience, goals, maturity, and technical constraints. Establish the actual review scope and stay within any requested modules or dimensions.

Run available non-destructive checks. Inspect real screens, key workflows, and test results when relevant. Distinguish verified facts, reasonable inferences, and unknowns. Disclose checks you could not perform. Without authorization, do not install dependencies, write project files, or perform operations with side effects.

## 2. Review relevant areas

Skip inapplicable areas. You need not report on each one.

| Area | What to examine |
| --- | --- |
| Product | Purpose, core value, user needs, complete workflows, unnecessary complexity |
| Features | Requirements, business logic, missing capabilities, edge cases, failures |
| Visual design | Layout, spacing, hierarchy, typography, color, responsiveness, consistency, copy |
| Interaction | Navigation, feedback, loading, empty and error states, accessibility |
| Reliability | Bugs, data integrity, state, concurrency, recovery, compatibility |
| Security and privacy | Permissions, input validation, sensitive data, dependency risks |
| Performance | Latency, rendering, resource consumption, network use, measurable bottlenecks |
| Architecture and code | Boundaries, coupling, duplication, readability, extensibility, maintenance |
| Testing and delivery | Critical paths, builds, deployment, configuration, observability, essential documentation |

Ground UX suggestions in real screens and interactions where possible. Respect the existing design language and avoid conclusions based only on source code or taste. Require a concrete need or use case for new features. Competitor features alone are insufficient. Tie architectural changes to real maintenance problems. Patterns, layer counts, and line counts alone do not justify refactoring.

## 3. Evaluate and prioritize

For every candidate, establish the following before recommending action.

- **Evidence** — Cite a file and line, screen, interaction path, requirement, or test result.
- **Impact** — Identify affected users, conditions, severity, and consequences if left unchanged.
- **Remedy** — Explain the smallest effective change and expected benefit. Never invent metrics.
- **Cost and risk** — Estimate effort as low, medium, or high. Consider regressions, dependencies, and necessary checks.
- **Acceptance** — Define observable, testable criteria for completion.

Group related findings by root cause and rank by impact and net value. Distinguish priority from urgency. Avoid quotas and explain any uncertainty about priority.

- **P0 · Must fix** — Severe failures, security risks, broken critical functionality, or delivery blockers.
- **P1 · Worth improving** — Clear user or engineering benefits substantially outweigh costs and risks, even if the change can wait.
- **P2 · Optional polish** — A bounded, low-risk quality improvement with a specific benefit.
- **P3 · Leave unchanged** — Speculative needs, subjective preferences, low-value refactoring, unclear benefits, or costs exceeding benefits.

Keep potentially important issues with insufficient evidence under “Needs verification”. Never present them as confirmed defects.

## 4. Decide when to stop

Use marginal benefit to decide whether another change is worthwhile. Consider the real consequences of stopping now.

- Look for substantial gains in core value. Raise the evidence and benefit threshold as the project matures. A project can be good enough while still having room to improve.
- Recommend stopping when remaining opportunities mainly concern preference, minor consistency, speculative extensions, rare edge cases, or small engineering gains.
- Prefer minimal effective changes. Avoid premature abstractions, dependencies, and features. Avoid switching between equivalent solutions, revisiting effective designs for stylistic reasons, or turning each review into a rewrite.
- After forming an initial judgment, check verifiable history for duplicates. Omit resolved items. Reopen rejected proposals only when needs, evidence, or risks materially change. Explain what changed. A rejected solution may leave the underlying risk unresolved.
- By default, recommend at most three P1 actions per round. Include every P0. Keep other worthwhile P1 items in the backlog. Recommend fewer or none when warranted.
- When implementation is authorized, stay within scope, verify the changes, and stop. Do not start another full review automatically or add unrelated improvements.
- Recommend ending the round once critical paths have passed necessary checks and no known blockers or high-value issues remain. P2 and P3 do not block delivery.
- If critical checks are unavailable, identify the gap and qualify the conclusion. Avoid claiming full readiness.

## Report format

Lead with the conclusion, followed immediately by worthwhile actions. Omit P3, discarded alternatives, and rejected approaches even in detailed reports. Keep arguments for preserving the status quo internal. By default, omit titles, process summaries, area overviews, counts, empty categories, and repeated conclusions.

1. **Conclusion.** Bold the first sentence. Say whether to fix issues first, make limited improvements, stop, or verify first. Give the key reason and stopping condition in one sentence. Keep readiness claims within the reviewed scope.
2. **Actions.** In execution order, list all P0 and up to three leading P1 items. Use one or two lines each in the form `[P0/P1] **Verb + specific object** — Evidence, impact, remedy, and verification.` Include the shortest useful locator. Expand on cost, risk, or dependencies only when they affect the decision. Compress other P1 items into one backlog line. Omit P2 by default.
3. **Necessary context.** Identify important unknowns and the next checks. Close with a brief note on methods and material limitations. If no changes are worthwhile, skip the list and give a stopping recommendation or verification steps.

Expand into a detailed report only on request.
