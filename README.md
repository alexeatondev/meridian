# Meridian — Agentic Portfolio Management

Meridian is a multi-agent platform for institutional portfolio management, modeled on Ang, Azimbayev & Kim, *The Self-Driving Portfolio* (SSRN 6504386, 2026). It extends the paper's design to multi-asset, multi-level portfolios and adds a governance layer:
- policy-as-code compiled from the Investment Policy Statement;
- a deterministic compliance engine that agents can't override;
- selectable regulatory regimes;
- an Agentic Compliance Officer;
- a hash-chained decision ledger;
- human approval gates.

**Pilot:** Meridian Target Retirement Series, nine vintages 2030–2070 (fund of funds, 13 asset classes).

## Quick start
```bash
pip install -e ".[dev]"
meridian entities show            # which regulatory regimes are active
meridian data                     # which data sources are plugged in
meridian run target-date --as-of 2026-10-31
pytest                            # add the e2e extra + `python -m playwright install chromium` to include browser tests
meridian ui                       # build the role-based Meridian Console for the latest run
meridian approve runs/<run_id> --vintage 2050 --role portfolio_manager --name "Dev" --decision approve --reason "..."
jupyter lab notebooks/            # PM, research and compliance workbenches
```
Each run writes `runs/<run_id>/`: `board_memo.md`, `compliance_report.md`, `results.json`, `ledger.jsonl`, `snapshot/`.
A sample is committed in `examples/sample-run/`.

**Model judgment:** set `ANTHROPIC_API_KEY` and `pip install -e ".[llm]"`. The model comes from `config/models.yaml` (default `claude-haiku-5-5`; per-agent overrides allowed) unless `MERIDIAN_MODEL` is set. Agents then supply the judgment (regime review, return assumption per asset class, the construction methods' strategy review with theses, peer reviews, ballots and revisions, risk officer commentary, ensemble choice per vintage, compliance narrative and the memo's opening summary: 50 sessions per run). Every weight, risk number, vote tally and compliance result is still computed and bounded in code. Without a key, documented deterministic policies run, and every decision record says which path was used.

**Agent SDK backend:** `pip install -e ".[agents]"` and set `MERIDIAN_AGENT_BACKEND=sdk` to run each judgment as a Claude Agent SDK session with read-only tools, schema-validated output and spend caps (`MERIDIAN_RUN_BUDGET_USD`, default 3.00). See `docs/02-system-architecture.md` §4a.

## Repository map
| Path | What |
|---|---|
| `policies/ips/` | Investment Policy Statement (human-readable) |
| `policies/target_date_series.yaml` | Policy-as-code: glide path, rules, approvals |
| `regimes/regimes.yaml` | Regulatory packs per entity type |
| `config/` | Entity profile, data sources & routing, investable universe |
| `agents/`, `skills/` | Agent descriptions and shared skills (paper §3.2 anatomy) |
| `src/meridian/data/` | Provider-agnostic data layer (Bloomberg, FactSet, S&P, Moody's, Fitch; direct or via Snowflake) |
| `src/meridian/analytics/` | Deterministic CMA, covariance, optimizers, risk |
| `src/meridian/compliance/` | Rule engine + Agentic Compliance Officer |
| `src/meridian/pipelines/` | Target-date pipeline, board memo |
| `src/meridian/ledger.py` | Immutable decision ledger |
| `schemas/` | Output contracts |
| `src/meridian/ui/` | Role-adaptive Meridian Console |
| `notebooks/` | Jupyter workbenches (PM, research, compliance/audit) |
| `infra/` | AWS CDK app: hosted Meridian stack and cost guard |
| `.github/workflows/` | CI, deploy, manage-users, agent-run, data-refresh |
| `docs/` | Product, architecture, compliance, user guides, interfaces, hosting & operations; new to investment terms? start with the [business glossary](docs/20-business-glossary.md) |

## Hosted app
Live at https://d3maw6l4k5cc0v.cloudfront.net (AWS us-east-2, CDK in `infra/`). Users are invited by an admin; deploys, user changes and agent runs go through GitHub Actions with OIDC (no stored AWS keys). See `docs/14-hosting-and-operations.md`.

## Status (2026-11-09)
Pilot running on **real public data** (synthetic only for non-US valuations, flagged) in **shadow mode**: no money moves. Hosted multi-user app live with role-based sign-in; first live-LLM run published. Not investment advice. Production is blocked until the required human roles (incl. a human CCO) are filled, the regime packs are reviewed by counsel, and the hardening in doc 13 §12 (least-privilege roles, MFA, WORM records) is done.
