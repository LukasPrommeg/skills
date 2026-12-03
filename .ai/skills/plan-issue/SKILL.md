---
name: plan-issue
description: 'Plan how to resolve a GitHub issue without implementing it. Use when given an issue and a planning trigger such as fab-plan or fab-auto-plan; create a timestamped plan, manage its branch and issue labels, and report or request review.'
argument-hint: 'Issue data, including repository, issue number, and trigger label'
user-invocable: true
---

# Issue planning

Create and publish a focused resolution plan for the supplied issue. Do not implement the proposed changes.

## Input and scope

- Treat the supplied issue data as the source for the repository, issue number, title, body, and trigger label. Fetch the issue and its relevant comments/metadata before planning.
- If the issue number, repository, or trigger label cannot be determined, ask for the missing information rather than guessing.
- Keep codebase investigation inside the current repository/worktree. Never inspect parent directories, sibling worktrees, or other paths outside it.
- Read only the files and context needed to understand the issue. Keep the plan focused on the requested outcome; do not speculate about unrelated problems or features.

## Procedure

1. **Record the issue state.** Determine whether the trigger is `fab-plan` or `fab-auto-plan`. Note the issue creator and assignee for the possible review handoff. Remove the supplied trigger label from the issue.
2. **Check for an issue branch.** Look for an existing branch associated with the issue number.
   - If one exists, use it and leave all previous plan/output files unchanged. Create a separate timestamped plan file that improves on the prior plan in light of the new issue/user input.
   - If none exists, create a branch named `<issue-number>-<short-issue-name>` and associate/link it with the issue using the available repository integration.
3. **Understand only the relevant implementation surface.** Inspect the issue-relevant code and existing tests/docs within the worktree. Do not edit implementation files.
4. **Write the plan.** Create `./issues/<issue-number>/<YYYYMMDD_HHmmSS>_plan.md` in the repository. Use the current local timestamp. Make the plan actionable and specific to the issue. Include only relevant sections, such as:
   - Goal and expected behavior
   - Proposed approach and affected components
   - Ordered implementation steps
   - Tests or validation needed
   - Risks, dependencies, and open questions
5. **Commit and push the plan.** Stage only the new plan file. Commit it with the issue number in the commit subject and push the selected branch. Ensure the commit is linked to the issue through the repository's supported issue/commit association (for example, an issue reference in the commit subject and an issue comment linking the commit when needed). Do not claim success if a push or association fails; report the failure explicitly.
6. **Choose the handoff.**
   - A `fab-plan` trigger always requires review.
   - For `fab-auto-plan`, require review when the issue, user input, or plan scope makes it necessary; otherwise continue without review.
   - For a required review, comment the plan summary and link to the plan/commit on the issue, and request review from the assignee if present, otherwise the issue creator. Do not add an implementation trigger label.
   - If review is not required, comment the summary and link to the plan/commit, then add `fab-implement` when implementation should be reviewed or `fab-auto-implement` when it should not.
7. **Summarize completion.** Report the issue, branch name, plan path, commit, review/handoff decision, and any open questions. State which requested GitHub actions succeeded. Do not describe planned work as implemented.

## Safety and failure handling

- Planning only: never change application code, tests, configuration, or existing plan files.
- Preserve unrelated working-tree changes; do not stage or commit them.
- Use the available Git/GitHub integrations for branch, label, comment, push, and issue-link operations. If a required operation is unavailable or fails, stop before implying completion and clearly identify what remains to be done.
- Keep the issue summary factual and concise. List unresolved questions explicitly.
