# CLAUDE.md

## Project Guidelines

This is a knowledge base for Claude Code best practices.

---

## Gstack

Use the `/browse` skill from gstack for all web browsing tasks. Never use `mcp__claude-in-chrome__*` tools.

### Available Skills

| Skill                    | Description                                                 |
| ------------------------ | ----------------------------------------------------------- |
| `/browse`                | Fast headless browser for QA testing and site dogfooding    |
| `/benchmark`             | Performance regression detection                            |
| `/canary`                | Post-deploy canary monitoring                               |
| `/careful`               | Safety guardrails for destructive commands                  |
| `/codex`                 | OpenAI Codex CLI wrapper for second opinions                |
| `/design-consultation`   | Create design systems and DESIGN.md                         |
| `/design-review`         | Visual design audit and fixes                               |
| `/document-release`      | Post-ship documentation update                              |
| `/freeze`                | Restrict file edits to a specific directory                 |
| `/gstack-upgrade`        | Upgrade gstack to latest version                            |
| `/guard`                 | Full safety mode (destructive warnings + edit restrictions) |
| `/investigate`           | Systematic debugging with root cause investigation          |
| `/land-and-deploy`       | Merge PR, wait for CI/deploy, verify production             |
| `/office-hours`          | YC Office Hours style brainstorming                         |
| `/plan-ceo-review`       | CEO/founder-mode plan review                                |
| `/plan-design-review`    | Designer's eye plan review                                  |
| `/plan-eng-review`       | Eng manager-mode plan review                                |
| `/qa`                    | Systematically QA test and fix bugs                         |
| `/qa-only`               | Report-only QA testing                                      |
| `/retro`                 | Weekly engineering retrospective                            |
| `/review`                | Pre-landing PR review                                       |
| `/setup-browser-cookies` | Import cookies from real browser                            |
| `/setup-deploy`          | Configure deployment settings                               |
| `/ship`                  | Ship workflow: tests, review, commit, push, PR              |
| `/unfreeze`              | Clear the freeze boundary                                   |
