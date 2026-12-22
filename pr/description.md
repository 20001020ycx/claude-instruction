# Style guide: the "Description" PR section

How to compose the `# Description` section of a PR — the block under `# Description` in the CLP/Spider PR template, *not* the whole PR body (the checklist, validation section, and auto-generated CodeRabbit summary are separate). Reference examples: y-scope/clp#2510 and #2438 (fix, problem→solution), y-scope/spider#485 and y-scope/clp#2418 (feature with snippet + scope), y-scope/spider#403 and #384 (series context + reviewer routing).

## Core principle

Write for a maintainer who knows the project but hasn't investigated the issue. Before opening the
diff, they should understand **why this change is needed, why this approach fits, and where to look
closely**. The diff shows the edits. Use the description to explain the reasoning a reader cannot
recover from those edits alone.

Start with the shortest accurate account of the problem → change → scope. Anchor it in a concrete
example when that helps. Don't turn these prompts into mandatory headings.

## Calibrate length to the change

- **Title says it all** → `See PR title.`, optionally plus one clarifying line or a callout (#2481, #2457, #383). Don't pad a self-explanatory change into paragraphs.
- **Small / mechanical** → one short paragraph naming the change and, if non-obvious, why (#452, #420).
- **Fix** → the problem with evidence, then the one-line fix (#2434, #2510).
- **Feature / integration** → problem or motivation, then what the PR does, then the scope boundary and deferred work (#2418, #485, #2479).

## Choose the opening that helps the reader

- **Fix or dependency upgrade:** Lead with the observed failure. Show the error, failing config, or
  unexpected result. Explain the cause and how the change addresses it.
- **New interface:** If the example is easier to follow once the reader knows the contract, define
  it first. In [connector #112][getter], knowing that `CLP_GET_TIMESTAMP` reads a stored timestamp
  rather than converting an epoch value makes the `NULL` results for ordinary integers meaningful.
- **Deprecation:** Explain the problem and show the replacement. Choose an example that represents
  the whole problem, not just the case that led you to it. [Connector #114][suffix] uses
  `{"status": 200}` and `{"status": "OK"}`. The connector generates `status_bigint`, but a reader of
  the query could mistake it for an original field. `CLP_GET_BIGINT('status')` makes the path and
  type explicit. A timestamp example might suggest a timestamp-specific workaround.
- **Mechanical change:** State the change and its effect. [Connector #117][owners] names who will
  stop receiving automatic review requests and who still owns the files. One paragraph is enough.

Whichever way you start, name the user-visible change. State a scope boundary or follow-up when a
reader might otherwise expect more from the PR.

[getter]: https://github.com/y-scope/clp-plugin-presto-connector/pull/112
[suffix]: https://github.com/y-scope/clp-plugin-presto-connector/pull/114
[owners]: https://github.com/y-scope/clp-plugin-presto-connector/pull/117

## Establish the motivation from the reader's perspective

**Say why the change matters, then stop.** Name who benefits and what gets easier. If the benefit
is less maintenance, describe the work that goes away. Don't add a hypothetical failure to make
the case sound stronger. Prefer everyday language when a technical term adds nothing.

For example, “With an IAM role, the AWS SDK refreshes credentials automatically, so administrators
no longer have to update each worker's configuration when the keys change.”

Give the reviewer the shortest accurate explanation of the problem, not the history of how you
investigated it. For a non-obvious change, let each paragraph answer the question raised by the
previous one:

- **What did we observe?** Start with the smallest example that shows the situation: a pair of
  database rows, a failing query, or an unexpected result.
- **Why does it happen?** Explain only the conditions needed to understand the example. Distinguish
  a possible cause from a verified one.
- **What changes for the user?** Show what normally works, then what happens under those conditions.
  Use the same example so the reader can see the difference.
- **Why isn't the existing interface enough?** Say what users can still do and exactly where it
  falls short. If a workaround exists, don't describe the operation as impossible.

These questions are prompts, not required headings. Skip any that the example already answers.
Keep history only when it explains the need for the change. Put relevant but separate limitations in
a NOTE that states when they occur and what users will see.

## Decide what earns a place

Group edits by the purpose they serve. If five dependencies change to build one new reader, explain
why we need the reader. A bulleted inventory of packages is still a walkthrough of the diff.
If one dependency raises the minimum compiler version, say so: that changes what a builder must do.

Keep a technical detail when removing it would hide a constraint, a trade-off, a user action, or a
reason to scrutinize the design. Pair the constraint with its consequence: what did the old approach
rely on, what changed, and why does that lead to this solution? Naming the old and new methods alone
doesn't explain that choice.

Use prose for a single line of reasoning. Add a heading when it helps the reader find a distinct
concern, or a list when the items are genuinely independent. A large diff can have a small story.

## Show the shape of the change with a snippet

When the change introduces or alters a config/API surface, show it rather than describe it: the before/after YAML (#2510), the values a user would actually write (#485 `pools`, #397 the precedence cases), the compose wiring (#381). Tie it forward to the evidence — "the `values.yaml` above is used throughout the validation section below" (#485).

## Callouts

- `> [!IMPORTANT]` — **hard blockers only.** Name exactly what the PR is blocked on: "Blocked on #2456 for referencing compression coordinator config" (#2457); the dependency list in #2418.
- `> [!NOTE]` — information the reviewer needs that would interrupt the main explanation:
  - Dependencies that aren't hard blocks — "depends on #2404, but not blocked by the upcoming implementation PRs because ..." (#2408).
  - Substitutions and pins — "pin by digest, not tag, because Spider has no stable release yet; TODO tracked in #2482" (#2481).
  - Series context — "Part of the ongoing Spider Huntsman k8s integration; this PR adds storage + database, later PRs add scheduler/executor" (#403, #384, #383).
  - "This PR adds no tests" (#376).

## Breaking changes: say why, and what the user must do

When the title carries `!`, explain what used to work, what changes, and what users should do. Keep
this in the main explanation if it fits there. Use a NOTE for separate migration steps:

- `fullnameOverride` moved to `global`, so users now run `--set global.fullnameOverride` (#2418).
- `spiderConfig.worker.extra_envs` changed from a map to a list of `EnvVar` objects, so old values render an invalid Deployment (#415).
- `worker.replicas` is replaced by `worker.pools` (#485); credentials are now optional in config (#397).

## Notes for reviewers

Use a dedicated `## Note(s) for reviewer(s)` block to steer the review:

- **Cite provenance.** Where the implementation was copied or adapted from, with links — "mirrors CLP's `clp-package-helm.yaml`" (#413), "close copy from CLP" (#383), "based on Sitao's branch, with minor refactor" (#2481). This tells the reviewer what they can skim.
- **Route the review** when different teams own different parts — "Cloud team: review the chart; Spider team: review the user-facing `spiderConfig`" (#403, #384).
- **Flag decisions you want scrutiny on** — naming that should match the real config workflow (#384), a tagging convention (#381).
- **Point at the exact lines / discussion** that motivated the change — link the review thread or the consuming file (#420).

## Enumerate behavior when it matters

When the change defines behavior across cases, list them as a tight bullet matrix instead of prose — the config/env credential precedence in #397 (both set → config; env only → env; config only → config; neither → startup error). A reviewer verifies a list faster than a paragraph.

## Formatting

- **One line per sentence-flow; never hard-wrap prose** — the Description is typed into GitHub's form, not linted at 100 chars. See [[convention.md]] (the PR-descriptions section).
- Write in the first-person plural / `This PR ...`; use imperative for what the change does.
- **Don't restate the diff line by line.** Describe intent and shape; link to specific files or lines only when they anchor a point.
- **Leave out trivial changes.** Version bumps (the chart `version`, a dependency's `dev.N`) and other simple, mechanical edits are visible in the diff; don't list them. Mention one only when the reviewer must act on it, e.g. a blocker such as an unpublished dependency version.
- Leave the template's `# Checklist` and HTML comments in place, and fill the Description above them. Never hand-write the `## Summary by CodeRabbit` block — it is auto-generated.

## Editorial pass before publishing or revising

Read the description on its own, without the diff or conversation. What would you want to know next
after each paragraph? Move an explanation earlier if the reader needs it to understand the example.
For each detail, ask “What should the reader conclude from this?” If the answer is clearer in your
notes than in the PR, put it in the PR. If the example already makes the point, let it stand.
Cut a sentence if removing it changes nothing about what the reviewer understands, checks, or does.

When incorporating feedback, revise the affected passage as a whole rather than appending one
sentence per request. Preserve unrelated edits in the live body. Check that the final claims still
match the code and the [validation evidence](validation-section-style.md).

## Worked examples

- [Dependency upgrade: two descriptions of the same diff](examples/dependency-upgrade.md) — which
  details to keep and why. Use the reasoning, not the wording.
- **Minimal:** #2457 — `See PR title.` plus an `> [!IMPORTANT]` blocker, and nothing more.
- **Fix, problem→solution:** #2438 (`## Background` with the error, then `## Summary` of the fix); #2510 (block-style→`null` problem, its two consequences, the flow-style solution, the refactor scope).
- **Feature, snippet + scope:** #485 (the `pools` values block a user writes, a breaking-change NOTE, then the scope) and #2418 (high-level integration summary, `!` migration NOTE, blocker IMPORTANT).
