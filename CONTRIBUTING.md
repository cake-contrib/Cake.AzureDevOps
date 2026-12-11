# Contribution Guidelines

This repository uses [GitFlow] with default configuration.
Development is happening on `develop` branch.

To contribute:

* Fork this repository.
* Create a feature branch from `develop`.
* Implement your changes.
* Push your feature branch.
* Create a pull request.

## Build

To build this package we are using Cake.

On Windows PowerShell run:

```powershell
./build
```

On OSX/Linux run:

```bash
./build.sh
```

## Release

See [Cake.Recipe documentation] how to create a new release of this addin.

Agent-assisted releases use the skills in [.agents/skills](.agents/skills):

* [Start a release](.agents/skills/start-release/SKILL.md): branch from `develop`,
  prepare the GitHub release draft and update both NuGet release notes links.
* [Create a beta](.agents/skills/create-beta-release/SKILL.md): prepare a prerelease
  draft from an existing release branch without merging it.
* [Finish a release](.agents/skills/finish-release/SKILL.md): verify CI and release
  notes, merge into `master`, then merge `master` into `develop`.

The shared [release draft](.agents/skills/create-github-release-draft/SKILL.md) and
[release notes link](.agents/skills/update-release-notes-link/SKILL.md) skills can
also be used independently.

Release operations target the canonical `cake-contrib/Cake.AzureDevOps` repository,
not a fork. Publishing the GitHub release is a manual step: it creates the tag
used by the package-publishing build. The skills only create drafts and never
publish releases or create tags.

[GitFlow]: (http://nvie.com/posts/a-successful-git-branching-model/)
[Cake.Recipe documentation]: https://cake-contrib.github.io/Cake.Recipe/docs/usage/creating-release