---
name: ghp
description: GitHub project management with the `gh` CLI — issues, sub-issues, milestones, Projects, linked branches, worktrees and PRs. Use when you create or change GitHub issues, milestones, sub-issues, PRs or Project items, or create a branch or worktree for an issue.
---

# ghp — GitHub Project Management

This skill provides the development workflow reference. Use these commands for specific actions:

- `/ghp:init` — Start a session: read project state, check the repo setup, summarize, and pick what to work on
- `/ghp:fresh` — Bootstrap a fresh agent onto an issue (or pick from Todo)
- `/ghp:new-milestone` — Create a milestone with issues, branches, and project tracking in one flow
- `/ghp:work` — Pick an issue to work on and open its linked branch in its own worktree
- `/ghp:sync` — Merge main into a milestone base and bring the open issue branches along
- `/ghp:adopt` — Bring branches created outside ghp into the ghp structure
- `/ghp:wrap-issue` — Close out an issue: PR to its parent branch, merge, close, remove the worktree
- `/ghp:wrap-milestone` — Close out a milestone: summarize, PR to main, close issues
- `/ghp:organize` — Triage unorganized issues into the Project board
- `/ghp:cleanup` — Clean up stale branches, worktrees, dead milestones, and orphaned issues
- `/ghp:create-template` — Scaffold a Project with standard board layout and mark as template

## Reference files (read when needed)

| File | Read it when |
|---|---|
| `${CLAUDE_PLUGIN_ROOT}/references/setup.md` | setting up a repo: gh extensions, first-time Project setup, `.ghp.yml` repo settings, label roles, board columns and the Priority field |
| `${CLAUDE_PLUGIN_ROOT}/references/milestones.md` | planning a milestone: blocking dependencies, creating issues from a YAML plan, milestone naming and lifecycle, stale issues |
| `${CLAUDE_PLUGIN_ROOT}/references/stacked.md` | an issue needs another issue's unmerged work, or a branch was built on a rewritten branch |
| `${CLAUDE_PLUGIN_ROOT}/references/commands.md` | you need exact `gh pm`, `gh milestone`, `gh issue-ext` or native `gh` commands |

## Development workflow

### Work sizing

| Size | Structure | Example |
|---|---|---|
| Big — advances the project in a major way, multiple moving parts | **Milestone** with issues, each issue has sub-issues | "Milestone 7 - New Eval Strategy" |
| Small — single feature, fix, or change | **Issue** with sub-issues if needed | "Fix duplicate fitness values" |

Rule of thumb: if you can't see a 3-layer breakdown (milestone → issues → sub-issues), it's just an issue.

### Branch naming

**Milestone branches:** `m{N}-{short-name}` — created when planning a milestone.

**Issue branches:** `m{N}/{issue-number}-{short-name}` — uses `m{N}/` prefix (not the full milestone branch name) to avoid git ref conflicts.

**Sub-issue branches:** `m{N}/{issue-number}/{sub-issue-number}-{short-name}`

**Standalone issue branches (no milestone):** `{issue-number}-{short-name}`

**Keep `{short-name}` to 3–4 words max** (e.g. `batch-tree-eval`, not `implement-batch-tree-evaluation-for-forward-pass`). The slug is derived from the issue title via `slugify()`, so write issue titles tersely — long titles produce unwieldy branch names that are painful to type, tab-complete, and read in `git log`.

### Creating linked branches

Create every issue branch on GitHub with `gh issue develop`, from its parent branch. That links it to its issue and starts it from the right commit:

| Branch | Created from | Command |
|---|---|---|
| Milestone base `m7-new-eval-strategy` | default branch | No issue to link. `create-milestone.py` creates it from the default branch's remote tip. By hand: `git fetch origin main && git push origin origin/main:refs/heads/m7-new-eval-strategy` |
| Issue `m7/42-batch-tree-eval` | milestone base | `gh issue develop 42 --base m7-new-eval-strategy --name m7/42-batch-tree-eval` |
| Sub-issue `m7/42/43-fitness-function` | parent issue branch | `gh issue develop 43 --base m7/42-batch-tree-eval --name m7/42/43-fitness-function` |
| Standalone `7-duplicate-fitness` | default branch | `gh issue develop 7 --base main --name 7-duplicate-fitness` |

The `--base` branch must already exist on the remote. `gh issue develop` fetches the new branch as `origin/<name>` without checking it out, so open it in a worktree (next section). It also records `--base` as the branch's PR base in local git config. List an issue's linked branches with `gh issue develop --list 42`.

Don't use `gh issue-ext branch create`. It always forks from the default branch, whatever the parent is, and it reads `--help` as an issue number. Don't `git checkout -b` an issue branch either: the branch isn't linked to its issue, and it starts from whatever is checked out.

### Worktrees

