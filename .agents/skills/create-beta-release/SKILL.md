---
name: create-beta-release
description: Prepare a Cake.AzureDevOps beta release draft from an existing release branch with reviewed notes and a safe beta number. Never merges branches, creates tags or publishes the release.
---

# Create a beta release

Prepare a prerelease **draft** without finishing the stable release. Do not
merge/delete branches, create/push tags, publish releases, or alter the stable
draft, package specifications or documentation.

## Select the version

Require `X.Y.Z` or `X.Y.Z-beta.N`, where `N` is a positive integer without leading
zeroes. The branch and milestone are always `release/X.Y.Z` and `X.Y.Z`.
Infer the stable version only from an exact release branch name; otherwise list
canonical remote release branches and ask.

Require a clean checkout and authenticated `gh` with release permissions on
`cake-contrib/Cake.AzureDevOps`. Verify fetch and push URLs with `git remote -v`.
Commands assume `upstream` is the canonical remote; substitute the actual remote,
not a fork. Stop if none exists.

```powershell
git fetch upstream --prune
git rev-parse upstream/release/X.Y.Z
gh api --paginate "repos/cake-contrib/Cake.AzureDevOps/releases?per_page=100" --jq '.[] | {tag_name,draft,prerelease,target_commitish}'
git ls-remote --tags upstream "refs/tags/X.Y.Z-beta.*"
```

Record the remote release SHA. If a local release branch differs, stop and ask
whether unpushed work needs to be pushed first; do not enter another worktree.
Report command errors, never interpret them as an empty release/tag list.

If no beta number was supplied, propose one more than the highest existing beta
number across releases (including drafts) and remote tags, or `1` when none exist.
Compare numbers numerically. Ask for confirmation of the proposed version.
An explicit version must also exceed every published beta and remote beta tag
for this stable version. Never reuse a published version or tag.
If the selected version already has a draft, ask whether to update it or choose
the next number.

## Check CI and release notes

Use the exact recorded SHA, not an earlier successful build:

```powershell
gh run list --repo cake-contrib/Cake.AzureDevOps --branch release/X.Y.Z --commit <release-commit-sha> --limit 100
gh api --paginate "repos/cake-contrib/Cake.AzureDevOps/commits/<release-commit-sha>/check-runs?per_page=100" --jq '.check_runs[] | {name,status,conclusion,html_url}'
gh api --paginate "repos/cake-contrib/Cake.AzureDevOps/commits/<release-commit-sha>/status?per_page=100" --jq '.statuses[] | {context,state,target_url}'
```

Verify Azure Pipelines and AppVeyor results, following their links if needed.
No GitHub Actions runs does not imply success. For failed, pending, missing or
unexplained skipped checks, report the findings and ask whether to continue.

Follow the release-note checks in [finish-release](../finish-release/SKILL.md),
using the stable milestone and release branch. This repository has no release
news posts; compare delivered changes with the stable GitHub draft instead.
Open milestone items are allowed for a beta, but are not delivered changes.
Report missing milestone assignments and discrepancies and ask how to proceed;
do not automatically change the stable draft.

Use [create-github-release-draft](../create-github-release-draft/SKILL.md) to
prepare cumulative beta notes from delivered milestone changes and branch history,
with the stable draft as source material. If it is missing, report that and ask
permission to prepare notes from the milestone/history rather than silently
substituting generated notes. Use source `upstream/release/X.Y.Z` at the recorded
SHA and target `release/X.Y.Z`.

## Create and verify

Ask for confirmation of the beta version, target and completed notes.
Fetch again and compare the release SHA; if it changed, repeat CI and note review.
Recheck releases and tags, including the requirement that the selected number
exceeds every published beta and remote beta tag for this stable version.

Use the shared draft skill to create or explicitly update only the selected beta.
Stop on errors. Verify:

* Name/tag `X.Y.Z-beta.N`, `isDraft: true`, `isPrerelease: true`.
* Target `release/X.Y.Z` and the reviewed stored notes.
* No beta tag exists remotely and the working tree is unchanged.
* The stable draft and all branches remain unchanged.

Return the draft URL and ask the user to review and publish it manually, keeping
the release branch as target and the prerelease option enabled. Publication
creates the tag used by the Cake.Recipe publishing build; confirm that build and
the actual NuGet prerelease versions after publication rather than assuming
packages exist or the NuGet version spelling matches the tag. Recheck CI and notes
if the branch moves before publication. Keep the release branch and stable draft
for later betas and the eventual stable release.
