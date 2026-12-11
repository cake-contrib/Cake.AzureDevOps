---
name: update-release-notes-link
description: Update the GitHub release notes URL in both Cake.AzureDevOps NuGet specifications. Use during release preparation or when asked to update package release notes links.
---

# Update release notes links

Require a stable release version `X.Y.Z`. Infer it only from an exact
`release/X.Y.Z` branch name; otherwise ask.

Update the `<releaseNotes>` element in both specifications:

* [Cake.AzureDevOps.nuspec](../../../nuspec/nuget/Cake.AzureDevOps.nuspec)
* [Cake.Frosting.AzureDevOps.nuspec](../../../nuspec/nuget/Cake.Frosting.AzureDevOps.nuspec)

The value in each must be:

```text
https://github.com/cake-contrib/Cake.AzureDevOps/releases/tag/X.Y.Z
```

Inspect all `nuspec/nuget/*.nuspec` files so that newly added packages are not
missed. Require exactly one release notes element per specification; report
unexpected or missing elements instead of silently skipping files.
Preserve encoding, byte order marks and line endings. Change only the URL's
version, not package versions, dependency versions or other metadata.

Verify every specification contains exactly the requested URL and inspect
`git diff` to ensure only release notes lines changed. If already correct,
report that no change is needed.

When called by [start-release](../start-release/SKILL.md), let that skill commit
the change separately as `Update release notes link`. Do not commit unrelated
changes or create a pull request unless requested.
