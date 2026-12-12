# ghp — command reference

All commands support `--repo owner/repo` or `-R owner/repo` for cross-repo operations.

## Project management (extension: gh-pm)

```bash
gh pm init                                   # interactive setup, creates .gh-pm.yml
gh pm list                                   # list all project issues
gh pm list --status in_progress              # filter by status
gh pm list --priority critical,high          # filter by priority
gh pm list --assignee @me                    # filter by assignee
gh pm view 42                                # view issue with project metadata
gh pm move 42 --status in_progress           # change status
gh pm move 42 --priority high                # change priority
gh pm create --title "Fix bug" --status todo # create issue and add to project
gh pm intake                                 # list issues not in project
gh pm intake --dry-run                       # preview without adding
gh pm split 123 --from=body                  # split issue body checklist into sub-issues
gh pm split 123 "Task 1" "Task 2"            # split from arguments
gh pm triage name                            # run triage rules from .gh-pm.yml
gh pm triage --query="status:backlog" --apply="status:in_progress"  # ad-hoc triage
```

`gh pm create --milestone` is accepted but ignored (gh-pm 0.6.7): for milestone issues, use `gh issue create --milestone` and add the issue to the Project with `gh project item-add`.

## Milestones (extension: gh-milestone)

```bash
gh milestone list                        # list open milestones
gh milestone list --state closed         # list closed
gh milestone create --title "Title"      # prints the new milestone's URL, which ends in its number
gh milestone edit 3 --title "Milestone 3 - Title"
gh milestone delete 3                    # delete milestone #3
gh milestone view 3                      # view milestone #3
```

## Issue relationships (extension: gh-issue-ext)

```bash
# Sub-issues
gh issue-ext sub list 42                     # list sub-issues of #42
gh issue-ext sub add 42 43                   # add #43 as sub-issue of #42
gh issue-ext sub remove 42 43                # remove sub-issue relationship
gh issue-ext sub reorder 42 43 --before 44   # reorder sub-issues

# Blocking
gh issue-ext blocking add 43 42              # #43 is blocked by #42
gh issue-ext blocking remove 43 42           # remove blocking relationship
gh issue-ext blocking list 43                # show blockers and what #43 blocks

# All relationships at once
gh issue-ext show 42                         # parent, sub-issues, blocking, branches
```

## Branches and worktrees (native)

```bash
gh issue develop 42 --base m7-new-eval-strategy --name m7/42-batch-tree-eval   # linked branch from its parent
gh issue develop --list 42                   # linked branches of #42
git worktree list --porcelain                # worktrees, their branches, and lock state
```

## Issues (native)

```bash
gh issue list --milestone "Milestone 7 - New Eval Strategy" --state all
gh issue view 13 --json body -q .body
gh issue close 16 --comment "Stale" --reason "not planned"
```

## PRs (native)

```bash
gh pr list --state all
gh pr view 42 --json comments,reviews -q '.comments[].body'
gh pr view 42 --json state,headRefOid,baseRefName   # merged? at which commit? into what?
```

## Projects (native)

```bash
gh project list                          # defaults to --owner @me
gh project create --owner OWNER --title "Title"
gh project link 4 --repo OWNER/REPO --owner OWNER
gh project item-add 4 --owner OWNER --url ISSUE_URL   # add an issue made with plain gh issue create
```
