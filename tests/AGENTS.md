# Integration tests

Follow [the shared instructions](../AGENTS.md).

## Layout

- `script-runner/<TFM>` contains integration tests using the `Cake.AzureDevOps`
  package with the Cake .NET Tool.
- `frosting/<TFM>` contains integration tests using the
  `Cake.Frosting.AzureDevOps` package with Cake Frosting.
- Tests exist for `net8.0`, `net9.0` and `net10.0`. Keep the tasks of all
  runner variants and target frameworks in sync when adding or changing tests.
- `Verify-Packages.ps1` checks that the script-runner package contains all
  required runtime dependencies.

## Running tests

Integration tests and package verification consume the locally built packages
from `BuildArtifacts/Packages/NuGet`. Create them from the repository root first
with the `Create-NuGet-Packages` target (or a full build). Other targets such as
`Test` clean this directory.

Verify the package contents with PowerShell:

```powershell
.\tests\Verify-Packages.ps1
```

Run an integration test from its directory:

```powershell
Push-Location tests\frosting\net10.0
.\build.ps1 --verbosity=diagnostic
Pop-Location
```

```bash
cd tests/script-runner/net10.0
./build.sh --verbosity=diagnostic
```

The integration tests read the current build using the Azure Pipelines OAuth
token (`SYSTEM_ACCESSTOKEN`) and therefore only pass inside Azure Pipelines.
Locally they compile and then fail in the first task with `Failed to read the
SYSTEM_ACCESSTOKEN environment variable`; this is expected. Their full
execution is validated by CI.

## Troubleshooting

- Missing packages: create the local packages first.
- Outdated package used: remove the cached `cake.azuredevops` and
  `cake.frosting.azuredevops` entries from the NuGet global packages folder and
  rebuild the packages.
