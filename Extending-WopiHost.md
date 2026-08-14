# Extending WopiHost

WopiHost is designed with extensibility in mind. Each NuGet package provides specific interfaces and implementations that you can extend or replace.

## Core extension points

### Storage
- **[WopiHost.Abstractions](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Abstractions/README.md)** — interfaces for storage, security, and locking.
- **[WopiHost.FileSystemProvider](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.FileSystemProvider/README.md)** — file-system-backed reference implementation, with examples for cloud storage, database integration, and document-management systems.
- **[WopiHost.AzureStorageProvider](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.AzureStorageProvider/README.md)** — Azure Blob Storage implementation.

### Locking
- **[WopiHost.MemoryLockProvider](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.MemoryLockProvider/README.md)** — in-memory lock store for single-instance deployments.
- **[WopiHost.AzureLockProvider](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.AzureLockProvider/README.md)** — distributed lock store using Azure Blob leases (strongest cross-instance exclusion).
- **[WopiHost.RedisLockProvider](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.RedisLockProvider/README.md)** — best-effort single-Redis lock store with compare-and-swap via server-side conditional commands (`SET IFEQ`/`DELIFEQ`, requires Redis 8.4+). Fits hosts that already run Redis for session/cache state.
- **`IWopiLockProvider`** in `WopiHost.Abstractions` — implement your own (etcd, database, …).

### Core
- **[WopiHost.Core](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Core/README.md)** — Minimal-API endpoints, endpoint filters, and security handlers.
- **[WopiHost.Discovery](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Discovery/README.md)** — WOPI client capability discovery.
- **[WopiHost.Url](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Url/README.md)** — URL generation and template resolution.

## Minimal host

A minimal host that serves WOPI from the file system + an in-memory lock store. Reference the provider packages you want and call their typed registration extensions — no reflection, no assembly-name strings:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddWopi(o =>
{
    o.ClientUrl = new Uri(builder.Configuration["Wopi:ClientUrl"]!);
});

builder.Services.AddFileSystemStorageProvider(builder.Configuration);
builder.Services.AddMemoryLockProvider();

// Pin the access-token signing key in production.
builder.Services.ConfigureWopiSecurity(o =>
{
    o.SigningKey = Convert.FromBase64String(builder.Configuration["Wopi:Security:SigningKey"]!);
});

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapWopiEndpoints();
app.Run();
```

> **Migrating from earlier versions (≤ 8.x).** `WopiHost.Core` used MVC controllers and `services.AddControllers().AddApplicationPart(...)`, so consumers wired the surface up with `app.MapControllers()`. The 9.x line moves to Minimal APIs — drop `app.MapControllers()` and call `app.MapWopiEndpoints()` instead. `services.AddWopi()` no longer pulls in `AddControllers`; if your host still needs MVC for its own controllers, register it explicitly.

The bundled extensions:

| Provider package | Extension |
|---|---|
| `WopiHost.FileSystemProvider` | `services.AddFileSystemStorageProvider(IConfiguration)` |
| `WopiHost.AzureStorageProvider` | `services.AddAzureStorageProvider(IConfiguration)` |
| `WopiHost.MemoryLockProvider` | `services.AddMemoryLockProvider()` |
| `WopiHost.AzureLockProvider` | `services.AddAzureLockProvider(IConfiguration)` |
| `WopiHost.RedisLockProvider` | `services.AddRedisLockProvider(IConfiguration)` |

For a complete runnable host, see [`sample/WopiHost`](https://github.com/petrsvihlik/WopiHost/blob/master/sample/WopiHost/Program.cs); for OIDC sign-in, [`sample/WopiHost.Web.Oidc`](https://github.com/petrsvihlik/WopiHost/blob/master/sample/WopiHost.Web.Oidc/README.md). The sample retains a small `Sample:StorageProvider` / `Sample:LockProvider` discriminator (see [Configuration](Configuration#sample-local-discriminators-samplewopihost-only)) so the Aspire AppHost can flip providers at runtime — real hosts don't need that.

## Custom storage provider

Implement `IWopiStorageProvider` (read) and optionally `IWopiWritableStorageProvider` (mutate) to put any backend behind WOPI. The two interfaces are split — read-only stores can implement just the first; the writable surface adds `CreateWopiChildFile` / `CreateWopiChildContainer`, `DeleteWopiFile` / `DeleteWopiContainer`, `RenameWopiFile` / `RenameWopiContainer`, and name-validation helpers:

```csharp
public class MyStorageProvider : IWopiStorageProvider, IWopiWritableStorageProvider
{
    // See the WopiHost.Abstractions README for the full interface and a worked example.
}

