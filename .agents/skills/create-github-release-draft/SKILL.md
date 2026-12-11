---
name: create-github-release-draft
description: Create or refresh a Cake.AzureDevOps stable or beta GitHub release draft using milestone changes, branch history and the shared release template. Never publishes a release or creates a tag.
---

# Create a GitHub release draft

Use from [start-release](../start-release/SKILL.md),
[create-beta-release](../create-beta-release/SKILL.md), or independently.
Only create or update drafts. Do not publish, create tags, merge branches or
change release preparation files.

## Inputs and checks

* Release version: `X.Y.Z` or `X.Y.Z-beta.N`; `N` is a positive integer without
  leading zeroes. The milestone is always the stable version `X.Y.Z`.
* Source ref and its recorded SHA: local `release/X.Y.Z` during release
  preparation, or the fetched canonical release branch for a beta.
* Target: `master` for stable releases, `release/X.Y.Z` for betas.
* Previous published tag: the preceding stable release for a stable release or
  first beta, or the preceding beta of this version for subsequent betas.
  Milestone sections stay cumulative; only history-derived chores and the
  comparison range use the previous beta.
* Explicit permission to update an existing draft.

Ask for ambiguous inputs. Verify a clean working tree, `gh auth status`, the
source ref, milestone and canonical remote. Commands assume `upstream` points
to `cake-contrib/Cake.AzureDevOps`; substitute the verified remote throughout.
For independent beta preparation, use `create-beta-release` for version and CI
checks first; do not bypass its safeguards or recursively invoke it.

```powershell
gh api --paginate "repos/cake-contrib/Cake.AzureDevOps/releases?per_page=100" --jq '.[] | {tag_name,draft,prerelease,target_commitish}'
gh api --paginate "repos/cake-contrib/Cake.AzureDevOps/milestones?state=all&per_page=100" --jq '.[] | {number,title,html_url}'
git ls-remote --tags upstream
git rev-parse <source-ref>
git merge-base --is-ancestor <previous-tag> <source-commit-sha>
```

Fetch the specific previous tag if needed. Stop on command failures, a published
release or a remote tag using the selected version. Read an existing draft as
source material and preserve the stable draft when preparing a beta.

## Gather delivered changes

```powershell
gh issue list --repo cake-contrib/Cake.AzureDevOps --milestone X.Y.Z --state all --limit 1000 --json number,title,url,labels,state,stateReason,author
gh pr list --repo cake-contrib/Cake.AzureDevOps --search "milestone:X.Y.Z" --state all --limit 1000 --json number,title,url,labels,state,author,mergedAt,mergeCommit,closingIssuesReferences
gh label list --repo cake-contrib/Cake.AzureDevOps --limit 200 --json name,description
git --no-pager log --format="%H %s%n%b" <previous-tag>..<source-commit-sha>
```

Paginate REST requests, and replace CLI lists with paginated requests if their
limits are reached. Do not interpret authentication/API errors as empty lists.

* Include only changes delivered on the source SHA. Check merged PR commits
  with `git merge-base --is-ancestor`; investigate equivalent commits for
  rebases/cherry-picks. Closed issues need implementation evidence. Open issues,
  unmerged PRs, duplicates and issues closed as not planned are not delivered.
* Deduplicate an issue and its implementation PR. Prefer the milestone issue
  as the entry. Count distinct delivered milestone entries for the introduction;
  a standalone PR counts as one, and chores do not count.
* Retrieve implementation PRs even if only their closing issues have a milestone.
  Collect actual submitted reviewers using the endpoint below and reporters from
  delivered issues' authors. Exclude bots and stale attribution from old notes.
  Use `None identified` when no human can be identified.

  ```powershell
  gh api --paginate "repos/cake-contrib/Cake.AzureDevOps/pulls/<pr-number>/reviews?per_page=100" --jq '.[] | {user:.user.login,state}'
  ```

* This is one addin, packaged for script runners and Frosting, not the Cake.Issues
  addin family. Use type sections without `General` or per-addin area groups.
  Merge issue and PR labels, selecting the first applicable type in this order:
  `Breaking change`, `Feature`, `Improvement`, `Bug`, `Dependencies`, `Documentation`.
  These names match `GitReleaseManager.yaml`. Resolve missing/conflicting labels
  from the implementation or ask the user.
