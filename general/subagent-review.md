# Review the whole change with a subagent

After finishing a change (a new PR, or new commits on one), always spawn a subagent to review the whole change before reporting it as done. Don't substitute your own reread: the author shares the change's assumptions and misses the same things twice.

## Give the subagent the full context

The subagent knows only what the prompt tells it. Give it the inputs, not your conclusions:

- **Where the change is:** the repo path, the branch, and the exact command for the whole diff against the base branch (not just the last commit). Include any PRs it depends on and how to read them (e.g. `bash -ic 'gh pr diff <n> --repo <owner/repo>'`).
- **Why it exists:** the problem the PR solves.
- **What's settled:** design decisions the user has already made, marked as settled so the reviewer doesn't argue for a different design; known, accepted limitations; work deferred to follow-ups.
- **The PR description:** the draft body before publication, or how to fetch the live body.

## Make it apply the user's guidelines

Point it at these and require it to apply them strictly:

- `~/.claude/CLAUDE.md`, if present.
- `general/comments-and-docs.md`.
- `pr/convention.md`, `pr/description.md`, and `pr/validation-section-style.md`.
- Any language or tool guide in this repo that applies (e.g. `rust/`, `cpp/`, `helm/`).
- The surrounding code's own style and conventions.

## What to ask for

- Does every changed line trace to the PR's purpose? Flag anything unnecessary, speculative, or over-engineered.
- Correctness, verified by running, testing, or rendering where possible, not only by reading.
- Does every added or changed comment and doc line make sense to a reader who never saw the diff?
- Read the PR body before the diff. Can you explain the problem, the proposed solution, and its
  limits without the author's private context? Identify the first unanswered question, if any.
- After reading the diff, check the claims against the code and the validation against what it
  actually proves. Flag an important design choice the prose obscures, or a passage that could be
  cut without losing meaning. Explain what the reviewer would gain from the edit.
- Don't request a list of edits just because they appear in the diff. Different wording or fewer
  headings than the examples are not defects.

Keep it read-only: no edits, commits, pushes, or GitHub comments; experiments go in a copy under `/tmp`. Ask for findings with `file:line`, a concrete failure scenario or the guideline violated, and a suggested fix, with real defects separated from nits, and an explicit "nothing found" when there's nothing.

## After the review

- Verify each finding yourself before acting on it. Don't apply one you can't reproduce or one that conflicts with a settled decision.
- Fix the confirmed findings and re-run the checks they affect.
- Tell the user what the review found, what you fixed, and what you dismissed and why.
