Release are automated, using [`release-please`](https://github.com/google-github-actions/release-please-action) and [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/#summary).

This means that all PR titles should follow the [Angular commit message format](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#-commit-message-format) and use the following types:

-  **build**: Changes that affect the build system or external dependencies (example scopes: rake, gulp, broccoli, npm)
-  **ci**: Changes to our CI configuration files and scripts (examples: GitHub Actions, CircleCi, SauceLabs)
-  **docs**: Documentation only changes
-  **feat**: A new feature (will create a release)
-  **fix**: A bug fix (will create a release)
-  **perf**: A code change that improves performance
-  **refactor**: A code change that neither fixes a bug nor adds a feature
-  **test**: Adding missing tests or correcting existing tests

Procedure:

1. Make sure the PR's title follows the conventional commit format and uses one of the prefixes above.
2. If the change is a breaking change, be sure to add `!` to the type.
3. Rebase your branch (`git rebase -i origin master && git push --force-with-lease`) and edit your branch's commit history so that it's
   intelligible to reviewers.
4. Merge all relevant PRs to `master`, this will update the `release-please`-generated PR.
5. Merge the `release-please`-generated PR into `master`.
6. `release-please` will automatically increment versions, create tags, GitHub
   releases, and publish to rubygems.org

# For breaking changes

1. *Don't* add a `!` to the commit type (e.g. `chore: Drop Ruby 3.2`)
2. Add `BREAKING CHANGE: <explanation>` in the PR body
3. Squash merge

The commit should look like:

```
chore: Drop Ruby 3.2

BREAKING CHANGE: Drop EOL Ruby 3.2, now requires ruby >= 3.3.0
```

# If a PR was merged without a `type`

**Do not create a new PR.**

Instead, edit the **merged** PR and append the following to the PR's description:

```md
BEGIN_COMMIT_OVERRIDE
<type>: <description>
END_COMMIT_OVERRIDE
```

(See https://github.com/maid/maid/pull/194,
https://github.com/maid/maid/pull/191 for examples.)

Then run the `Release` action again
[here](https://github.com/maid/maid/actions/workflows/release.yml).
`release-please` will pick this up and use the override to parse the changes in
the PR.

# To manually specify a release version (should only be necessary for prereleases)

Edit the `.github/workflows/release.yml` file and uncomment L49-50 to set
`prelease: true` and `release-as: <version>`.

> Note that `release-please` only understands semver proper, so
> `v1.0.0.alpha.1` will result in `v1.0.0`. Instead, specify the version as
> `v1.0.0-alpha.1`. Rubygems will replace `-` with `.pre.` when processing the
> version[^0].

Once the prerelease is made (i.e. the `release-please`-generated PR merged),
comment L34-35 again and merge to avoid issues with the next release as these
options will override anything else.

# To create a full release after a series of prereleases:

Make an empty commit **on the `master` branch directly** with `git commit --allow-empty -m "chore: release x.x.x" -m "Release-As: x.x.x"`, see https://github.com/googleapis/release-please/blob/2b56b2213c10c6a0d3265746b10b19fbfce47292/README.md#how-do-i-change-the-version-number.

> It is imperative that the commit be made directly on `master` and not via a PR as the latter won't do anything.

# To debug release-please

In a branch, make changes to the `release-please-config.json` file, push to the remote, then run this command:

`$ npx release-please release-pr --token=<(preferably readonly) PAT> --repo-url="maid/maid" --debug --dry-run --target-branch <branch name>`


[^0]: https://github.com/rubygems/rubygems/blob/18dbac7d149fb03e4e715be79e284741f800882d/lib/rubygems/version.rb#L229
