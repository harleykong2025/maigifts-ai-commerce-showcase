# AI-Assisted Development Workflow

Maigifts is operated by a two-person company, so development leverage matters. We use AI agents to accelerate implementation and review while keeping business decisions and production control with humans.

## Workflow

1. **Task card** — Each change starts with a scoped task, business reason, acceptance criteria, and known risks.
2. **Baseline check** — The current production/master baseline is verified before implementation begins.
3. **Isolated implementation** — Work happens in a clean branch or worktree so unrelated changes do not mix.
4. **Agent implementation** — Coding agents, including Grok-based workflows, help implement and review changes.
5. **Static checks** — Automated static and regression checks run before merge.
6. **Staging verification** — User-facing changes are verified in a staging mirror before production release.
7. **Human approval** — A human approves merge, production release, payment-related changes, and external communications.
8. **Release verification** — Production is checked after deployment, and follow-up issues are recorded as new task cards.

## What we want to improve with Grok

- Faster code generation for commerce and ERP features.
- Better code review for payment, order, and inventory logic.
- More reliable product-data extraction and normalization.
- Agent workflows for internal operations triage.
- Earlier feedback on new Grok models and developer tools.

## Principles

- AI proposes and implements; humans approve consequential actions.
- Private customer and production data never enters public showcase material.
- Small, verifiable changes beat large unreviewed rewrites.
- Automation should reduce repetitive work without hiding business risk.
