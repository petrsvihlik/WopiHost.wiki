# Extending WopiHost

WopiHost is designed with extensibility in mind. Each NuGet package provides specific interfaces and implementations that you can extend or replace.

## Core extension points

### Storage
- **[WopiHost.Abstractions](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Abstractions/README.md)** — interfaces for storage, security, and locking.
- **[WopiHost.FileSystemProvider](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.FileSystemProvider/README.md)** — file-system-backed reference implementation, with examples for cloud storage, database integration, and document-management systems.
- **[WopiHost.AzureStorageProvider](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.AzureStorageProvider/README.md)** — Azure Blob Storage implementation.

### Locking
- **[WopiHost.MemoryLockProvider](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.MemoryLockProvider/README.md)** — in-memory lock store for single-instance deployments.
- **[WopiHost.AzureLockProvider](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.AzureLockProvider/README.md)** — distributed lock store using Azure Blob leases (multi-instance safe).
- **`IWopiLockProvider`** in `WopiHost.Abstractions` — implement your own (Redis, etcd, database, …).

### Core
- **[WopiHost.Core](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Core/README.md)** — controllers, middleware, and security handlers.
- **[WopiHost.Discovery](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Discovery/README.md)** — WOPI client capability discovery.
- **[WopiHost.Url](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Url/README.md)** — URL generation and template resolution.

## Minimal host

A minimal host that serves WOPI from the file system + an in-memory lock store:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddWopi(o =>
{
    o.ClientUrl                   = new Uri(builder.Configuration["Wopi:ClientUrl"]!);
    o.StorageProviderAssemblyName = "WopiHost.FileSystemProvider";
    o.LockProviderAssemblyName    = "WopiHost.MemoryLockProvider";
});

// Pin the access-token signing key in production.
builder.Services.ConfigureWopiSecurity(o =>
{
    o.SigningKey = Convert.FromBase64String(builder.Configuration["Wopi:Security:SigningKey"]!);
});

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

For a complete runnable host, see [`sample/WopiHost`](https://github.com/petrsvihlik/WopiHost/blob/master/sample/WopiHost/Program.cs); for OIDC sign-in, [`sample/WopiHost.Web.Oidc`](https://github.com/petrsvihlik/WopiHost/blob/master/sample/WopiHost.Web.Oidc/README.md).

## Custom storage provider

Implement `IWopiStorageProvider` (and optionally `IWopiWritableStorageProvider`) to put any backend behind WOPI:

```csharp
public class AzureBlobStorageProvider : IWopiStorageProvider, IWopiWritableStorageProvider
{
    // See the WopiHost.Abstractions README for the full interface and a worked example.
}
```

See the [`WopiHost.Abstractions`](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Abstractions/README.md) README for the complete shape and the [`WopiHost.FileSystemProvider`](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.FileSystemProvider/README.md) source for a working reference.

## Custom lock provider

```csharp
public class RedisLockProvider : IWopiLockProvider
{
    // See WopiHost.Abstractions README for the interface.
}
```

The trade-off table between the in-memory and distributed lock providers is documented in [`WopiHost.Abstractions`](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Abstractions/README.md#lock-comparison).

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
        ClaimsPrincipal user, IWopiFolder container, CancellationToken ct = default) { ... }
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
