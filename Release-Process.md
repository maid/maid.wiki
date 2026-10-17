Releases are automated with [`semantic-release`](https://github.com/semantic-release/semantic-release) and [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/#summary), configured in [`.releaserc.json`](https://github.com/maid/maid/blob/master/.releaserc.json). This replaced `release-please` in [#334](https://github.com/maid/maid/pull/334).

All PR titles must follow the [Angular commit message format](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#-commit-message-format) and use one of these types:

- **build**: Changes that affect the build system or external dependencies (example scopes: rake, gulp, broccoli, npm)
- **chore**: Changes that don't modify source or test files
- **ci**: Changes to our CI configuration files and scripts (examples: GitHub Actions, CircleCi, SauceLabs)
- **docs**: Documentation only changes
- **feat**: A new feature (creates a release)
- **fix**: A bug fix (creates a release)
- **perf**: A code change that improves performance
- **refactor**: A code change that neither fixes a bug nor adds a feature
- **revert**: Reverts a previous commit
- **style**: Changes that do not affect the meaning of the code (white-space, formatting, etc.)
- **test**: Adding missing tests or correcting existing tests

PR titles are validated by [commitlint](https://commitlint.js.org/) (config: [`.commitlintrc.json`](https://github.com/maid/maid/blob/master/.commitlintrc.json)) in the [Lint workflow](https://github.com/maid/maid/actions/workflows/lint.yml).

Procedure:

1. Make sure the PR's title follows the conventional commit format and uses one of the prefixes above.
2. Get the PR reviewed and merge it into `master` with a **squash merge**. The squashed commit message is the PR title (subject) plus the PR body, so anything you put in the PR body (e.g. a `BREAKING CHANGE:` footer) becomes part of the commit message that `semantic-release` reads.
3. On every push to `master`, the [Release workflow](https://github.com/maid/maid/actions/workflows/release.yml) runs `semantic-release`, which:
   - computes the next version from the commit messages,
   - updates `CHANGELOG.md`, `lib/maid/version.rb` and `Gemfile.lock`,
   - commits and tags the release, creates the GitHub release, and publishes the gem to rubygems.org.

# Versioning

`semantic-release` reads the **commit messages** to decide the bump:

- breaking change → major
- `feat` → minor
- `fix` / `perf` → patch

While the project is on `0.x`, `.releaserc.json` overrides breaking changes to bump **minor** instead of major (so a breaking change produces `0.x+1.0`). To cut a real `1.0.0`, remove the `releaseRules` override in `.releaserc.json`.

# For breaking changes

Do **not** add `!` to the commit type — commitlint rejects it. Instead, add a `BREAKING CHANGE:` footer to the **PR body**:

```
BREAKING CHANGE: Maid now requires Ruby >= 3.3.0; Ruby 3.2 is EOL.
```

This repository is configured so that squash merges use the **PR body** as the commit body (`squash_merge_commit_message = PR_BODY`), so the footer ends up in the commit message that `semantic-release` parses. The resulting squash commit looks like:

```
chore: Drop Ruby 3.2

BREAKING CHANGE: Maid now requires Ruby >= 3.3.0; Ruby 3.2 is EOL.
```

The keyword must be exactly `BREAKING CHANGE:` (with a space). The hyphenated `BREAKING-CHANGE:` is **not** recognized by the parser.

# If a PR was merged with an incorrect title

`semantic-release` has no commit-override mechanism (that was a `release-please` feature) — it only reads the merged commit message. A merged message can't be changed without rewriting `master`, so recovery is done with follow-up PRs (avoid pushing to `master` directly). What you do depends on whether a release was already cut.

## If no release was cut

This happens when the title isn't parseable at all (e.g. the type is missing). The Release workflow runs but logs _"There are no relevant changes, so no new version is released."_; no tag, GitHub release or gem is created.

Open a PR titled with the correct conventional message. The branch only needs an empty commit (squash merges use the PR title, so the branch commit's message doesn't matter):

```
git checkout master
git pull
git checkout -b fix-release-title
git commit --allow-empty -m "chore: fix release title"
git push -u origin fix-release-title
```

Open the PR titled e.g. `feat: Add cool feature` and squash-merge it. The release is attributed to this new commit; the original unparseable commit stays in history but is ignored.

## If a release was cut and published

A tag, GitHub release and gem already exist. Roll the release back and re-cut it, all through PRs:

1. Delete the GitHub release, the tag and the published gem:

   ```
   gh release delete vX.Y.Z --yes
   git push origin :refs/tags/vX.Y.Z
   git tag -d vX.Y.Z
   gem yank maid -v X.Y.Z
   ```

2. Open a recovery PR that undoes the release commit `semantic-release` created (`chore(release): X.Y.Z [skip ci]`) and title it with the **correct** conventional message, so that merging it cuts the corrected release:

   ```
   git checkout master
   git pull
   git checkout -b undo-release
   git revert --no-commit <release-commit-sha>
   git commit -m "chore: undo accidental vX.Y.Z release"
   git push -u origin undo-release
   ```

   Open the PR titled e.g. `feat: Add cool feature` and squash-merge it. The revert removes the incorrect `CHANGELOG.md` entry and restores `lib/maid/version.rb` and `Gemfile.lock`; the PR title determines the new version.

The `v1.0.0` rollback is an example of step 1 ([#361](https://github.com/maid/maid/pull/361)).

> The incorrect commit stays in history, so the new version is the highest bump among the pending commits and the recovery commit appears in the changelog. This fixes releases that under-counted (e.g. a title that should have been `feat` or a breaking change); one that over-counted can't be brought down without rewriting `master`.

# To debug a release locally

Run `semantic-release` in dry-run mode against a checkout (needs a GitHub token with read access):

```
GITHUB_TOKEN=<token> npx semantic-release --dry-run
```

This prints the commits considered, the computed version and the generated notes without creating a release.
