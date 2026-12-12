# ghp — repo setup

## Extensions required

Milestones, blocking relationships, sub-issues, and project management have no native `gh` subcommand. Install these extensions:

```bash
gh extension install yahsan2/gh-pm              # gh pm list/move/create/intake/triage/split/view
gh extension install valeriobelli/gh-milestone   # gh milestone list/create/edit/delete/view
gh extension install jwilger/gh-issue-ext        # gh issue-ext blocking/sub/show
```

Linked branches use native `gh issue develop`. The scripts in `${CLAUDE_PLUGIN_ROOT}/scripts/` run with `uv run`, which installs their one dependency (PyYAML).

## First-time setup

Every repository should have its issues tracked in a GitHub Project. Initialize the `gh pm` config for the repo:

```bash
gh pm init --project "Repo Name" --repo OWNER/REPO
```

This creates a `.gh-pm.yml` config file so all `gh pm` commands know the project and repo automatically — no `--owner`/`--project` flags needed.

If the Project doesn't exist yet, create and link it first:

```bash
gh project create --owner OWNER --title "Repo Name"
gh project link NUMBER --repo OWNER/REPO --owner OWNER
gh pm init --project "Repo Name" --repo OWNER/REPO
```

Then run `/ghp:init`. It checks the repo's labels, Status columns and Priority field against this skill and creates what's missing.

Notify the user to configure these **built-in Project workflows** in the browser (Project → Settings → Workflows) — these cannot be set via CLI:

- **Auto-add** — automatically adds new issues/PRs to the Project
- **Item closed** — auto-moves to Done when an issue is closed
- **PR merged** — auto-moves to Done when a PR merges

Set up these Project views:

- **Board** (kanban) — columns: Backlog, Todo, In Progress, Review, Done
- **Table** — filterable by milestone, label, assignee
- **Roadmap** — milestones over time

Use `/ghp:create-template` to scaffold a project with these columns and mark it as a reusable template.

## Repo settings

ghp reads `.ghp.yml` at the repo root. Commit it. It is separate from `.gh-pm.yml` because `gh pm init` rewrites that file from scratch and drops every key gh-pm doesn't know.

```yaml
worktree_setup: uv sync --frozen --group bench   # run in every new worktree
sync_check: uv run pytest -q                     # run after main is merged into a milestone base
merge_method: merge                              # merge, squash or rebase
```

Every key is optional. Without `worktree_setup` or `sync_check`, that step runs nothing and says so. Without `merge_method`, PRs merge with a merge commit. Research repos log commit hashes into experiment trackers, and a squash or rebase merge leaves those hashes on no branch once the issue branch is deleted. Set `merge_method: squash` only in repos that don't record hashes.

## Labels

Every repo gets one label per role. When the repo already has a label for a role, under the role's name or a synonym, use that label and never create a duplicate:

| Role | Synonyms | Purpose |
|---|---|---|
| `bug` | | Something broken |
| `enhancement` | | Improvement to existing feature |
| `performance` | `perf` | Optimization work |
| `research` | | Exploration, no guaranteed outcome |
| `documentation` | `docs` | Docs, reports, session logs |
| `testing` | `test`, `tests` | Test coverage |
| `needs-revision` | | References outdated code, needs update |

`repo-setup.py` (run by `/ghp:init`) prints which label fills each role and creates only the roles with no label. `create-milestone.py` maps plan labels the same way. Labels in `.gh-pm.yml` `defaults.labels` (such as `pm-tracked`) must exist too, because `gh pm create` applies them verbatim and fails when one is missing.

Additional labels can be created as needed for project-specific concerns.

## Board columns and fields

The standard Status columns, in order: Backlog, Todo, In Progress, Review, Done. An "In Review" option counts as Review.

`gh pm move` and `gh pm create` take a status key from `.gh-pm.yml` `fields.status.values`. Each key is the option name lowercased with spaces turned into `_`, so use the repo's key for a column: `review` on a board whose column is "Review", `in_review` on one whose column is "In Review". A key the file doesn't list makes `gh pm move` fail, and `gh pm create` creates the issue anyway with only a warning.

Priority is a single-select field with the options Critical, High, Medium, Low. Projects v2 fields have no default value, so a new issue gets a Status or Priority only when whatever creates it sets one. `gh pm create` fills both from `.gh-pm.yml` `defaults`. `create-milestone.py` uses `defaults.priority` for plan items without a priority. An issue made with plain `gh issue create` gets neither.

To add a missing Status column without clearing items' values, use `repo-setup.py --apply`. `updateProjectV2Field` replaces the whole option list, and an option sent without its `id` is recreated, which clears it from every item that had it. The script sends every existing option back with its id and checks afterwards that none changed. Never delete and recreate the Status field.

After adding a field or an option, refresh `.gh-pm.yml` so gh-pm can set it: `echo y | gh pm init --project "Repo Name" --repo OWNER/REPO --interactive=false`. Review the diff, because gh-pm rewrites the whole file and resets `defaults.status` to `backlog` (or to `todo` when the board has no Backlog).
