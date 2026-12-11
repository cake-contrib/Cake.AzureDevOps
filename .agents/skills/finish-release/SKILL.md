---
name: finish-release
description: Verify Cake.AzureDevOps release notes and CI, merge the release into master and master into develop, then optionally remove the release branch. Leaves tagging and publication manual.
---

# Finish a release

Finish a release prepared with [start-release](../start-release/SKILL.md).
This replaces the branch-merging part of `git flow release finish`, not tagging.
Never create a tag or publish a release as part of this skill.

## Prerequisites

* Require stable version `X.Y.Z`. Infer it from an exact `release/X.Y.Z` branch
  name, or list canonical remote release branches and ask.
* Require a clean working tree and authenticated `gh` with permission to push to
  `master` and `develop` in `cake-contrib/Cake.AzureDevOps`.
* Inspect `git remote -v`. Commands use `upstream` for the canonical repository;
  substitute the actual canonical remote throughout. Do not push release merges
  to a fork or operate in another worktree.
* Fetch and record the release SHA:

  ```powershell
  git fetch upstream --prune
  git rev-parse upstream/release/X.Y.Z
  ```

  If a local release branch differs, stop and ask about unpushed work.
  Respect app-managed workspace branch restrictions; ask for an appropriate
  workspace if switching/detaching is not allowed.

## Check CI for the recorded commit

```powershell
gh run list --repo cake-contrib/Cake.AzureDevOps --branch release/X.Y.Z --commit <release-commit-sha> --limit 100
gh api --paginate "repos/cake-contrib/Cake.AzureDevOps/commits/<release-commit-sha>/check-runs?per_page=100" --jq '.check_runs[] | {name,status,conclusion,html_url}'
gh api --paginate "repos/cake-contrib/Cake.AzureDevOps/commits/<release-commit-sha>/status?per_page=100" --jq '.statuses[] | {context,state,target_url}'
```

This repository uses Azure Pipelines and AppVeyor. Check their results for this
SHA, not only GitHub Actions runs. Investigate skipped or missing results.
Report failed, pending or missing required builds and ask whether to continue.
API/authentication failures are errors, never evidence of success.

## Reconcile release notes

There is no website release news post in this repository. Compare the milestone,
delivered branch history and stable GitHub release draft:

```powershell
git --no-pager log --no-merges --format="%H %ad %s" --date=short upstream/master..upstream/release/X.Y.Z
gh issue list --repo cake-contrib/Cake.AzureDevOps --milestone X.Y.Z --state all --limit 1000 --json number,title,labels,state,stateReason
gh pr list --repo cake-contrib/Cake.AzureDevOps --search "milestone:X.Y.Z" --state all --limit 1000 --json number,title,labels,state,mergedAt,mergeCommit,closingIssuesReferences
gh release view X.Y.Z --repo cake-contrib/Cake.AzureDevOps --json body,isDraft,isPrerelease,targetCommitish
```

Paginate REST calls and replace CLI lists which reach their limits.
Verify the stable release remains a draft, is not a prerelease and targets `master`.

* Inspect all release changes, including changes merged from `develop` after
  preparation. For referenced PRs and their closing issues, verify milestone
  assignment and delivery on the release SHA. Resolve PRs for commits without a
  PR number using the commit's `/pulls` API endpoint.
* All milestone issues/PRs must be closed; PRs represented as delivered must be
  merged and present on the branch. Closed issues need implementation evidence.
  Do not list duplicates, not-planned issues or undelivered changes as delivered.
* Cover every user-facing breaking change, feature, improvement and bug.
  Include relevant dependency/documentation updates and current human
  reviewers/reporters. Build-only changes belong in Chores.
* Verify every `nuspec/nuget/*.nuspec` release notes URL points to `X.Y.Z`.
  Recheck requirements against the release source using the shared draft skill,
  including any differences between project references and Frosting dependencies.
* Report missing entries, milestone assignments, open items and incorrect
  requirements. Ask how to resolve discrepancies before merging. Do not
  automatically edit milestones or replace the draft.

Refresh the draft only through
[create-github-release-draft](../create-github-release-draft/SKILL.md), using the
completed release SHA and confirmed notes. Do not regenerate over the reviewed
template with GitReleaseManager. If files need correction, use a clean authorized
release checkout in this workspace, not another session's worktree. Push approved
corrections, wait for CI and repeat reconciliation.

## Merge and push

Ask for confirmation before merging and pushing to **both** stable and development
branches. Fetch again; if the release SHA changed, repeat CI and note checks.
Use detached HEAD to avoid touching branches checked out in other worktrees:

```powershell
git fetch upstream
git switch --detach upstream/master
git merge --no-ff upstream/release/X.Y.Z -m "Merge branch 'release/X.Y.Z'"
git push upstream HEAD:master
git fetch upstream
git switch --detach upstream/develop
git merge --no-ff upstream/master -m "Merge branch 'master' into develop"
git push upstream HEAD:develop
```

Run commands one at a time and stop on failures or conflicts; never proceed to
push after a failed merge. Preserve release metadata and newer development
dependency updates where unambiguous; ask about ambiguous conflicts.
Use repository-required commit trailers on merge commits. Do not force-push.
If branch protection rejects a push, report it and ask for the approved PR
workflow rather than bypassing protection.

Fetch and verify the recorded release SHA is an ancestor of canonical `master`
and `master` is an ancestor of canonical `develop`. A concurrent update or failed
push must be resolved before claiming completion.

## Cleanup and publication handoff

Only after both merges are verified, ask separately whether to delete the
release branch. Delete the canonical remote branch with:

```powershell
git push upstream --delete release/X.Y.Z
```

Inspect `git worktree list` before considering local deletion. Never delete a
branch checked out in another worktree. If a local release branch exists, verify
its tip is included in both remote destination branches and remove it only with
explicit permission. Do not use forced deletion to bypass an unmerged-branch warning.

Return the stable draft URL from `gh release view`. The user must review and
publish it manually with `master` as target and prerelease disabled. Publishing
creates tag `X.Y.Z` for the Cake.Recipe package-publishing build. Do not claim
NuGet publication until the publishing build and packages have been confirmed.
