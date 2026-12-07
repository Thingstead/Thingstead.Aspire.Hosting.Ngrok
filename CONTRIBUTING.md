CONTRIBUTING
============

This repository includes guidelines for consuming the package, local testing, and the automated release pipeline.

Consuming the package and managing a local PAT
---------------------------------------------

The release workflow publishes new versions of `Thingstead.Aspire.Hosting.Ngrok` to Thingstead’s GitHub Packages NuGet feed. For versions published before the transfer, keep the original feed in your existing configuration or use the package attached to the corresponding [GitHub release](https://github.com/Thingstead/Thingstead.Aspire.Hosting.Ngrok/releases).

1. Copy [NuGet.config.template](NuGet.config.template) into the consuming project as `NuGet.config`, or merge its source and package mapping into your existing configuration.
2. Configure credentials for the `github` source locally or through CI secrets. For a local restore, use a GitHub username and a classic personal access token with `read:packages`.
3. Once the version you need is available on the configured feed, set `PACKAGE_VERSION` to that version, then run:

```bash
dotnet add package Thingstead.Aspire.Hosting.Ngrok --version "$PACKAGE_VERSION"
dotnet restore
```

Semantic versioning and automated releases
-----------------------------------------

The GitHub Actions workflow in this repo applies semantic versioning automatically when publishing packages. It uses Conventional Commits to select the next version:

- Breaking changes (commit body contains `BREAKING CHANGE` or a `!` in the header) → major bump
- `feat(...)` or `feat:` commit headers → minor bump
- Everything else → patch bump

If there are no prior `vMAJOR.MINOR.PATCH` tags, the workflow starts at `0.1.0`.

The workflow will create the tag, pack the project, publish to GitHub Packages, and create a GitHub Release with the `.nupkg` attached.

If you want to influence releases locally, follow Conventional Commits when creating PRs/commits. For dry runs, use the Actions UI input `dry_run=true` to preview the computed version and changelog.

Developer notes
---------------

- Run the unit tests locally with:

```bash
dotnet test Thingstead.Aspire.Hosting.Ngrok.Tests
```

- Make sure to update unit tests or API documentation when changing public APIs (this repository contains unit tests that assert the public API behavior).

- When opening a PR, include a short summary and reference any breaking changes explicitly using `BREAKING CHANGE` in the commit body (or `!` in the header) so the release tooling will pick up the proper version bump.

Resources
---------

- [semantic-release (npm)](https://www.npmjs.com/package/semantic-release)
- [Conventional Commits](https://www.conventionalcommits.org/)
  