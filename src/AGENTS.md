# Addin source code and unit tests

Follow [the shared instructions](../AGENTS.md).

## Structure

- `Cake.AzureDevOps.sln` contains the addin (`Cake.AzureDevOps`) and its unit
  tests (`Cake.AzureDevOps.Tests`). Both target `net8.0`, `net9.0` and
  `net10.0`.
- Aliases are defined in the partial `AzureDevOpsAliases` class, split by area
  into `AzureDevOpsAliases.*.cs` files.
- Functionality is organized by Azure DevOps service: `Authentication`,
  `Boards`, `Pipelines` and `Repos`. Keep namespaces aligned with folders.
- Azure DevOps clients are created through factory interfaces such as
  `IGitClientFactory` and `IBuildClientFactory` so they can be replaced in tests.

## Conventions

- Code style is enforced by StyleCop and .NET analyzers (see `.editorconfig`,
  `Cake.AzureDevOps.ruleset` and `Cake.AzureDevOps.Tests.ruleset`). Builds must
  not introduce new warnings.
- Place `using` directives inside the namespace and qualify instance members
  with `this.`.
- Document all public types and members with XML documentation comments.
  Aliases should include an `<example>` showing usage.
- Mark aliases with `[CakeMethodAlias]`, `[CakeAliasCategory]` and the required
  `[CakeNamespaceImport]` attributes.
- Validate arguments with the helpers in `ArgumentChecks.cs`, for example
  `settings.NotNull(nameof(settings))`.
- When adding a new namespace for public types, also add it to
  `nuspec/nuget/Cake.Frosting.AzureDevOps.targets`.

## Unit tests

- Tests use xUnit, Shouldly and Moq. Follow the existing nested-class layout
  (`<Type>Tests` containing `The<Member>` classes) and the
  `// Given`, `// When`, `// Then` structure.
- Use the fixtures (for example `PullRequestFixture` and `BuildFixture`) and the
  fake client factories in `Fakes` instead of calling Azure DevOps.
- Use the assertion helpers in `ExceptionAssertExtensions.cs` for exceptions.
- Tests run sequentially because some rely on environment variables.
- Run tests with the `Test` build target from the repository root. For a quick
  inner loop, `dotnet test src/Cake.AzureDevOps.sln` can be used.
