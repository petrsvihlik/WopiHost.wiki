# Configuration

WopiHost reads its configuration through the standard ASP.NET Core configuration system — `appsettings.json`, environment variables, user secrets, and so on. This page documents the knobs.

## Wopi backend (`sample/WopiHost`)

The backend host configuration lives under the `Wopi:` section. The full reference is in [`sample/README.md`](https://github.com/petrsvihlik/WopiHost/blob/master/sample/README.md); the most-used keys are:

| Key | Purpose |
|---|---|
| `Wopi:ClientUrl` | Base URI of the WOPI client (Office Online Server / M365 for the Web / Collabora). Used to fetch discovery XML. Binds to `WopiHostOptions.ClientUrl`. |
| `Wopi:HostUrl` | The public URL the WOPI client uses to call back into your host. Must be reachable from the WOPI client. Read by the **frontend** samples (to build the `WopiSrc` URL baked into the action link) — not by `WopiHost.Core`, which derives the callback origin per-request. |
| `Wopi:UseCobalt` | Legacy switch, read by the sample only when `Sample:CoauthoringProvider` is unset: `true` selects `CobaltCore`, `false` selects `None`. `WopiHost.Core` doesn't act on it; the `COBALT` override and `SupportsCobalt` follow whether an `ICobaltProcessor` is registered. |
| `Wopi:CellBridge:SerializationProfile` | Only with the [cellbridge](Cobalt#cellbridge-the-open-source-alternative) backend. Wire framing for raw MS-FSSHTTPB responses: `SharePoint13_11` (default, verified against desktop Office) or `Current`. SOAP-wrapped responses always use the SharePoint 2013 profile. |
| `Wopi:CellBridge:WebOrigin` | Only with cellbridge. Public origin (`https://host[:port]`) reported as `WebUrl` in SOAP responses. Empty means the request's own origin; set it behind a proxy that rewrites scheme or host. |
| `Wopi:MaxFileSize` | Optional WOPI-level upper bound (in bytes) on `PutFile` / `PutRelativeFile`. When set, oversize requests are rejected with `413 Payload Too Large` before the stored file is touched: immediately when `Content-Length` (or `X-WOPI-Size` for `PutRelativeFile`) exceeds the limit, otherwise once a chunked body passes it (such bodies are buffered while read, 64 KB in memory, then a temp file). Defaults to `null` (no WOPI-level limit; the underlying server's request-size limits still apply). |
| `Wopi:UserInfoCacheLifetime` | TTL on the per-user `UserInfo` cache fed by `PutUserInfo` and read back by `CheckFileInfo`. Defaults to `24:00:00`. Bounded TTL replaces the older indefinite pinning. |
| `Wopi:EmptyLockHeaderValue` | Value written to `X-WOPI-Lock` when the spec requires the header present but no lock is held. Defaults to the empty string (spec-correct). Set to `" "` only when hosting under IIS in-process, which strips empty headers. |
| `Wopi:Discovery:NetZone` | Which `<net-zone>` block to read from the discovery XML. The `DiscoveryOptions.NetZone` option defaults to `InternalHttp`; the sample apps set `ExternalHttps` in their `appsettings.json`. Forced to `ExternalHttp` for Collabora (see [Collabora Online](Collabora-Online)). |
| `Wopi:Security:SigningKey` | Base64 signing key for the JWT access tokens the host mints. Pin this in production so tokens survive restarts. |
| `Wopi:Security:DisableProofValidation` | Dev-only switch that swaps `IWopiProofValidator` for a no-op. Throws on startup outside the `Development` environment. Used by Collabora since CODE doesn't sign callbacks. |

> **No more `StorageProviderAssemblyName` / `LockProviderAssemblyName`.** Providers are no longer loaded by reflection from a string in `WopiHostOptions`. Reference the provider package you want and call its typed `services.Add{Provider}{StorageOrLock}Provider(...)` extension at composition time — see [Extending WopiHost](Extending-WopiHost#minimal-host). Each provider binds its own options under `Wopi:StorageProvider` / `Wopi:LockProvider` (see the per-provider READMEs).

### Sample-local discriminators (`sample/WopiHost` only)

The runnable sample retains a tiny enum-shaped discriminator so the AppHost flag flow can flip providers at runtime without recompiling. These keys live in the sample's `appsettings.json` (not in `WopiHost.Core`'s public options surface):

| Key | Values | Default |
|---|---|---|
| `Sample:StorageProvider` | `FileSystem`, `Azure` | `FileSystem` |
| `Sample:LockProvider` | `Memory`, `Azure`, `Redis` | `Memory` |
| `Sample:CoauthoringProvider` | `None`, `CobaltCore` (needs the private `Microsoft.CobaltCore` package, see [Cobalt](Cobalt)), `CellBridge` (open source, from NuGet) | unset, which falls back to `Wopi:UseCobalt` |

Real hosts won't need a discriminator — they reference one provider package and call its typed extension directly. For co-authoring that means `services.AddCellBridgeProcessor(configuration)` from `WopiHost.CellBridge`, or registering `WopiHost.Cobalt`'s processor; at most one MS-FSSHTTP backend may be registered.

## Aspire AppHost (`infra/WopiHost.AppHost`)

The AppHost reads a few `AppHost:*` flags from `infra/WopiHost.AppHost/appsettings.Development.json` (or environment variables / user secrets):

| Flag | Default | Adds | Notes |
|---|---|---|---|
| `AppHost:UseCollabora` | **`true`** | Collabora Online Development Edition (CODE) container as a real WOPI client | On by default for end-to-end editing. Requires Docker Desktop; first run pulls ~1 GB. Turn off if you don't want the dependency. See [Collabora Online](Collabora-Online). |
| `AppHost:UseRedisLocks` | **`true`** | Aspire Redis container; backend swaps `Sample:LockProvider` to `Redis` and receives the connection string via `Wopi:LockProvider:ConnectionString` | Aspire already manages Docker resources, so the realistic distributed-lock backend is the right default for the orchestrated dev loop. Set to `false` to fall back to `Memory` (single-process) — useful on contributor machines without Docker. |
| `AppHost:UseOnlyOffice` | **`true`** | `onlyoffice/documentserver` container as a second WOPI client, with its own WOPI backend (`:5051`) and its own `WopiHost.Web` frontend (`wopihost-web-onlyoffice`) | On by default so both editors come up side by side. The separate backend exists because proof-validation mode is per-backend — one backend cannot hold two clients' proof keys. **The heaviest default**: the image is ~4.3 GB and bundles its own PostgreSQL and RabbitMQ, so it starts slower than Collabora. Set to `false` on a machine without the disk/RAM, or without Docker. |
| `AppHost:OnlyOfficeProofValidation` | `false` | Runs the ONLYOFFICE lane's backend with real WOPI proof validation | ONLYOFFICE signs its callbacks and `WopiProofValidator` accepts them; the nightly E2E ONLYOFFICE suite runs with this on as the regression gate. The dev-loop default stays `false` only to mirror the Collabora lane, which cannot sign at all. No effect unless `AppHost:UseOnlyOffice=true`. |
| `AppHost:UseAzureStorage` | `false` | Azurite emulator + `BlobStorage` connection string forwarded to the WOPI host | Pair with `Sample:StorageProvider=Azure` in `sample/WopiHost` (or override via env: `Sample__StorageProvider=Azure`). |
| `AppHost:IncludeOidcSample` | `false` | `WopiHost.Web.Oidc` frontend | Requires IdP configuration — see [`sample/WopiHost.Web.Oidc/README.md`](https://github.com/petrsvihlik/WopiHost/blob/master/sample/WopiHost.Web.Oidc/README.md). |

Aspire allocates ports dynamically for `wopihost-web`, `wopihost-validator`, and (when enabled) `wopihost-web-oidc`, so their URLs change between runs — read them from the dashboard. `wopihost` is pinned to `:5050` and `collabora` to `:9980` because container/host wiring assumes those ports; the ONLYOFFICE lane pins `wopihost-onlyoffice` to `:5051` and `onlyoffice` to `:9981` for the same reason.

## Frontend (`sample/WopiHost.Web`, `sample/WopiHost.Web.Oidc`)

The frontends mint host-issued access tokens (`wopi:fperms`, `wopi:cperms` claims) and embed the WOPI client in an iframe. Most settings live in their respective `appsettings.json`. A few cross-cutting invariants that aren't enforced by the type system:

- **Token `wopi:fperms` MUST be scoped by the requested action.** A "view" link must not mint a token containing `UserCanWrite`. OOS / M365 ship distinct view (`wv/wopiviewerframe.aspx`) and edit (`we/wopieditorframe.aspx`) URLs, so the URL alone enforces the mode there. Collabora ships a single `cool.html?` URL for both and derives view-vs-edit from `CheckFileInfo` permission flags, so an over-permissive token silently opens the file in edit mode regardless of which link the user clicked. The pattern: strip `UserCanWrite | UserCanRename` when `actionEnum != WopiActionEnum.Edit`, keep `UserCanAttend` / `UserCanPresent` (interaction-only flags).
- **Permission resolution lives in two places by design.** The frontend bakes per-resource permissions into the access token at mint time; the backend's `IWopiPermissionProvider` reads them back at `CheckFileInfo` time. Production hosts replace the default mapper with an ACL-store lookup keyed off the user's `sub` and the resource id; see `OidcRolePermissionMapper` for the seam.

## See also

- [Hosting](Hosting) — IIS, HTTPS, Docker, command line.
- [Architecture](Architecture) — how Core picks up the providers configured here.
- [Extending WopiHost](Extending-WopiHost) — implementing custom providers / permission models.
