# ghp — stacked dependencies

## Stacked dependencies

When issue B needs issue A's unmerged work, don't build B on A's branch. Land A first:

1. Merge A into the milestone base (`/ghp:wrap-issue` on A).
2. Branch B from the updated base. If B's branch already exists, merge the base into it: `git -C .claude/worktrees/<B> merge origin/m7-new-eval-strategy`.

If B was already built on A's branch and A was then rewritten (rebased, amended, or squash-merged), B still carries A's old commits. Move only B's own commits onto A's new tip, or onto the milestone base if A has landed:

```bash
git fetch origin
old=$(git merge-base --fork-point origin/m7/41-gsgp m7/42-arc)   # the A commit B was built on
git rebase --onto origin/m7/41-gsgp "$old" m7/42-arc            # or --onto origin/m7-new-eval-strategy
git log --oneline origin/m7/41-gsgp..m7/42-arc                   # only B's commits should be listed
git push --force-with-lease origin m7/42-arc
```

`--fork-point` reads A's old tip from the reflog of `origin/m7/41-gsgp`, so it works only if this clone fetched A before the rewrite. If it prints nothing, take the last of A's commits from `git log --oneline m7/42-arc`.
