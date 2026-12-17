# Style guide: the "Validation performed" PR section

How to compose the `# Validation performed` section of a PR description. Reference examples: y-scope/spider#485, y-scope/clp#2418, and y-scope/clp#2479 (full E2E chains); y-scope/clp#2408 and y-scope/spider#384 (per-component checks); y-scope/clp#2510 and y-scope/spider#452 (render-equivalence and trivial-change forms).

## Core principle

The section is **evidence, not narrative**. For each claim, ask what result would distinguish a
working change from a plausible broken one. Use `command → Expected: <literal output>` for checks
that need demonstrating. A short, fully CI-covered change may need only a sentence.

For example, equal row counts show that two scans returned the same number of rows. If the change
also remaps columns, a reader that swaps two values would still pass. Show a query with distinct
values in a known column order, or narrow the claim to row counts.

## Calibrate the section to the change

Match the evidence to what the change can actually break. Four tiers, all seen in the merged PRs:

- **Trivial / fully CI-covered.** If no validation was performed, say so and explain why. For
  example, [connector #117](https://github.com/y-scope/clp-plugin-presto-connector/pull/117) says:
  “None; the change only edits the single `CODEOWNERS` rule.” If CI covers the change, name the
  check. Link the run when its result is the evidence. Don't repeat routine checks manually.
- **Render-only** (a chart/template change that must not alter output). Lead with a render-equivalence check — `helm template` byte-identical before and after (#2510 step 1, #2492 step 1, #420) — then show only the deltas the change is meant to produce.
- **Fix** (show the failure, then the fix). Reproduce the broken state (error text / failing row), then the same run passing after the change; the contrast *is* the proof (#2434 before/after `compression_jobs` row; #386 before/after CI-run links).
- **Feature / integration** (the full treatment this guide describes). Environment-as-facts, the configuration under review, and a command→output evidence chain named after the claim it proves (#2418, #2479, #485).

## Audience split: PR section vs. replay doc

The PR section is for the **reviewer** to audit the integration/configuration under review and catch mistakes before merge; a separate local replay doc (in the repo's untracked notes/) is for the author to demo and re-test. Consequences for the PR section:

- **No temporary scaffolding**: omit dev-image builds/loads (`kind load`), stand-in service spin-up (MinIO deploy/seeding), and post-install hacks. Describe stand-ins once in the `> [!NOTE]` (what was substituted and why it's faithful) — never as steps.
- **Environment is stated as facts, not setup instructions** ("an S3 bucket `clp-logs` seeded with 4 JSONL objects, e.g. `<one sample event>`"), with a sample rather than an inventory.
- **Expose the exact configuration under review**: the values overlay/config used goes in the section, condensed — real YAML keys for the switches that matter, and `key: # one-sentence comment` for blocks whose details don't affect the review (e.g. `logs_input: # S3 ingestion config (type s3 + bucket credentials)`). Never a full 100-line dump, never pure prose.
- Full copy-paste reproducibility (image builds, fixtures, teardown, gotchas) lives in the replay doc, not the PR.

## Show, don't tell

- **Never state an outcome you can show.** Every claim in an Expected — a DB row changing state, a pod set, an id matching across systems — gets its own command + literal output. If you catch yourself writing "and X shows Y", replace it with the query and its output.
- **Prefer markdown tables for DB rows** (convert the `mariadb --table` output); use fenced blocks for logs/CLI output. Tip: `mariadb` only pretty-prints on a TTY — add `--table` when running through `kubectl exec`.
- **Every output gets a one-line lead-in** saying what it is / which component produced it ("The commit task registered the archive in CLP's metadata table:"). Mixture, not text-heavy: one sentence per output, interpretation beyond that limited to a parenthetical on the Expected line.
- Cross-system evidence chains (e.g. one archive id appearing in the executor's job output, the metadata DB, and the bucket) get their own step, one labeled command+output per system.

## Structure

For a single check, put the command and result directly under `# Validation performed`. For several
independent concerns, group the evidence so reviewers can find the check for each claim:

- Start with one or two sentences stating what the checks cover.
- A `> [!IMPORTANT]` callout only if the PR is blocked or CI is expectedly red: state what it's blocked on, why CI fails, and the exact unblock condition.
- `## N. <check group>` subsections, one per concern. Name an E2E section after the claim it proves ("E2E: compression job submitted in k8s lands in Spider storage"), not the mechanism.
- Within a group: numbered steps starting at 0 (environment setup) or 1. Each step is a short imperative sentence, a fenced code block with the exact command(s), then `Expected:` followed by the literal output (fenced if multi-line, inline if short).

## Rules

### Reproducibility

- **Omit routine setup.** If the normal test command works as documented, skip the build steps and
  local shortcuts. Explain any setup changes needed to reproduce the check. Always disclose test
  stand-ins as described under [Honesty](#honesty).
- **Describe the behavior under test in the reader's terms.** For example, "the records contain a
  `timestamp` field, but the table has no `timestamp` column" explains why the test matters without
  introducing the test framework's file names or internal column names.
- **Commands are copy-pasteable** — full paths and flags, nothing elided inside a command. Placeholders only for values the reader must supply, marked with angle brackets (`<dev tag>`, `<pass>`).
- **Expected output is literal.** Paste the real lines (trim noise). For count/query checks, put the expected value inline as a comment: `grep -c 'pattern'   # -> 6`.

### Non-redundancy (prune aggressively)

- **Omit what CI already checks.** Lint, render, format — if a workflow enforces it on every PR, do not restate it as a manual step. This includes checks that CI *will* enforce once a blocker lands (e.g. a dependency-download flow that `helm dependency build` in CI exercises on every future PR) — once proven mundane, drop the section.
- **Omit checks implied by a stronger later check.** If step N can only succeed when X is healthy, do not keep a separate "X is healthy" step. Example: a job landing in a service's database implies the service was up, reachable, and schema-initialized — drop those three standalone checks. If a pruned check carried one non-obvious insight, fold it into the surviving step's Expected text as a parenthetical.
- Every numbered step must contribute evidence no other step provides.

### Honesty

- **Report only completed checks as evidence.** For a draft with pending work, say what was verified
  and what remains unverified. A CI status is not a before/after result. Never pass off an inferred
  result as observed output or mark unfinished validation complete.
- **Disclose non-production stand-ins in a `> [!NOTE]`**: dev-branch images, in-cluster MinIO instead of S3, mock endpoints — say what was substituted and why the substitution is faithful.
- **If a real dependency doesn't exist yet**, validate against a stand-in built the same way the real one will be, label it as such, and state what re-validation happens when the real one lands ("once X publishes, the identical flow runs against the real URL").
- **Expected failures are part of validation.** If CI is red by design, say so in the `> [!IMPORTANT]` callout. Never let a reviewer discover an expected failure themselves.
- **State the scope boundary**: what is intentionally NOT validated and why ("tasks remain pending — scheduler/worker are deferred upstream; that boundary is the intended scope of this PR"). Distinguish "not tested" from "not applicable."

### Formatting

- **One line per sentence-flow, everywhere.** All prose — intro paragraphs, step descriptions, `Expected:` texts, callout bodies — is written as single unwrapped lines, the same way `> [!IMPORTANT]`/`> [!NOTE]` callouts are written. Never hard-wrap prose mid-sentence at a fixed column; let the renderer wrap. Line breaks inside fenced code blocks are fine (they're commands/output, not prose).
- No screenshots when text output suffices; no prose paragraphs where a command plus its output works. Exception: for a UI/visual change the rendered result *is* the claim — a screenshot is the evidence (the WebUI PRs #2350, #2331); give it a one-line lead-in and, where it adds signal, the underlying data too (e.g. the exported JSONL).
- Keep the section self-contained — never reference local files, private notes, or conversation context a reviewer can't see.
- When editing an existing PR description, fetch the live body first and apply minimal diffs — never overwrite from a stale local draft (this clobbers the author's manual edits).

## Recurring idioms

- **Inline expected values.** For a command whose output is one count/string, append `# -> <value>` instead of a separate Expected block — `grep -c 'SPIDER_.*RESOURCE_GROUP' ...   # -> 0` (#485, #2510).
- **Render-equivalence.** For chart changes, prove "no unintended render change" with a before/after `helm template` diff and state the result as byte-identical (#2510, #2492, #415 step 2).
- **CI-run links as evidence.** For CI/workflow changes, link the actual green run (and, for a fix, the prior red run) rather than describing it (#386, #413).
- **Fork-based validation.** When the real registry/publish/infra doesn't exist yet, run the identical flow on your fork, disclose it in a `> [!NOTE]`, and link the run/artifact (#413, #376).
- **Annotated output.** Interpret rows with inline comments inside the output block instead of a following paragraph — `| 1 | NULL |   (EM 1 = general pool)` (#485).

## Worked example

See the `# Validation performed` section of y-scope/clp#2418 (mirrored in 20001020ycx/clp#4) for a complete instance of this style: a single E2E named after its claim, starting from environment-as-facts (step 0) and the condensed values overlay under review (step 1), then an evidence chain of command → output steps — DB state tables, the executor system's own database, a cross-system archive-id trace, and the final search output — with stand-ins disclosed once in the NOTE callout and zero scaffolding steps.