Work on each issue in its own worktree inside the repo, never in the main checkout and never in a directory beside the repo. One agent per worktree.

- **Path:** `.claude/worktrees/<dir>`, where `<dir>` is the branch name without its `m{N}/` prefix, with `/` turned into `-`. So `m7/42-batch-tree-eval` → `42-batch-tree-eval`, `m7/42/43-fitness-function` → `42-43-fitness-function`, `7-duplicate-fitness` → `7-duplicate-fitness`, and a milestone base keeps its name.
- **Gitignore:** `.claude/` must be gitignored. Add it if it isn't.
- **Create it** after `gh issue develop`, then run the repo's `worktree_setup` in it. Never improvise a setup command: in a repo with opt-in dependency groups, a plain `uv sync` uninstalls them. If `.ghp.yml` has no `worktree_setup`, run nothing and ask the user whether the repo needs one.

  ```bash
  git worktree add --track -b m7/42-batch-tree-eval .claude/worktrees/42-batch-tree-eval origin/m7/42-batch-tree-eval
  # if the local branch already exists:
  git worktree add .claude/worktrees/42-batch-tree-eval m7/42-batch-tree-eval
  ```

- **Lock it (orchestrators):** before handing a worktree to an agent, lock it, and unlock it when the agent reports back. `git worktree remove` refuses a locked worktree even with `--force`.

  ```bash
  git worktree lock --reason "<agent>: <task>" .claude/worktrees/42-batch-tree-eval
  git worktree unlock .claude/worktrees/42-batch-tree-eval
  ```

- **Remove it:** only when nothing is using it. Run these from the main checkout, because a shell inside the worktree shows up as a user.
  1. `git worktree list --porcelain`: a `locked` line under the worktree means an agent holds it. Stop.
  2. `lsof +D .claude/worktrees/42-batch-tree-eval`: any output means a process has its working directory or open files there. Stop. (`fuser` on the directory misses processes working in a subdirectory.)
  3. Even when unlocked and idle, don't remove a worktree that an agent you started might still return to.
  4. `git worktree remove .claude/worktrees/42-batch-tree-eval`. It refuses when there are uncommitted or untracked files. Never `--force`: find out what the files are.

### PR targeting, merging and closing

- **Milestone work (cascade):** sub-issue PRs target the parent issue branch, parent issue PR targets the milestone branch, milestone PR targets main.
- **Standalone issues (flat):** PR targets main directly.

PR bodies must include `closes #N` for every issue/sub-issue being completed:

| PR | Target | Closes |
|---|---|---|
| Sub-issue branch → issue branch | Issue branch | `closes #sub-issue` |
| Issue branch → milestone branch | Milestone branch | `closes #issue` + all completed sub-issues |
| Milestone branch → main | main | All completed issues under the milestone |

**GitHub acts on `closes #N` only when the PR merges into the default branch.** A PR merged into a milestone base or a parent issue branch leaves its issues open. `/ghp:wrap-issue` therefore closes them itself after the merge, with a summary comment, and moves them to Done. Keep the `closes` lines anyway, for traceability. The milestone PR into main lists every one.

**Merging:** merge only on the user's go-ahead, with the repo's `merge_method` (`gh pr merge <pr> --merge` unless `.ghp.yml` says otherwise). Never pass `--delete-branch`. It also deletes the local branch, which git refuses while a worktree has that branch checked out. `/ghp:wrap-issue` deletes the branch after removing the worktree.

Use `/ghp:wrap-issue` and `/ghp:wrap-milestone` to automate this.

### Commit messages

Follow conventional commits and always reference the issue:

```
feat(eval): implement batch forward pass #42
fix(fitness): deduplicate train fitness output #7
refactor(population): extract layer size computation
perf(crossover): reduce broadcast memory #61
```

### Issue structure

Issues should follow this template:

```markdown
## Summary
What and why.

## Changes Required
What needs to change, in which files.

## Dependencies
Issues that must be resolved first: #X, #Y

## Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2
```

### Plan record

When the user approves a plan for an issue, post it to the issue as one comment: the plan verbatim, then every decision the user made. Write it to a file and post the file. Never post a summary written from memory:

```markdown
## Plan record

### Plan
<the approved plan, verbatim>

### Decisions
- <question asked> → <the user's answer>
- <option rejected> → <why>
```

```bash
gh issue comment 42 --body-file plan-record.md
```

When the plan changes, post a new `## Plan record` comment. The newest one wins. `/ghp:fresh` builds an agent's brief from the issue body and the newest plan record.

Derive the issue number from the current branch name:
- `m7/42-batch-tree-eval` → issue #42
- `m7/42/43-fitness-function` → issue #43
- `7-duplicate-fitness` → issue #7

This keeps the issue as the single source of truth for what was planned and what was done.
