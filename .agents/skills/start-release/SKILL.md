---
name: start-release
description: Prepare a Cake.AzureDevOps release branch from develop, create a GitHub release draft and update the NuGet release notes links. Use when asked to start or prepare a release.
---

# Start a release

Follow [CONTRIBUTING.md](../../../CONTRIBUTING.md) for the release overview.
These skills are adapted from the [Cake.Issues release skills](https://github.com/cake-contrib/Cake.Issues/tree/develop/.agents/skills).

## Inputs and prerequisites

* Require a stable version `X.Y.Z`. If omitted, list open milestones with
  `gh api --paginate "repos/cake-contrib/Cake.AzureDevOps/milestones?state=open&per_page=100"`
  and ask which version to release.
* Require a clean working tree (`git status --porcelain`) and authenticated `gh`
  with release and push permissions on `cake-contrib/Cake.AzureDevOps`.
* Inspect `git remote -v`. Commands below assume `upstream` points to
  `cake-contrib/Cake.AzureDevOps` for both fetching and pushing. Substitute the
  actual canonical remote throughout; never release from or push to a fork by mistake.
  If no canonical remote exists, stop and ask.
* Verify the milestone exists. List its open issues and pull requests and ask
  whether to proceed if any remain:

  ```powershell
  gh issue list --repo cake-contrib/Cake.AzureDevOps --milestone X.Y.Z --state open --limit 1000
  gh pr list --repo cake-contrib/Cake.AzureDevOps --search "milestone:X.Y.Z" --state open --limit 1000
  ```

  Paginate the API if a list reaches its limit. Command failures are errors,
  not empty results.
* Fetch the canonical remote. Ensure `release/X.Y.Z` does not already exist
  locally or remotely and no release or tag already uses `X.Y.Z`.
  An existing draft requires explicit permission to update, not overwrite.
* Respect the workspace's branch-management rules. If this is an app-managed
  worktree that cannot switch to a release branch, stop and ask for a suitable
  release workspace. Never modify another worktree.

## Preparation

1. Branch from the latest canonical `develop`, not the current feature branch:

   ```powershell
   git fetch upstream --prune
   git switch --no-track -c release/X.Y.Z upstream/develop
   ```

2. Use [create-github-release-draft](../create-github-release-draft/SKILL.md)
   with version and milestone `X.Y.Z`, the local release branch and its recorded
   SHA as source, and `master` as target. This does not require the branch to be
   pushed. Review the notes with the user before creating the draft.
   If draft generation fails, report it explicitly. Release-link preparation may
   continue, but the release preparation remains incomplete until the draft is fixed.

3. Use [update-release-notes-link](../update-release-notes-link/SKILL.md).
   Commit only the two package specifications:

   ```powershell
   git add nuspec/nuget/Cake.AzureDevOps.nuspec nuspec/nuget/Cake.Frosting.AzureDevOps.nuspec
   git commit -m "Update release notes link"
   ```

   If the links already match, report that and do not create an empty commit.
   Apply any repository-required commit trailers.

4. Inspect the diff and history against `upstream/develop`. The only preparation
   change should be the release notes links. Refresh the draft using the shared
   skill with the completed release-branch SHA, rechecking requirements and
   confirming any changed notes before updating it.

5. Ask for confirmation before pushing:

   ```powershell
   git push -u upstream release/X.Y.Z
   ```

6. Inspect check runs and commit statuses for the pushed SHA as described in
   [finish-release](../finish-release/SKILL.md). Report pending, failed or missing
   Azure Pipelines and AppVeyor results rather than treating absence of GitHub
   Actions runs as success.

## Repository-specific scope

Unlike Cake.Issues, this repository has no release news-post directory or
centralized documentation example-version variable. Its examples use unversioned
`#addin "Cake.AzureDevOps"` directives. Do not invent a news post or example-version
commit. There are also no dependencies between this repository's own packages
to advance for a major release. Do not change `Cake.Core` or other external
dependency versions as a substitute.

Leave the draft unpublished and do not create a tag. Hand off the release branch
for review and CI, then use [finish-release](../finish-release/SKILL.md) for the
stable release or [create-beta-release](../create-beta-release/SKILL.md) for a beta.
