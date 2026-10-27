# Style guide: the "Description" PR section

How to compose the `# Description` section of a PR — the block under `# Description` in the CLP/Spider PR template, *not* the whole PR body (the checklist, validation section, and auto-generated CodeRabbit summary are separate). Reference examples: y-scope/clp#2510 and #2438 (fix, problem→solution), y-scope/spider#485 and y-scope/clp#2418 (feature with snippet + scope), y-scope/spider#403 and #384 (series context + reviewer routing).

## Core principle

The Description answers **"what changes, and why should the reviewer trust the shape of it"** — problem → change → scope. Lead with the shortest thing that is true; elaborate only as far as the change demands. Keep it concise, and anchor claims with a concrete snippet (error text, config, a values block) rather than adjectives.

## Calibrate length to the change

- **Title says it all** → `See PR title.`, optionally plus one clarifying line or a callout (#2481, #2457, #383). Don't pad a self-explanatory change into paragraphs.
- **Small / mechanical** → one short paragraph naming the change and, if non-obvious, why (#452, #420).
- **Fix** → the problem with evidence, then the one-line fix (#2434, #2510).
- **Feature / integration** → problem or motivation, then what the PR does, then the scope boundary and deferred work (#2418, #485, #2479).

## The shape: problem → change → scope

- **Problem / motivation first** for anything non-obvious. State what is wrong or missing *concretely* — paste the error, the failing config, or the current-behavior snippet. `## Background` describing the failure with its error output (#2438); block-style YAML coalescing to `null` and its two consequences (#2510); "no `serviceAccountName`, so pods run under the default SA, which blocks IRSA" (#420).
- **Then what the PR does**, in plain `This PR ...` sentences. Name the mechanism and the user-visible switch it adds (the value / flag / field): `spiderConfig.worker.pools` (#485), `webui.presto_max_num_search_results` (#2350).
- **Then bound the scope.** State what is intentionally out of scope and what is deferred to follow-up PRs — "the wiring that lets a user select Spider through `clp-config.yaml` is deferred to a future PR" (#2479); "scope is limited to compression jobs; search routing falls back to Celery" (#2418).

## Show the shape of the change with a snippet

When the change introduces or alters a config/API surface, show it rather than describe it: the before/after YAML (#2510), the values a user would actually write (#485 `pools`, #397 the precedence cases), the compose wiring (#381). Tie it forward to the evidence — "the `values.yaml` above is used throughout the validation section below" (#485).

## Callouts

- `> [!IMPORTANT]` — **hard blockers only.** Name exactly what the PR is blocked on: "Blocked on #2456 for referencing compression coordinator config" (#2457); the dependency list in #2418.
- `> [!NOTE]` — everything else the reviewer must know that isn't the main narrative:
  - Breaking-change explanation (see below).
  - Dependencies that aren't hard blocks — "depends on #2404, but not blocked by the upcoming implementation PRs because ..." (#2408).
  - Substitutions and pins — "pin by digest, not tag, because Spider has no stable release yet; TODO tracked in #2482" (#2481).
  - Series context — "Part of the ongoing Spider Huntsman k8s integration; this PR adds storage + database, later PRs add scheduler/executor" (#403, #384, #383).
  - "This PR adds no tests" (#376).

## Breaking changes: say why, and what the user must do

When the title carries `!`, add a NOTE that explains *why* it's breaking and gives the *exact* migration:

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

## Worked examples

- **Minimal:** #2457 — `See PR title.` plus an `> [!IMPORTANT]` blocker, and nothing more.
- **Fix, problem→solution:** #2438 (`## Background` with the error, then `## Summary` of the fix); #2510 (block-style→`null` problem, its two consequences, the flow-style solution, the refactor scope).
- **Feature, snippet + scope:** #485 (the `pools` values block a user writes, a breaking-change NOTE, then the scope) and #2418 (high-level integration summary, `!` migration NOTE, blocker IMPORTANT).
