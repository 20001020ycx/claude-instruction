# Comments and docs: describe the current state, not the change

Code comments and user docs are read by people who never see the diff that introduced them. Write them for a reader of the current file, not for a reviewer of the PR.

## The mistake

When changing code, it's tempting to write comments (and user docs) that narrate the diff: what moved, was removed, or was replaced. They only make sense to someone who saw the previous version. A reader of the file never sees that version, so these comments add nothing or confuse them.

Examples from y-scope/clp#2618:

- `# The storage type is set by global.archiveOutputStorageType.` above `storage: {}` — it only explains why `type` disappeared from that spot.
- `# It's a global value because the Spider subchart also needs it ...` — justifies the change instead of describing the value.
- User docs: "set the storage type with `global.archiveOutputStorageType` instead of `type`" — written for someone migrating an existing deployment, not for a reader learning how to configure it.

## The rule

- Write every comment and doc for a reader who sees only the current file and knows nothing about its history or the PR.
- Describe what the code or value is or does, its constraints, and non-obvious reasons. Never describe what it used to be or what changed.
- Don't write a comment that restates the code next to it. If the reader can see it from the code, delete the comment.
- User docs explain how to use the feature in general. Don't assume the reader has an existing deployment to migrate.
- History and migration belong in the commit message, the PR description, or release notes. (An error message aimed at old config, such as a migration guard, is fine.)
- Match the file's existing comment style.

Red flags: "instead of", "moved to", "now", "no longer", "replaces", "is set by X (rather than here)", "repeated here because", and a comment whose only job is to explain why something is missing.

## The test

Before finishing, reread every added comment and doc line and ask: if this were the file's first commit, would this line still make sense and add information? If not, rewrite or delete it.

For example, y-scope/clp#2618 ended up with one comment that says what the value means, and none on `storage: {}` or on the Spider worker volume extras, because those comments only restated the code:

```yaml
global:
  # Where archives are stored: "fs" or "s3".
  archiveOutputStorageType: "fs"

clpConfig:
  archive_output:
    storage: {}
```
