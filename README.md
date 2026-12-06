# Thingstead.Aspire.Hosting.Ngrok

Helpers to integrate ngrok with Aspire hosting.

## Overview

This project produces a NuGet package and publishes it to GitHub Packages via GitHub Actions. The workflow automatically applies semantic versioning and creates GitHub Releases with release notes.

## Consuming

The release workflow publishes new versions of `Thingstead.Aspire.Hosting.Ngrok` to Thingstead’s GitHub Packages NuGet feed. For versions published before the transfer, keep the original feed in your existing configuration or use the package attached to the corresponding [GitHub release](https://github.com/Thingstead/Thingstead.Aspire.Hosting.Ngrok/releases).

1. Copy [NuGet.config.template](NuGet.config.template) into the consuming project as `NuGet.config`, or merge its source and package mapping into your existing configuration.
2. Configure credentials for the `github` source locally or through CI secrets. For a local restore, use a GitHub username and a classic personal access token with `read:packages`.
3. Once the version you need is available on the configured feed, set `PACKAGE_VERSION` to that version, then run:

```bash
dotnet add package Thingstead.Aspire.Hosting.Ngrok --version "$PACKAGE_VERSION"
dotnet restore
```

## Usage

Add an ngrok resource to your Aspire distributed application. Typical flow:

- Create a secret parameter to hold the ngrok auth token
- Bind `NgrokOptions` from configuration (or construct manually)
- Add the resource with `AddNgrok(...)` and configure container environment variables
- Wait for the resource to publish a public Url by awaiting the resource's `Uri` task

Example:

```csharp
var ngrokAuthParam = builder.AddParameter("NgrokAuthToken", secret: true);
// Create options from IConfiguration/environment by binding to the NgrokOptions POCO
var ngrokOptions = builder.Configuration.GetSection("Ngrok").Get<NgrokOptions>() ?? new NgrokOptions();

var ngrokBuilder = builder.AddNgrok("ngrok", ngrokOptions, authToken: ngrokAuthParam);
```

Notes:

- `AddNgrok` requires the auth token parameter (the return value from `builder.AddParameter`) and an `NgrokOptions` instance which controls how the container is configured (target port/hostname, mode, domain/hostname reservation, etc.).
- If you provide a reserved domain/hostname via `NgrokOptions.Domain` (or set `Hostname` directly), `AddNgrok` will populate the resource's published Uri immediately from that hostname.
- For the free/http plan without a reserved hostname, the host-side harness will poll the ngrok inspection API and the resource's published Uri will be populated once a tunnel `public_url` is discovered.
- The auth token parameter you pass is wired into the container environment by `AddNgrok` (it sets `NGROK_AUTHTOKEN` internally) so consumers generally do not need to set it manually.

> [!NOTE]
> The resource will set the configured ngrok auth token into the container environment. Provide the token via a secret `ParameterResource` created with `AddParameter(..., secret: true)`.

> [!NOTE]
> The resource exposes a Task-based `Uri` property (named `Uri`) which completes when the host-side probing logic discovers a tunnel public URL via the ngrok inspection API.

> [!NOTE]
> Consider pinning the container image tag in your consuming project for reproducible runs.

## Contributing

See `CONTRIBUTING.md` for contribution guidelines, testing instructions, and release details.
