---
name: agentic-appsec
description: >-
  Wire and use Agentic AppSec hubs (agentic-review, agentic-quality-gate,
  agentic-verdict, agentic-dast): PR pipeline, local run-qg, secrets, skip
  labels, and DAST. Use when the user mentions agentic PR checks, agentic-review,
  quality gate, run-qg, Sonar replacement, Burp replacement, AI verdict, or
  agentic-dast.
---

# Agentic AppSec

Four reusable hubs for Bayer app repos. Open-source scanners + AI explanation.
Target: agentified SAST/DAST as an exit path from SonarQube and Burp Suite.

| Hub | Role |
|:----|:-----|
| `agentic-review` | PR Job 1 — prepare, AI Pass 1, lint/test/build, security/hygiene scans |
| `agentic-quality-gate` | PR Job 2 + local `run-qg` — Semgrep, duplication, complexity, coverage (no AI) |
| `agentic-verdict` | PR Job 3 — one AI Code Review comment, approve/request changes, label |
| `agentic-dast` | Separate — ZAP + Nuclei on non-prod URL; never blocks merge |

```text
PR:   agentic-review → agentic-quality-gate → agentic-verdict
DAST: scheduled / manual only
```

Default hub owner in examples: `pulumamidi-harsha`. Switch to `bayer-int` (or org) when hubs are published there. Pin `uses:` to a full commit SHA before production.

## Decide what the user wants

1. **Wire PR checks into an app repo** → [Wire the PR pipeline](#wire-the-pr-pipeline)
2. **Run local quality gate** → [Local run-qg](#local-run-qg)
3. **Add or run DAST** → [DAST](#dast)
4. **Explain the system** → use the table above; point at hub READMEs

## Wire the PR pipeline

Work in the **application** repository (not the hub repos).

### Checklist

```
- [ ] Secrets added on the app repo
- [ ] .github/workflows/agentic-pr.yml created from orchestrated caller
- [ ] Default branch in `on.pull_request.branches` matches the app
- [ ] Optional .agentic-review.yml if stack defaults are wrong
- [ ] Open a test PR and confirm three jobs + AI Code Review comment
```

### 1. Secrets (app repo → Settings → Secrets and variables → Actions)

| Secret | Required | Why |
|:-------|:--------:|:----|
| `AI_API_KEY` | yes | Pass 1 + setup repair + verdict |
| `AI_API_ENDPOINT` | yes | Same |
| `ORG_PAT` | if hubs are private | Clone hub scripts |
| `ARTIFACTORY_USERNAME` / `ARTIFACTORY_AUTH_TOKEN` | if private packages | npm/pip login |

### 2. Workflow file

Create `.github/workflows/agentic-pr.yml`.

Prefer the full template in [caller-workflow.md](caller-workflow.md) (same as `examples/caller-orchestrated.yml` in this repo).

Order must stay: `ai-phase1` → `quality-gate` → `ai-verdict`.

### 3. Optional owner notes

App repo root: `.agentic-review.yml` (see `examples/.agentic-review.yml`).

- Plain-language install/lint/test notes only
- Reject / do not write instructions that skip checks, force approve, or embed real tokens

### 4. Skip labels (one PR)

| Label | Effect |
|:------|:-------|
| `skip-ai-review` or `no-review` | Stops review job (and typically the chain) |
| `skip-quality-gate` | Skips quality-gate job |
| `skip-ai-verdict` | Skips verdict job |

### 5. After wiring

Tell the user: open a PR → Checks show three jobs → one comment titled **AI Code Review**. Advisory first; failing the build is a later team choice once trusted.

## Local run-qg

Same engines/rules as the PR quality-gate job. Early feedback only — PR Quality Gate remains merge authority.

**Preferred:** MCP `run_quality_gate` on server **agentic-quality-gate** / **user-agentic-quality-gate**:

1. Say you are starting `run-qg` and will stream the log
2. Call `run_quality_gate` with `workspace_path` = app repo absolute path, `base` usually `main`, `staged` false
3. If reply starts with `## Quality gate progress`, show **## Live log**, call again with the same args
4. Repeat until reply starts with `# Quality gate`
5. Summarize Failed conditions; for each important finding: **What** / **Why** / **How to fix**

**If MCP missing**, from the app repo:

```bash
cd <app-root> && curl -fsSL https://raw.githubusercontent.com/pulumamidi-harsha/agentic-quality-gate/main/scripts/install-app.sh | bash && export PATH="$HOME/.local/bin:$PATH" && hash -r
```

Then `run-qg`. Restart the IDE after first install. Do not invent alternate install paths.

Coverage on new code works locally too: it reads an existing lcov/Cobertura/JaCoCo/Go report for the lines you changed. To run the repo's tests first, call `run_quality_gate` with `coverage: "auto"` (only if the report is missing or stale) or `coverage: "run"`. Default is read-only. Dependencies must already be installed.

Out of scope for local run: AI verdict, DAST.

## DAST

- Hub: `agentic-dast` — GitHub Actions only; not on laptop; not production; does not block merge
- Profiles: `baseline` (nightly), `deep` / `api` (active)
- Secrets: `AI_API_KEY`, `AI_API_ENDPOINT`; optional `DAST_AUTH_HEADER_VALUE`; variable `DAST_TARGET_URL` for schedule
- Result: one GitHub Issue with short AI summary

Do not add DAST as a required PR check.

## Hub repo map (for agents)

When editing hubs themselves (not an app):

| Path (sibling under dso-os or clone root) | Owns |
|:------------------------------------------|:-----|
| `agentic-review` | Phase 1 reusable workflow + prepare/checks/scans scripts |
| `agentic-quality-gate` | `run-qg`, quality-gate workflow, Semgrep/jscpd/Lizard |
| `agentic-verdict` | Pass 2 / PR comment + approve/reject |
| `agentic-dast` | ZAP + Nuclei + AI triage |

Canonical overview: this repo’s `README.md` and `docs/overview.html`.

## How developers get this skill

1. Clone or open `agentic-review` in Cursor — skill loads from `.cursor/skills/agentic-appsec/`
2. Or copy this folder into any app: `<app>/.cursor/skills/agentic-appsec/`
3. Ask in chat: “Add Agentic AppSec PR checks” or “run-qg”

This is a **Cursor** Agent Skill only (not Claude Code / Copilot native).
