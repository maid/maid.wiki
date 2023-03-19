Release are automated, using [`release-please`](https://github.com/google-github-actions/release-please-action) and [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/#summary).

Basic procedure:

-   Make sure all commits follow the conventional commit format (this is
    imperative for release-please to understand the changes and properly
    increment versions)
-   Merge all relevant PRs to `master`
-   `release-please` creates a PR with all the changes to go into that release
-   Merge more PRs to `master` until the release is ready
-   Merge the `release-please` PR into `master` to create the release

Version is automatically incremented, tags created, github release published,
and new gem pushed to rubygems.org
