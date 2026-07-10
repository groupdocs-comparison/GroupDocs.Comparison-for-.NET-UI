# AGENTS.md — GroupDocs.Comparison UI for .NET

## What is this repo

This is the source repository for **GroupDocs.Comparison UI for .NET** — a set of NuGet packages that add a ready-made, browser-based document comparison UI to an ASP.NET Core application.

GroupDocs.Comparison UI is a rich, browser-based UI (an Angular SPA plus ASP.NET Core middleware) that works on top of GroupDocs.Comparison for .NET to compare 50+ document formats (Word, PDF, Excel, PowerPoint and more) and display the highlighted differences in a browser.

The heavy lifting (the actual document comparison) is done by the [GroupDocs.Comparison for .NET](https://www.nuget.org/packages/GroupDocs.Comparison) SDK, which this project wraps. This repo is the **UI layer**, and it is MIT-licensed.

## Install

Add the UI, a Self-Host API, a storage provider, and a cache provider to your ASP.NET Core project:

```powershell
dotnet add package GroupDocs.Comparison.UI
dotnet add package GroupDocs.Comparison.UI.SelfHost.Api
dotnet add package GroupDocs.Comparison.UI.Api.Local.Storage
dotnet add package GroupDocs.Comparison.UI.Api.Local.Cache
```

Package versions in this repo: `6.0.21` (see `build/dependencies.props`). The Self-Host API depends on `GroupDocs.Comparison` version `26.5`.

## Minimal working example

Full runnable `Program.cs` (top-level statements, from `samples/GroupDocs.Comparison.UI.Sample/Program.cs`):

```csharp
using GroupDocs.Comparison.UI.Core;
using GroupDocs.Comparison.UI.Extensions;

var builder = WebApplication.CreateBuilder(args);

builder.Services
   .AddGroupDocsComparisonUI(config =>
   {
       config.SetFilesDirectory("./Files");
   });

builder.Services
   .AddControllers()
   .AddGroupDocsComparisonSelfHostApi(config =>
   {
       // Optionally set a license (see "License setup" below):
       // config.SetLicensePath("c:\\licenses\\GroupDocs.Comparison.lic");
   })
   .AddLocalStorage("./Temp")
   .AddLocalCache("./Cache");

var app = builder.Build();

app
    .UseRouting()
    .UseEndpoints(endpoints =>
    {
        endpoints.MapGroupDocsComparisonUI(options =>
        {
            options.UIPath = "/comparison";
            options.APIEndpoint = "/comparison-api";
        });

        endpoints.MapGroupDocsComparisonApi(options =>
        {
            options.ApiPath = "/comparison-api";
        });
    });

await app.RunAsync();
```

After running, the UI is served at `/comparison` and its backing API at `/comparison-api`.

Key API surface (all from `GroupDocs.Comparison.UI.Core` / `GroupDocs.Comparison.UI.Extensions`):
- `AddGroupDocsComparisonUI(config => config.SetFilesDirectory(...))` — registers the SPA and points it at the folder holding files to compare.
- `AddGroupDocsComparisonSelfHostApi(...)` — registers the Self-Host API that performs comparison on the host.
- `AddLocalStorage(path)` — mandatory storage provider (reads/writes files).
- `AddLocalCache(path)` — optional cache provider for produced output.
- `MapGroupDocsComparisonUI(options)` / `MapGroupDocsComparisonApi(options)` — map the SPA and API endpoints.

## License setup

The UI packages are MIT-licensed, but the underlying GroupDocs.Comparison for .NET runs with [trial limitations](https://docs.groupdocs.com/comparison/net/licensing-and-evaluation-limitations/) until a license is set. Set the license on the Self-Host API:

```csharp
services
    .AddControllers()
    .AddGroupDocsComparisonSelfHostApi(config =>
    {
        config.SetLicensePath("./GroupDocs.Comparison.lic");
    });
```

You can also set the license path via the `GROUPDOCS_LIC_PATH` environment variable. Get a free 30-day temporary license: https://purchase.groupdocs.com/temporary-license/

## Common pitfalls

- **Create folders manually.** The app does **not** create the `Files` and `Temp` folders — create them before running, or requests fail.
- **Target framework:** this repo targets `net6.0` (see `build/dependencies.props`, `NetVersion`). The sample project also targets `net6.0`.
- **A storage provider is mandatory** (`AddLocalStorage(...)`). The cache provider is optional but recommended.
- **Linux dependencies:** the Self-Host API needs native packages on Linux (e.g. `libgdiplus`, `libx11-dev`, `ttf-mscorefonts-installer`, `libc6-dev`) — see the README "Linux dependencies" section for the full list and install commands.
- **License still required for full output.** Even though the UI is MIT, unlicensed comparison output has trial watermarks / limits.

## Do NOT confuse

- **This repo = the UI layer** (`GroupDocs.Comparison.UI.*` packages) that embeds a browser SPA into your ASP.NET Core app.
- **GroupDocs.Comparison for .NET** is the underlying **SDK** (`GroupDocs.Comparison` NuGet package) that does the comparison in code — a separate repository: https://github.com/groupdocs-comparison/GroupDocs.Comparison-for-.NET
- **GroupDocs.Comparison Cloud** is a separate REST API product with different SDK packages — not used here.
- **MCP server** for document comparison is a separate project: https://github.com/groupdocs-comparison/GroupDocs.Comparison.Mcp

## Links

- Documentation: https://docs.groupdocs.com/comparison/net/
- API reference: https://reference.groupdocs.com/comparison/net/
- Supported formats: https://docs.groupdocs.com/comparison/net/supported-document-formats/
- Releases: https://releases.groupdocs.com/comparison/net/
- Underlying SDK NuGet package: https://www.nuget.org/packages/GroupDocs.Comparison
- UI NuGet package: https://www.nuget.org/packages/GroupDocs.Comparison.UI
- Angular SPA package: https://www.npmjs.com/package/@groupdocs.examples.angular/comparison
- Free support forum: https://forum.groupdocs.com/c/comparison/12
- Temporary license: https://purchase.groupdocs.com/temporary-license/

## Repo map

- `src/` — the UI packages:
  - `GroupDocs.Comparison.UI/` — the SPA / UI middleware.
  - `GroupDocs.Comparison.UI.Core/` — core abstractions and configuration types.
  - `GroupDocs.Comparison.UI.Api/` — API abstractions.
  - `GroupDocs.Comparison.UI.SelfHost.Api/` — Self-Host API (uses `GroupDocs.Comparison` to render documents on the host).
  - `GroupDocs.Comparison.UI.Api.Local.Storage/` — local file storage provider.
  - `GroupDocs.Comparison.UI.Api.Local.Cache/` — local cache provider.
- `samples/GroupDocs.Comparison.UI.Sample/` — runnable ASP.NET Core sample app.
- `TestWeb/` — test web project.
- `build/` — build scripts and `dependencies.props` (central package/version definitions).
- `doc/` — documentation assets (images).
- `assets/` — project assets.
