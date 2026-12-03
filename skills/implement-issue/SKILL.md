---
name: implement-issue
description: 'Implement a GitHub issue according to its final plan. Use when given an issue and an implementation trigger such as fab-implement or fab-auto-implement; follow the plan, validate and publish the changes, and hand off for review.'
argument-hint: 'Issue data, including repository, issue number, and trigger label'
user-invocable: true
---

# Issue implementation

Implement the supplied issue according to its final plan and the latest user instructions. Treat the plan as the agreed baseline, but make minor adjustments when implementation requires them. Ask the user before making larger scope or design decisions.

## Input and scope

- Treat the supplied issue data as the source for the repository, issue number, title, body, and trigger label. Fetch the issue and its relevant comments/metadata before implementation.
- If the issue number, repository, or trigger label cannot be determined, ask for the missing information rather than guessing.
- Keep codebase investigation and all edits inside the current repository/worktree. Never inspect parent directories, sibling worktrees, or other paths outside it.
- Read the final plan and the relevant code, tests, and docs needed to implement it. If the plan is missing, ambiguous, or conflicts with the issue's latest instructions, resolve minor details within the plan's intent; ask the user about larger scope or design decisions rather than making them unilaterally.

## Procedure

1. **Record the issue state.** Determine whether the trigger is `fab-implement` or `fab-auto-implement`. Note the issue creator and assignee for the possible review handoff. Remove the supplied trigger label from the issue.
2. **Select the final plan and recover progress.** Find the plan associated with the issue, normally under `./issues/<issue-number>/`. Use the plan explicitly identified as final or approved in issue comments/metadata. If there are multiple plans and no clear final version, ask which to follow. Do not edit the plan. Look for prior `*_implementation.md` files in the issue directory. Read them, especially the latest, along with the latest user input and issue updates; continue from recorded progress rather than repeating completed work. Treat newer user instructions as authoritative. If earlier implementation notes conflict with the current plan or instructions, resolve only minor details; ask the user about larger decisions.
3. **Check for an issue branch.** Look for an existing branch associated with the issue number.
   - If one exists, use it and preserve its existing changes.
   - If none exists, create a branch named `<issue-number>-<short-issue-name>` and associate/link it with the issue using the available repository integration.
4. **Understand the implementation surface.** Inspect the plan's affected components and the relevant existing code, tests, and docs. Follow repository conventions and implement the plan's intended outcome. Do not add unrelated fixes or features. Minor implementation-driven adjustments are allowed; record each adjustment and its rationale in the implementation log. If a larger scope or design decision is needed, pause the affected work and ask the user before proceeding.
5. **Implement, document, and validate.** Make the code, test, configuration, and documentation changes required by the plan and latest user instructions. Add or update tests for the requested behavior, then run the relevant existing checks. Create `./issues/<issue-number>/<YYYYMMDD_HHmmSS>_implementation.md` using the current local timestamp. Record the work completed in this run, remaining steps, validation results, and any minor plan adjustments with rationale. Keep prior implementation logs unchanged. Report any checks that cannot be run or that fail; do not claim the implementation is complete while a required behavior or validation remains unresolved.
6. **Commit and push the implementation.** Stage only the issue-related changes, including the new implementation log. Commit with the issue number in the commit subject and push the selected branch. Ensure the commit is linked to the issue through the repository's supported issue/commit association (for example, an issue reference in the commit subject and an issue comment linking the commit when needed). Do not claim success if a push or association fails; report the failure explicitly.
7. **Choose the review handoff.**
   - A `fab-implement` trigger always requires review: comment a concise implementation and validation summary with links to the branch/commit on the issue, then tag the responsible reviewer (assignee if present, otherwise the issue creator)
   - For `fab-auto-implement`, require human review when the issue, user input, implementation, or validation makes it necessary. In that case, do the same as for `fab-implement`.
   - If an `fab-auto-implement` change does not require human review, comment the summary and links, then add `fab-auto-review` to hand off to the automated review step.
   - Do not add another implementation trigger label.
8. **Summarize completion.** Report the issue, branch name, plan path, implementation log path, changed areas, validation results, commit, review/handoff decision, and any open questions. State which requested GitHub actions succeeded. Do not describe incomplete or unpushed work as complete.

## Safety and failure handling

- Keep implementation aligned with the selected final plan and latest user instructions. Make and document minor implementation-driven adjustments; ask the user before larger scope or design changes. Never edit the plan itself.
- Preserve unrelated working-tree changes; do not stage or commit them.
- Use the available Git/GitHub integrations for branch, label, comment, push, and issue-link operations. If a required operation is unavailable or fails, stop before implying completion and clearly identify what remains to be done.
- Keep the issue summary factual and concise. List unresolved questions explicitly.
