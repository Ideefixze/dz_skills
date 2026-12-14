# dz-hierarchical-planning — Reference Examples

Five worked examples across different domains. Each one shows the full process from `SKILL.md` step by step:

1. **Initialization** — interview questions and answers to pin down the goal
2. **Determine** — the end goal as one precise sentence
3. **Split + Visualize** — the hierarchy shown level by level (to level 4)
4. **Repeat** — down to the smallest unit of AI-executable work
5. **Plan** — execution steps grouped by parallelizable tasks

Every example goes at least 4 levels deep (`1` → `1.X` → `1.X.X` → `1.X.X.X`).

| # | Domain | Example | File |
|---|--------|---------|------|
| 1 | Software engineering | Google OAuth sign-in for a Next.js app | [`software-oauth-login.md`](software-oauth-login.md) |
| 2 | Market research | Plant-based protein bar launch research | [`research-market-report.md`](research-market-report.md) |
| 3 | Data science / ML | Churn prediction model for a SaaS | [`data-churn-model.md`](data-churn-model.md) |
| 4 | Content / marketing | Mobile app launch campaign | [`content-launch-campaign.md`](content-launch-campaign.md) |
| 5 | Game production | Ship a small mobile puzzle game v1.0 | [`game-dev-release.md`](game-dev-release.md) |

## Notes on the format

- The goal statement is always **1.** and the final deliverable state.
- Hierarchy depth is only as deep as needed: in these examples every branch reaches level 4.
- The execution plan lists only the **leaf tasks** (smallest units of work).
- Tasks in the same Step have no dependencies on each other and can run in parallel.
- Later Steps depend on completion of earlier ones.
