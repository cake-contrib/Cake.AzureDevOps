# NuGet packaging

Follow [the shared instructions](../AGENTS.md).

- Package specifications live under `nuget`. `Cake.AzureDevOps.nuspec` is used
  for Cake .NET Tool and script runners, `Cake.Frosting.AzureDevOps.nuspec` for
  Cake Frosting. Keep both packages consistent.
- `Cake.Frosting.AzureDevOps.targets` adds global usings for all public
  namespaces of the addin. Update it when public namespaces are added or removed.
- Third-party licenses of bundled dependencies are listed in
  `3rdPartyLicense.txt`. Update it when bundled dependencies change.
- Use the `update-release-notes-link` skill to update release notes links when
  preparing a release.
- After changing package contents, create the packages and run
  `tests/Verify-Packages.ps1`.
