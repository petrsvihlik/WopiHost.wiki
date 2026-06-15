# CheckFileInfo, CheckContainerInfo, CheckFolderInfo & CheckEcosystem customization

`IWopiHostExtensions` is the single host-customization seam for the WOPI response shapes. The shipped [`WopiHostExtensions`](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Abstractions/WopiHostExtensions.cs) base class is pass-through — subclass it, override only the hooks you care about, and register your subclass with DI. The default builders (`DefaultCheckFileInfoBuilder` / `DefaultCheckContainerInfoBuilder` / `DefaultCheckFolderInfoBuilder` in `WopiHost.Core`) call your hook as the last step before serializing the response, so the populated metadata, capability flags, and per-user permissions are all already in `context.CheckFileInfo` (etc.) when your code runs.

## Hooks

| Hook | Fires | Use |
|---|---|---|
| `OnCheckFileInfoAsync(WopiCheckFileInfoContext, …)` | Every `CheckFileInfo` response build | Append custom properties, set `FileUrl` (see [Setting `FileUrl`](#setting-fileurl)), override capability flags. |
| `OnCheckContainerInfoAsync(WopiCheckContainerInfoContext, …)` | Every `CheckContainerInfo` response build | Same shape as above, for containers. |
| `OnCheckFolderInfoAsync(WopiCheckFolderInfoContext, …)` | OneNote-for-the-web `CheckFolderInfo` build | Same shape, for folders. |
| `OnCheckEcosystemAsync(WopiCheckEcosystemContext, …)` | `CheckEcosystem` response build | Override capability flags reported to the WOPI client. **Spec note:** `SupportsContainers` should mirror whatever you return from `OnCheckFileInfoAsync`. |
| `OnPutFileAsync(WopiPutFileContext, …)` | After a successful `PutFile` write | Audit, last-touch telemetry. `context.Editors` carries the user ids parsed from `X-WOPI-Editors`. |
| `OnPutRelativeFileAsync(WopiPutRelativeFileContext, …)` | After a successful `PutRelativeFile` write | Conversion-context flagging (`context.IsFileConversion` from `X-WOPI-FileConversion`), declared-size telemetry (`context.DeclaredSize` from `X-WOPI-Size`). |
| `OnAddActivitiesAsync(WopiAddActivitiesContext, …)` | When a WOPI client POSTs activities (comments / mentions) via `AddActivities` | Send notifications, surface an activity feed, prompt to share with a mentioned user. The core decides each activity's protocol response status; this hook is the side-effect seam. |

## Pattern

```csharp
public class MyHostExtensions(IAuditLog audit, ITelemetry telemetry) : WopiHostExtensions
{
    public override Task<WopiCheckFileInfo> OnCheckFileInfoAsync(WopiCheckFileInfoContext ctx, CancellationToken ct = default)
    {
        // The default builder has already populated metadata + flags. Adjust the
        // already-built response and return it.
        ctx.CheckFileInfo.IsAnonymousUser = false;
        return Task.FromResult(ctx.CheckFileInfo);
    }

    public override Task<WopiCheckEcosystem> OnCheckEcosystemAsync(WopiCheckEcosystemContext ctx, CancellationToken ct = default)
    {
        // Spec: SupportsContainers should match the value returned from CheckFileInfo.
        ctx.CheckEcosystem.SupportsContainers = false;
        return Task.FromResult(ctx.CheckEcosystem);
    }

    public override async Task OnPutFileAsync(WopiPutFileContext ctx, CancellationToken ct = default)
    {
        // ctx.Editors comes from X-WOPI-Editors — a comma-delimited list of UserId
        // values for users who contributed changes in this PutFile request.
        await audit.RecordEditAsync(ctx.File, ctx.Editors, ctx.User, ct);
    }

    public override Task OnPutRelativeFileAsync(WopiPutRelativeFileContext ctx, CancellationToken ct = default)
    {
        // ctx.IsFileConversion reflects X-WOPI-FileConversion (presence only).
        // ctx.DeclaredSize reflects X-WOPI-Size.
        if (ctx.IsFileConversion) telemetry.Conversion(ctx.NewFile);
        return Task.CompletedTask;
    }
}

// Register BEFORE or AFTER AddWopi() — the default registers with TryAddSingleton, so a
// custom registration wins regardless of order.
services.AddSingleton<IWopiHostExtensions, MyHostExtensions>();
services.AddWopi(o => { o.ClientUrl = new Uri("https://oos.example.com"); });
```

**Throwing inside any hook turns the response into a 500.** For best-effort bookkeeping (audit log, last-edit telemetry), swallow exceptions inside the override yourself.

## Setting `FileUrl`

`FileUrl` is an **optional** `CheckFileInfo` property: a URL the WOPI client may fetch to get the file's bytes instead of issuing a standard `GetFile` request. WopiHost leaves it unset by default, and clients fall back to the proof-signed `GetFile` endpoint — so you only need this when you have a genuinely separate download channel (a CDN, a pre-signed blob URL, a host-mapped route).

The constraint that makes this subtle: **per the [WOPI proof-keys spec](https://learn.microsoft.com/microsoft-365/cloud-storage-partner-program/online/scenarios/proofkeys), clients fetch `FileUrl` _without_ proof headers.** The URL you advertise is "used exactly as provided by the host," so it must point at a location that does **not** require proof validation. Pointing `FileUrl` back at WopiHost's own `/wopi/files/{id}/contents` endpoint does not work — that route is proof-gated, the unsigned fetch is rejected with HTTP 500, and proof-respecting clients (e.g. ONLYOFFICE, which prefers `FileUrl` over `GetFile`) show "Download failed". This was the root cause of [#545](https://github.com/petrsvihlik/WopiHost/issues/545).

So serve `FileUrl` from a route **outside** the `/wopi` surface. In an ASP.NET Core host, `LinkGenerator` builds the URL from such a named route:

```csharp
// Composition root: an unsigned, token-checked download route OUTSIDE /wopi.
// app.MapGet("/download/{id}", DownloadHandler).WithName("FileDownload");
public sealed class FileUrlExtensions(IHttpContextAccessor httpContextAccessor) : WopiHostExtensions
{
    public override Task<WopiCheckFileInfo> OnCheckFileInfoAsync(
        WopiCheckFileInfoContext context, CancellationToken cancellationToken = default)
    {
        var httpContext = httpContextAccessor.HttpContext!;
        var links = httpContext.RequestServices.GetRequiredService<LinkGenerator>();
        var url = links.GetUriByName(httpContext, "FileDownload", new
        {
            id = context.File.Identifier,
            access_token = httpContext.Request.GetAccessToken(),
        });
        context.CheckFileInfo.FileUrl = url is null ? null : new Uri(url);
        return Task.FromResult(context.CheckFileInfo);
    }
}
```

This snippet is mirrored by a compiled, asserted test ([`DefaultCheckInfoBuilderTests.FileUrlExtensions`](https://github.com/petrsvihlik/WopiHost/blob/master/test/WopiHost.Core.Tests/Infrastructure/DefaultCheckInfoBuilderTests.cs)), so it can't silently drift out of sync with the API — check there if it ever stops compiling against a newer release.

## Deeper customization: replacing the builder

The hooks above are the last step of the default builders' response build. If you need scoped services that don't fit the `Context` shape, or you want to replace the whole response generation (skip the defaults entirely, generate from your own source of truth), register a custom builder:

- [`ICheckFileInfoBuilder`](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Abstractions/ICheckFileInfoBuilder.cs)
- [`ICheckContainerInfoBuilder`](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Abstractions/ICheckContainerInfoBuilder.cs)
- [`ICheckFolderInfoBuilder`](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Abstractions/ICheckFolderInfoBuilder.cs)

The defaults shipped in `WopiHost.Core` fire the matching `IWopiHostExtensions` hook before returning; custom builders own that responsibility themselves.

```csharp
services.Replace(ServiceDescriptor.Scoped<ICheckFileInfoBuilder, MyCheckFileInfoBuilder>());
```

## See also

- [Extending WopiHost](Extending-WopiHost) — interfaces and the rest of the customization surface.
- [`IWopiHostExtensions` source](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Abstractions/IWopiHostExtensions.cs) — full hook list with XML docs.
- [`WopiHost.Core` security](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Core/README.md#security) — token-level claims that drive `UserCan*` flags.