* Put changes with only the `Build` label in Chores, not user-facing sections.
  Inspect history for other maintenance changes and resolve associated PRs:

  ```powershell
  gh api --paginate "repos/cake-contrib/Cake.AzureDevOps/commits/<commit-sha>/pulls?per_page=100"
  ```

* Link each chore to a PR, issue or direct commit. Never list both a PR and its
  commits, or repeat a milestone entry in Chores. Exclude release-preparation
  commits and all Renovate updates from history-derived chores, checking author
  and bot identity rather than titles alone. Milestone dependency changes remain
  in Dependencies.
* Report missing user-facing milestone assignments and open milestone items.
  Resolve discrepancies before finalizing. Stable releases need confirmation to
  proceed with open items; betas may have open items but cannot claim them as delivered.

## Write and review the notes

Use [release-template.md](templates/release-template.md). Replace all placeholders,
omit empty sections and retain the section order. Do not reuse Cake.Issues-specific
requirements or its versioned website URLs: this repository uses the unversioned
`https://cake-contrib.github.io/Cake.AzureDevOps/` site.

Verify requirements against the recorded **source commit**, not the current
checkout or previous release:

* `src/Cake.AzureDevOps/Cake.AzureDevOps.csproj`: Cake references, target frameworks
  and Azure DevOps client dependencies.
* `nuspec/nuget/*.nuspec`: packaged frameworks and Frosting dependency requirements.
* Existing compatibility documentation and delivered compatibility changes for
  supported Azure DevOps Server/Services versions.

If project references, package specifications or compatibility claims disagree,
report the mismatch and ask for resolution. Do not silently repeat old requirements
or modify dependency versions as part of drafting notes.

Include factual summaries, verified issue/PR links, current attribution and a
final comparison link from the previous tag to the full release version, including
the beta suffix. The future tag need not exist yet.
Save UTF-8 notes in the session artifact directory, outside the repository.
Ask the user to confirm version, target and completed notes before writing a draft.

## Create or update

Immediately before writing, recheck releases, tags and the source SHA. For a beta,
fetch the remote branch again and repeat the beta-number eligibility check from
`create-beta-release`. If the source changed, repeat CI and note review. Never
overwrite a release which has become published.

For a **new stable draft**, use the existing Cake.Recipe/GitReleaseManager flow
from the local release branch. Use an authenticated token with release permissions,
do not print it, and restore any previous environment value after the command:

```powershell
$previousPat = $env:GITHUB_PAT
try {
    $token = gh auth token
    if ($LASTEXITCODE -ne 0 -or [string]::IsNullOrWhiteSpace($token)) {
        throw "Unable to obtain a GitHub token."
    }
    $env:GITHUB_PAT = $token
    .\build.ps1 --target=releasenotes
    if ($LASTEXITCODE -ne 0) { throw "Release draft generation failed." }
} finally {
    $env:GITHUB_PAT = $previousPat
    Remove-Variable token -ErrorAction SilentlyContinue
}
```

Verify the expected draft exists. If generation fails, report it; do not claim
completion or silently substitute generated GitHub notes. For an authorized
existing stable draft, skip generation. After verifying it is still a draft,
apply the reviewed template:

```powershell
gh release view X.Y.Z --repo cake-contrib/Cake.AzureDevOps --json tagName,isDraft,body
gh release edit X.Y.Z --repo cake-contrib/Cake.AzureDevOps --draft --prerelease=false --target master --title X.Y.Z --notes-file <release-notes-file>
```

For a **new beta draft**:

```powershell
gh release create X.Y.Z-beta.N --repo cake-contrib/Cake.AzureDevOps --draft --prerelease --latest=false --target release/X.Y.Z --title X.Y.Z-beta.N --notes-file <release-notes-file>
```

For an authorized existing beta draft, verify it is still a draft and use
`gh release edit` with the same options. Preserve the stable draft.
Always retain `--draft` and the beta's `--prerelease`; never use `--verify-tag`,
which would require a tag before manual publication. Stop on write errors.

## Verify

```powershell
gh release view <release-version> --repo cake-contrib/Cake.AzureDevOps --json name,tagName,isDraft,isPrerelease,targetCommitish,body,url
git ls-remote --tags upstream "refs/tags/<release-version>"
git status --porcelain
```

Check the full stored body, counts, attribution, requirements, section order and
links. No placeholders, replacement characters or unexpected control characters
may remain. Verify the draft/prerelease flags, target, absence of the remote tag
and unchanged working tree. Report mismatches; otherwise return the draft URL.
Publication and package publishing remain manual handoff steps.
