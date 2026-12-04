# Agent guide (mandate-sandbox-svc)

<!-- launchpad:harness-start -->
## Harness (managed by launchpad — do not edit)

Shared rules: **`.cursor/rules/*.mdc`** (git submodule, pinned at ****).

Agent skills: **`prayog-skills/`** (git submodule at root, pinned at **v3.0.0-rc.6**) — `/ground-prd`, `/write-spec`, `/write-tests`, `/triage-item`, `/review-spec`, `/build-wave`, `/review-code`, `/close-wave`, `/sign-gate`, `/check-stale`, `/eval-skill`, `/review-learnings`, `/sync-tickets`, `/commit-workspace`, `/open-draft-pr`.

Runtimes: `.agents/skills/` (Cursor / PI / OpenCode) and `.claude/skills/` (Claude Code).
Open the **repo root**. Re-run `launchpad apply-harness --repo mandate-sandbox-svc --apply` after clone.

**Do not edit** `.cursor/rules/`. Skill changes go upstream in prayog-skills.
Pin record: [`.harness-pin.yaml`](.harness-pin.yaml) (`profile: python-backend`).

### Delivery bootstrap

- Contract: **sdd-delivery/v3**
- Workflow: `prayog-skills/workflow.yaml`
- Pin record: `.harness-pin.yaml`
- Human walk: `prayog-skills/docs/guide.md`

When asked “what next?”, read the pinned workflow and the current PR, then
name the stage, blockers, and next skill. Do not mutate git or GitHub unless
the user authorizes it.

App walk: `/ground-prd` → `/write-spec` → `/write-tests` → `/review-spec` → `/sign-gate` →
`/build-wave` → `/review-code` → `/close-wave` → `/sign-gate`.
Last `/sign-gate` on this repo folds `{id}` tests into
`tests/acceptance/{area}/` and drops walk-time papers. There is no `/purge`.

Forge: `/commit-workspace`, `/open-draft-pr` (ready PR; that asks the gate). Board: `/sync-tickets`.
Content skills must not apply labels, commit, or merge. Human `/sign-gate`
writes the attestation on the Approve review body.

**PRs:** use `.github/pull_request_template.md`.

### Programme board

Engineering work is tracked on **[Mandate sandbox](https://github.com/orgs/drivestream-lab/projects)** (org Project).

- SSOT: `mandate-sandbox-meta/config/governance-*.yaml` → `project_board`
- Resolve binding: `launchpad board-bind --client <id>`
- Project tickets with `/sync-tickets`. Last gate `done`/`stopped` closes the GitHub issue.
<!-- launchpad:harness-end -->

## Product (what to build)

Start here: [`docs/specification/README.md`](docs/specification/README.md)

| Layer | Entry point | Purpose |
|-------|-------------|---------|
| **Product specs** | [`docs/specification/product/`](docs/specification/product/) | What this service does |
| **As-built** | [`docs/specification/as-built/implementation-status.md`](docs/specification/as-built/implementation-status.md) | Live vs deferred; verification matrix |
| **ADRs** | [`docs/specification/adr/README.md`](docs/specification/adr/README.md) | Architecture decisions |

Active work: board issue **Spec path** → product initiative spec (from PRD handoff).

---

## Run and verify

- Setup/run source: [`README.md`](README.md)
- Canonical build/check/test commands: repository Makefile or package scripts
- Live verification and prerequisites: [`tests/README.md`](tests/README.md)

Use the repository commands exactly as documented; do not invent environment
activation, test, or verify commands.

---

## Before changing behavior

1. Read `.cursor/rules/code-guidelines-index.mdc` (or the profile’s rule index).
2. Read the relevant product spec and accepted ADRs.
3. Read as-built; do not infer live behavior from a spec.
4. Read `tests/README.md` and the repository Makefile/package scripts for exact commands.
5. Resolve the current delivery stage from the pinned Prayog workflow.

Do not edit pinned rules or skill sources. Product truth belongs in
`docs/specification/`; repository-specific commands remain in the repository.