public static class MyStorageProviderServiceCollectionExtensions
{
    public static IServiceCollection AddMyStorageProvider(this IServiceCollection services, IConfiguration cfg)
    {
        // Bind options, register dependencies, then register the provider as both
        // IWopiStorageProvider and IWopiWritableStorageProvider.
        services.AddSingleton<MyStorageProvider>();
        services.AddSingleton<IWopiStorageProvider>(sp => sp.GetRequiredService<MyStorageProvider>());
        services.AddSingleton<IWopiWritableStorageProvider>(sp => sp.GetRequiredService<MyStorageProvider>());
        return services;
    }
}
```

Then consumers reference your package and call `services.AddMyStorageProvider(builder.Configuration)`. No reflection, no string discriminator. See the [`WopiHost.Abstractions`](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Abstractions/README.md) README for the complete shape and the [`WopiHost.FileSystemProvider`](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.FileSystemProvider/README.md) source for a working reference.

## Custom lock provider

```csharp
public class MyLockProvider : IWopiLockProvider
{
    public Task<WopiLockInfo?> GetLockAsync(string fileId, CancellationToken ct = default) { /* ... */ }
    public Task<WopiLockInfo?> AddLockAsync(string fileId, string lockId, CancellationToken ct = default) { /* ... */ }
    public Task<bool>          RefreshLockAsync(string fileId, string expectedExistingLockId, CancellationToken ct = default) { /* ... */ }
    public Task<bool>          RemoveLockAsync(string fileId, CancellationToken ct = default) { /* ... */ }
    public Task<bool>          TryUnlockAndRelockAsync(string fileId, string newLockId, string expectedExistingLockId, CancellationToken ct = default) { /* ... */ }
}
```

Expose `services.AddMyLockProvider(...)` the same way and ship a conformance test that derives from `LockProviderConformanceTests` in [`WopiHost.Abstractions.Testing`](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Abstractions.Testing/README.md) — the shared suite that `MemoryLockProvider`, `WopiAzureLockProvider`, and `WopiRedisLockProvider` all run through, so your provider is bound to the same contract.

The trade-off table between the bundled lock providers is documented in [`WopiHost.Abstractions`](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Abstractions/README.md#lock-comparison).

## Authentication & authorization

WopiHost ships with a complete WOPI access-token pipeline. There are two extension points; the common case is implementing only the first.

| Interface | What you implement | When |
|---|---|---|
| `IWopiPermissionProvider` | What permissions a user has on a file/container | Whenever you have a real ACL model. The default returns the flags configured on `WopiHostOptions`. |
| `IWopiAccessTokenService` | How tokens are issued and validated | Only if you need a non-JWT format (e.g. opaque reference tokens with a backing store). The default issues signed JWTs. |

```csharp
// Plug in your ACL store. Called both at token issuance (to bake permissions into the
// token) and at CheckFileInfo time (to populate the UserCan* response flags).
public class MyAclPermissionProvider : IWopiPermissionProvider
{
    public Task<WopiFilePermissions> GetFilePermissionsAsync(
        ClaimsPrincipal user, IWopiFile file, CancellationToken ct = default) { ... }

    public Task<WopiContainerPermissions> GetContainerPermissionsAsync(
        ClaimsPrincipal user, IWopiContainer container, CancellationToken ct = default) { ... }
}

services.AddWopi();
services.AddSingleton<IWopiPermissionProvider, MyAclPermissionProvider>(); // overrides default
services.ConfigureWopiSecurity(o => o.SigningKey = LoadSigningKeyFromKeyVault());
```

See the [WopiHost.Core README](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Core/README.md#security) for the full token pipeline, the claim layout (`wopi:rid`, `wopi:fperms`, `wopi:cperms`), key rotation, and the bootstrapper authentication scheme.

## See also

- [CheckFileInfo customization](CheckFileInfo-Customization) — overriding the response payload.
- [Bootstrap endpoint](Bootstrap-Endpoint) — Office for mobile.
- [Configuration](Configuration) — wiring providers via `Wopi:*` options.
