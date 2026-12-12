# ghp — milestones

## Dependencies

After creating issues for a milestone, set up blocking relationships using `gh issue-ext`:

```bash
gh issue-ext blocking add 43 42    # #43 is blocked by #42 (do #42 first)
gh issue-ext blocking list 43      # show what blocks #43 and what #43 blocks
gh issue-ext show 42               # show ALL relationships for #42
```

Before closing an issue:

1. Run `gh issue-ext blocking list` to check all dependencies are resolved
2. If a blocker is still open, either block the close or document in a comment why the dependency is no longer required

## Automating issue creation

When planning a milestone, write a YAML plan describing all issues, sub-issues, labels, blocking relationships, and statuses, then run `create-milestone.py` to create everything on GitHub in one call:

1. Copy `${CLAUDE_PLUGIN_ROOT}/assets/milestone-template.yml` to a scratch location outside the repo and fill it in. The integer IDs are local, used only for `blocked_by` references.
2. Check it: `uv run ${CLAUDE_PLUGIN_ROOT}/scripts/create-milestone.py plan.yml --dry-run`
3. Run the same command without `--dry-run`.

Before creating anything, the script checks every label, status and priority in the plan against the repo and its board. Then it creates, in order: the milestone, the milestone base, the issues (added to the Project), the sub-issue links, the blocking relationships, each linked branch from its parent, and the statuses. It maps local IDs to the GitHub numbers as it goes.

See `/ghp:new-milestone` for the full workflow.

**Status assignment for new issues:**
- The parent issue being worked on now → `In Progress`
- Sub-issues not yet started → `Todo`
- Issues with unresolved blockers → `Backlog`

## Milestone naming

Milestones follow a standardized naming convention:

```
Milestone {number} - {Title}
```

Examples: `Milestone 7 - New Eval Strategy`, `Milestone 12 - Float Constants`

The number is the one GitHub assigns on creation, which isn't necessarily the highest number plus one: deleted milestones leave gaps. So create the milestone with its bare title, read its number back from the URL `gh milestone create` prints, then rename it. `create-milestone.py` does this.

## Milestone lifecycle

- Create a milestone when planning big work: `/ghp:new-milestone`
- All issues under it should be added to the milestone and the Project
- When main moves on during the milestone, merge it into the milestone base: `/ghp:sync`
- When the last issue under a milestone is closed, check and close the milestone
- Close stale milestones whose issues reference outdated code — tag remaining issues `needs-revision`

## Stale detection

When the user (or another agent) asks, audit issues for staleness:

- Check if referenced files, functions, or methods still exist in the codebase
- Tag stale issues with `needs-revision`
- Offer to revise or close them

You can also proactively ask the user if they want to audit stale issues when you notice references to deleted code during normal work.
