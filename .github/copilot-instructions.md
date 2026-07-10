# GitHub Copilot instructions — GroupDocs.Comparison UI for .NET

This repository is the source for **GroupDocs.Comparison UI for .NET** — MIT-licensed NuGet packages that add a browser-based document comparison UI to an ASP.NET Core app.

GroupDocs.Comparison UI is a rich, browser-based UI (an Angular SPA plus ASP.NET Core middleware) that works on top of GroupDocs.Comparison for .NET to compare 50+ document formats (Word, PDF, Excel, PowerPoint and more) and display the highlighted differences in a browser.

## Install

```powershell
dotnet add package GroupDocs.Comparison.UI
dotnet add package GroupDocs.Comparison.UI.SelfHost.Api
dotnet add package GroupDocs.Comparison.UI.Api.Local.Storage
dotnet add package GroupDocs.Comparison.UI.Api.Local.Cache
```

Package versions in this repo: `6.0.21`. The Self-Host API depends on `GroupDocs.Comparison` version `26.5`.

## Minimal working example

`Program.cs` (from `samples/GroupDocs.Comparison.UI.Sample/Program.cs`):

```csharp
using GroupDocs.Comparison.UI.Core;
using GroupDocs.Comparison.UI.Extensions;

var builder = WebApplication.CreateBuilder(args);

builder.Services
   .AddGroupDocsComparisonUI(config => config.SetFilesDirectory("./Files"));

builder.Services
   .AddControllers()
   .AddGroupDocsComparisonSelfHostApi()
   .AddLocalStorage("./Temp")
   .AddLocalCache("./Cache");

var app = builder.Build();

app.UseRouting()
   .UseEndpoints(endpoints =>
   {
       endpoints.MapGroupDocsComparisonUI(options =>
       {
           options.UIPath = "/comparison";
           options.APIEndpoint = "/comparison-api";
       });
       endpoints.MapGroupDocsComparisonApi(options => options.ApiPath = "/comparison-api");
   });

await app.RunAsync();
```

The UI is served at `/comparison`, its API at `/comparison-api`.

Set a license on the Self-Host API to skip trial limitations:

```csharp
.AddGroupDocsComparisonSelfHostApi(config => config.SetLicensePath("./GroupDocs.Comparison.lic"))
```

(or via the `GROUPDOCS_LIC_PATH` environment variable). Free temporary license: https://purchase.groupdocs.com/temporary-license/

## Common pitfalls

- **Create the `Files` and `Temp` folders manually** — the app does not create them.
- A storage provider (`AddLocalStorage`) is **mandatory**; the cache provider is optional.
- Targets `net6.0`.
- Self-Host API on Linux needs native packages (`libgdiplus`, `libx11-dev`, `ttf-mscorefonts-installer`, `libc6-dev`, …) — see README.

## UI layer, not the SDK / Cloud / MCP

- This repo is the **UI layer** (`GroupDocs.Comparison.UI.*` packages) — it embeds a browser SPA into an ASP.NET Core app.
- **GroupDocs.Comparison for .NET** is the underlying **SDK** (`GroupDocs.Comparison` package) that does the comparison in code: https://github.com/groupdocs-comparison/GroupDocs.Comparison-for-.NET
- **GroupDocs.Comparison Cloud** is a separate REST API product — not used here.
- **MCP server** is a separate project: https://github.com/groupdocs-comparison/GroupDocs.Comparison.Mcp

## Links

- Docs: https://docs.groupdocs.com/comparison/net/
- API reference: https://reference.groupdocs.com/comparison/net/
- Supported formats: https://docs.groupdocs.com/comparison/net/supported-document-formats/
