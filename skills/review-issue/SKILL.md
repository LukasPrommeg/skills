---
name: review-issue
description: 'Review a GitHub issue implementation against its final plan and validation results. Use with fab-review or fab-auto-review; create a pull request if it is ready, otherwise report findings on the issue and tag the responsible reviewer.'
argument-hint: 'Issue data, including repository, issue number, and review trigger label'
user-invocable: true
---

# Issue implementation review

Review the implementation for the supplied issue against its final plan, the issue's latest instructions, and the recorded implementation work. Decide whether it is ready for a pull request. If it is, create the pull request with a summary of the whole process. If it is not, report actionable findings on the issue and tag the responsible reviewer.

## Input and scope

- Treat the supplied issue data as the source for the repository, issue number, title, body, and trigger label. Fetch the issue and its relevant comments/metadata before reviewing.
- The supported review triggers are `fab-review` and `fab-auto-review`. If the issue number, repository, or trigger label cannot be determined, ask for the missing information rather than guessing.
- Keep codebase investigation inside the current repository/worktree. Never inspect parent directories, sibling worktrees, or other paths outside it.
- Review the final plan, all relevant `*_implementation.md` logs, the issue's latest comments/instructions, and the complete issue-branch changes against the target base branch. Do not edit the implementation or plan as part of this review.

## Procedure

1. **Record the review state.** Determine whether the trigger is `fab-review` or `fab-auto-review`. Note the issue assignee and creator. Remove the supplied review trigger label from the issue.
2. **Gather the process context.** Identify the final plan, the implementation branch, and all implementation logs under `./issues/<issue-number>/`. Read the logs in timestamp order to understand what was done across runs, what remains, and any documented deviations. If the final plan or implementation branch cannot be identified, or required context is contradictory, do not approve; report the blocker on the issue and tag the responsible reviewer.
3. **Review the changes.** Compare the full branch diff with the final plan and latest user/issue instructions. Check for correctness, regressions, missing requirements, appropriate tests and docs, and unrelated changes. Inspect relevant surrounding code and run the narrowest useful existing validation where feasible. Treat failures, missing required work, unexplained plan deviations, and unresolved blockers as reasons the implementation is not ready. A minor documented adjustment is acceptable when it preserves the plan's intent.
4. **Decide readiness.** The implementation is ready only when it fulfills the final plan and latest instructions, has no material correctness or scope issues, and required validation is successful or any unavailable checks are explicitly justified without leaving a material risk. Do not approve merely because implementation work is committed or because a CI check is absent.
5. **If ready, create or update the pull request.**
   - Check whether a pull request for this issue branch already exists. If one exists, update its description as needed rather than creating a duplicate.
   - Otherwise create a pull request from the issue branch to the repository's appropriate target branch.
   - Include a concise summary of the whole process: the issue goal, plan followed, implementation completed (including any documented minor adjustments), validation performed and results, and links to the issue, plan, and implementation log(s). Include the issue reference so the pull request is linked to it.
   - Do not add an issue label. Report the pull request URL and any GitHub actions that failed.
6. **If not ready, report findings.** Comment on the issue with actionable findings, including the relevant file/area, the problem and its impact, and the necessary follow-up where clear. Tag the assignee if present; otherwise tag the issue creator. Do not create a pull request or add another issue label. If neither reviewer can be identified or commenting/tagging fails, report that explicitly.
7. **Summarize the review.** Report the issue, selected plan, reviewed branch, validation performed and results, readiness decision, pull request URL or issue comment/reviewer mention, and any unresolved blockers. State which requested GitHub actions succeeded. Do not claim a pull request was created or updated unless that action succeeded.

## Safety and failure handling

- Review only the issue's implementation against its stated plan and latest instructions. Do not silently expand scope or make implementation changes.
- Preserve unrelated working-tree changes; do not stage or commit files.
- Use the available Git/GitHub integrations for reading branches and diffs, removing the consumed trigger label, commenting, tagging reviewers, and creating or updating pull requests. If a required operation is unavailable or fails, report the failure explicitly and do not imply the handoff is complete.
- Keep findings factual, specific, and actionable. Distinguish confirmed defects from risks or validation limitations.
