---
name: close-story
description: Deliver a verified development story and close it in the project tracker. Use when asked to finish and close an active story.
---

# Close Story

1. Identify the active story, its implementation branches, and the project's
   delivery and tracking rules. Confirm the acceptance criteria and required
   checks passed for the final changes. Use `$verify-story` if the evidence is
   missing or stale. Keep the story active while any requirement is unresolved.
2. In each affected repository, commit only the story's changes, follow the
   project's signing policy, and verify required signatures before pushing.
   Push the implementation branch and open or reuse its pull request. Verify
   the PR targets the project's integration branch and contains the intended
   changes. Enable auto-merge if the repository permits it and the story
   requires neither a major nor a minor version bump. Respect any additional
   project rules about merge eligibility and required approvals.
3. Confirm every pull request meets the project's closure criterion. An open
   PR is sufficient when the project allows closure before merge. Close the
   story using its documented tracking mechanism, such as removing the resolved
   story file and publishing the change to the shared stories repository.
   Verify closure and report the commits and PR links.

If a required GPG signing key is locked or the session cannot access required
GitHub tooling or GitHub itself, pause the blocked operation and ask the human
operator for help. Explain the blocked step and resume after the operator
resolves it. Keep the story active while delivery or closure is blocked.
Preserve signing and delivery requirements when retrying and reuse completed
steps after verifying their state.
