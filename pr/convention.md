# Conventions: linting, branch names, PR titles

Rules distilled from y-scope/clp practice. Reference examples: y-scope/clp#2493 (linting iterations), the merged-PR title list, and branches on the 20001020ycx fork.

## Markdown linting

The authority is the repo config `tools/yscope-dev-utils/exports/lint-configs/.markdownlint-cli2.yaml` (MD013 `line_length: 100`, `stern: true`). Verify with:

```bash
npx --yes markdownlint-cli2 --config tools/yscope-dev-utils/exports/lint-configs/.markdownlint-cli2.yaml <file.md>
```

### The ruler is a ceiling, not a fill target

- Lines may be **up to and including 100 characters**. A line that is exactly 100 chars is legal — do not "fix" it.
- When writing **new** prose, wrap to fill lines close to 100 (no premature breaks that leave short ragged lines mid-paragraph).
- **Never rewrap existing lines you aren't otherwise changing.** Re-authoring a paragraph with different (but still legal) break points is pure diff churn; a reviewer sees a change with no justification. Corollary: restructure documents with surgical edits that move content **verbatim** — never regenerate a whole file to make a targeted change. Every changed line must trace to the request.
- Rewrap a paragraph only when an actual edit to it (word added/removed) forces the wrap points to move — and then rewrap only that paragraph.

### Other rules that recur

- No consecutive blank lines (MD012); no trailing whitespace (MD009); blank line before and after fenced code blocks (MD031); file ends with exactly one newline.
- Docs must also pass the strict Sphinx build — `task docs:site` runs with `--nitpicky --fail-on-warning`, so every `[ref]`-style link needs a matching definition at the bottom of the file (deleting a link definition that another block still references breaks the build).
- In YAML snippets, comment out list entries as `# - "entry"` (space after `#`, quoted). Remember: a block list whose only entry is commented parses to `null`, and Helm's null handling restores chart defaults — use `[]` or a flow list `[ # "entry" ]` to express "empty".
- Non-markdown lint gate that recurs: any change under `tools/deployment/package-helm/` (even comment-only) requires bumping the chart `version` in `Chart.yaml`, or the `ct lint` CI job fails.

## Branch naming

Format:

```
<type>/<YYYY-MM-DD>-<short-slug>
```

- `<type>` — the conventional-commit type of the branch's primary change: `feat`, `fix`, `docs`, `refactor`, `chore`, `build`, `ci`, `test`.
- `<YYYY-MM-DD>` — the date implementation starts.
- `<short-slug>` — 2–4 hyphenated words describing the change.

Real examples: `docs/2026-08-22-external-db-guide`, `docs/2026-08-04-spider-helm-guide`, `fix/2026-07-30-resolve-default-aws-credentials`, `feat/2026-07-21-spider-storage-subchart`.

## PR titles

Titles double as the squash-merge commit message, so they follow the [Conventional Commits][conventional-commits] format exactly:

```
<type>(<scope>): <Imperative summary ending with a period.>
```

Rules, all observed in merged y-scope/clp PRs:

- **Type**: `feat`, `fix`, `docs`, `refactor`, `chore`, `build`, `ci` (see the [commitizen types][commit-types] for the full list).
- **Scope**: optional but preferred; names the component or area — e.g. `(helm)`, `(clp-package)`, `(webui)`, `(deps)`, `(lint)`, `(spider)`, `(clp-s)`, `(compression-coordinator)`, `(build)`, `(rust)`. Omit it for cross-cutting changes (`docs: ...`, `ci: ...`).
- **Breaking changes**: mark with `!` after the scope — `refactor(webui)!: ...` — and tick the breaking-change box in the PR checklist.
- **Summary**: imperative mood ("Add", "Pin", "Remove", "Bump"), first word capitalized, and **ends with a period**.
- **Code identifiers in backticks**, exactly as in prose — e.g. ``fix(helm): Add the missing `max_concurrent_jobs` config option for `compression-coordinator` in the values file.``
- Two related changes in one PR are joined with a semicolon, each clause imperative and capitalized — e.g. `build(rust): Manage crate dependency versions centrally through the Cargo workspace; Upgrade Rust dependencies to their latest compatible versions.`
- Issue references go in parentheses at the end, before the period's clause boundary — `(fixes #390)`, `(resolves #1680)`.

Good examples:

```
chore(deps): Pin Spider dependencies to the `v0.1.0-rc.0-huntsman` release instead of tracking `main`.
docs(spider): Add a user guide for deploying Spider and related components with the CLP Helm chart.
fix(compression-coordinator): Ensure running Spider jobs always have a `dispatch_time`.
```

Anti-patterns (seen in the wild; do not imitate): `WIP: ...` prefixes, branch-name-as-title (`Feat/archive storage telemetry no tests`), lowercase non-imperative summaries (`fix(build): fix task core on Ubuntu 26.04`).

## PR descriptions

For YScope PRs, use the [CLP template][clp-template] unless the user specifies otherwise. For
`clp-plugin-presto-connector`, this **replaces** the connector's template. Do not combine the two
checklists or keep the connector's separate breaking changes section.

1. `# Description` — follow the [description guide](description.md). Explain breaking changes and
   migration here, not in a standalone `# Breaking changes` section.
2. `# Checklist` — use CLP's three items: contribution guidelines, breaking status reflected in the
   title, and documentation. Check an item only when satisfied.
3. `# Validation performed` — follow the [validation guide](validation-section-style.md).

Keep the template's HTML comments and link definitions. When editing an existing PR, fetch the live
body first. Preserve unrelated author edits and bot-managed sections.

The PR description is typed into GitHub's web form, **not** a `.md` file in the repo — so the markdownlint MD013 `line_length: 100` rule does **not** apply. Do not hard-wrap description prose at 100 characters.

- Write each paragraph as one continuous line (or one line per sentence) and let GitHub's markdown renderer wrap it to the reader's viewport.
- Reserve line breaks for actual markdown structure — separate paragraphs, list items, headings, and fenced code blocks — where the break changes how the text renders.
- The goal is text that **breaks naturally in the rendered PR markdown**, not text that fits an 80/100-char ruler in the source.

[clp-template]: https://github.com/y-scope/clp/blob/main/.github/PULL_REQUEST_TEMPLATE.md
[commit-types]: https://github.com/commitizen/conventional-commit-types/blob/master/index.json
[conventional-commits]: https://www.conventionalcommits.org
