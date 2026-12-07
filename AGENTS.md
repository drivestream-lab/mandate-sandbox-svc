# Agent guide (mandate-sandbox-svc)

<!-- launchpad:harness-start -->
## Harness (managed by launchpad — do not edit)

Shared rules: **`.cursor/rules/*.mdc`** (git submodule, pinned at ****).

Agent skills: **`prayog-skills/`** (git submodule at root, pinned at **v3.0.0-rc.7**) — `/ground-prd`, `/write-spec`, `/write-tests`, `/triage-item`, `/review-spec`, `/build-wave`, `/review-code`, `/close-wave`, `/sign-gate`, `/check-stale`, `/eval-skill`, `/review-learnings`, `/commit-workspace`, `/open-pr`, `/sync-board`.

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

The walk, the forge skills and what each gate drops are defined by
prayog-skills (`prayog-skills/docs/guide.md`, `prayog-skills/workflow.yaml`):
every skill ends with the `Next:` line its validator prints. Content skills
never apply labels, commit or merge; forge skills do, when you authorize them.
Anyone can re-check a step or gate the agent says passed: guide § Checking a step.

**PRs:** use `.github/pull_request_template.md`.

### Programme board

Engineering work is tracked on **[Mandate sandbox](https://github.com/orgs/drivestream-lab/projects/8)** (org Project).

- SSOT: `mandate-sandbox-meta/config/governance-*.yaml` → `project_board`
- Resolve binding: `launchpad board-bind --client <id>`
- Tickets are a one-way projection of the validated artifacts; the prayog
  workflow says when the board syncs.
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
