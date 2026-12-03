# Contributing Guidelines

## Conventional Commits
All commit messages must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

- `feat(scope): ...` — New features, tools, or templates
- `fix(scope): ...` — Bug fixes or installation adjustments
- `docs(scope): ...` — Documentation updates
- `chore(scope): ...` — Pin bumps, Renovate updates, housekeeping
- `test(scope): ...` — CI checks or test additions

Examples:
- `feat(mise): add opentofu to infra toolset`
- `fix(wsl): handle windows terminal font broadcast timeout`
- `chore(pins): bump mise to 2026.8.0`

## How to Add a Tool

1. Add the tool pin to `.chezmoidata.toml` with Renovate annotation:
   ```toml
   # renovate: datasource=github-releases depName=owner/repo
   tool_name = "1.2.3"
   ```
2. Add the tool declaration to `dot_config/mise/config.toml.tmpl`:
   ```toml
   "aqua:owner/repo" = "{{ .packages.tool_name }}"
   ```
3. Run verification:
   ```bash
   just test
   ```

## Pull Request Process
1. Verify all tests pass locally: `just test`.
2. Ensure PR template checkboxes are completed.

## Renovate

Self-hosted via `.github/workflows/renovate.yml` (every 4h +
`workflow_dispatch`), configured in `.github/renovate.json`:

- All non-major bumps are grouped into a single `renovate/all-minor-patch`
  PR and automerge once CI is green; majors get individual manual PRs.
- `main` requires the "Syntax, Templates, and Linter Checks" status check
  (branch protection) so platform automerge can engage.
- Track pending/queued updates in the **Dependency Dashboard** issue;
  checkboxes force-create rate-limited PRs.

**Manual step — `RENOVATE_TOKEN` secret (required for automerge):** PRs
authored by `GITHUB_TOKEN` never trigger `pull_request` workflows, so the
required check would never run and auto-merge never fires. Create a PAT
(classic `repo` scope, or fine-grained with Contents, Pull requests,
Issues, Workflows, and Commit statuses read/write on this repo) and add
it as the `RENOVATE_TOKEN` repository secret. Issues access updates the
Dependency Dashboard; Workflows access is required to bump pinned action
versions. Until then, dependency PRs merge manually.

**Dep chores workflow:** most weeks nothing — the grouped non-major PR
automerges on green CI. When a chore is needed:

1. Open the Dependency Dashboard issue to see queued/pending updates.
2. Review and merge major PRs individually (pins are bumped in
   `.chezmoidata.toml` — spot-check the diff).
3. Merged PRs can conflict sibling Renovate PRs; they self-heal on the
   next run. To force it, tick the PR's rebase/retry checkbox or run
   `gh workflow run renovate.yml`.
4. After merging pin bumps, run `just apply` to roll the new versions
   onto the machine.
