# Cake.AzureDevOps

This repository contains a Cake addin for working with Azure DevOps (Azure
Repos pull requests, Azure Pipelines builds and Azure Boards work items). It is
published as two NuGet packages: `Cake.AzureDevOps` for Cake .NET Tool and
script runners, and `Cake.Frosting.AzureDevOps` for Cake Frosting.

## Instruction layout

This file is the shared entry point for coding agents. Read it first, then read
the nested `AGENTS.md` files relevant to the files you inspect or change. Nested
instructions supplement this file within their directory.

- [src/AGENTS.md](src/AGENTS.md): addin source code and unit tests.
- [tests/AGENTS.md](tests/AGENTS.md): integration tests and package verification.
- [nuspec/AGENTS.md](nuspec/AGENTS.md): NuGet package specifications.

Reusable task workflows live in [.agents/skills](.agents/skills), with one
`SKILL.md` per skill. Use the matching skill to start or finish a release or to
update the NuGet release notes links.

Keep shared instructions in `AGENTS.md` files and only Copilot-specific behavior
in [.github/copilot-instructions.md](.github/copilot-instructions.md).

## Build commands

Run build commands from the repository root:

- Linux/macOS or Git Bash: `./build.sh --target=<TARGET>`.
- Windows PowerShell: `.\build.ps1 --target=<TARGET>`.
- Add `--verbosity=diagnostic` for detailed build output.
- Restore missing build tools with `dotnet tool restore`.

The build uses Cake.Recipe ([recipe.cake](recipe.cake)), the Cake .NET Tool
([.config/dotnet-tools.json](.config/dotnet-tools.json)) and GitVersion.
[global.json](global.json) pins the .NET 10 SDK. GitVersion additionally needs
the .NET 5 runtime, and the unit tests run on .NET 8, 9 and 10, so those
runtimes must be installed as well. On Linux and macOS Cake.Recipe also
requires Mono.

| Operation | Target | Typical duration |
| --- | --- | --- |
| Build | `DotNetCore-Build` | 1 min |
| Unit tests | `Test` | 1 min |
| NuGet packages | `Create-NuGet-Packages` | 1 min |
| Full build | default (no target) | 5 min |

Do not cancel builds or tests merely because they take longer than expected;
allow at least 15 minutes for the full build.

Build outputs, test results and packages are written to `BuildArtifacts`, which
is cleaned at the start of each build. The full build can modify
`src/Cake.AzureDevOps.sln.DotSettings`; do not commit such unrelated changes.

## Development and validation

- Follow the [Cake addin best practices](https://cakebuild.net/docs/extending/addins/best-practices).
- Preserve the existing structure, naming, coding style and public API. Treat
  changes to public types and aliases as breaking changes for users.
- Add or update unit tests for new or changed behavior.
- Update the usage documentation in `docs/input/docs/usage` when aliases or
  their usage change. API reference documentation is generated from XML
  documentation comments.
- For code changes, run the unit tests and package creation and ensure no
  analyzer warnings or errors remain before committing.
- For documentation-only or agent-instruction changes, check Markdown and links;
  no .NET build is needed.
- Report failed or unavailable validation explicitly; do not hide failures.

## CI

- [azure-pipelines.yml](azure-pipelines.yml) builds and tests on Windows, macOS
  and Ubuntu, verifies the packages and runs the integration tests.
- [.appveyor.yml](.appveyor.yml) builds on Windows and publishes packages and
  releases.
- [.github/workflows/copilot-setup-steps.yml](.github/workflows/copilot-setup-steps.yml)
  prepares the environment for the Copilot cloud agent.

When changing the .NET SDKs or runtimes, keep `global.json`, the CI
configurations, the Copilot setup steps and the build status table in
[README.md](README.md) in sync.

## Pull requests

- The repository uses Git Flow. Development happens on `develop`; do not
  target `master` unless explicitly asked.
- Verify the target repository before creating a PR. Do not assume `origin` is
  the canonical repository; it may be a fork. Normally target
  `cake-contrib/Cake.AzureDevOps` on `develop`, for example
  `gh pr create --repo cake-contrib/Cake.AzureDevOps --base develop --head <fork-owner>:<branch-name>`.
- Use a Markdown body file when creating or updating PR descriptions with the
  CLI, and verify that the stored body is formatted correctly.
- After creating a pull request, check the CI status and review comments.
  Address valid findings and reply to review comments explaining fixes or
  disagreements.

## Troubleshooting

- Missing tools: run `dotnet tool restore`.
- GitVersion fails with `invalid data in index - calculated checksum does not
  match expected`: the Git index was written with `index.skipHash` (enabled by
  `feature.manyFiles`), which GitVersion cannot read. Rewrite the index with
  `git -c index.skipHash=false update-index --force-write-index`.
