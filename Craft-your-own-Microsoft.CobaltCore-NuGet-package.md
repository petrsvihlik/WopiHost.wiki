[WopiHost.Cobalt](https://github.com/petrsvihlik/WopiHost/tree/master/src/WopiHost.Cobalt) optionally lights up MS-FSSHTTP support so co-authoring clients (Office Online Server / Microsoft 365 for the Web) can use the more efficient cobalt protocol. To build it, your solution needs a private NuGet package called **`Microsoft.CobaltCore`** containing the proprietary `Microsoft.CobaltCore.dll` (and, for the modern build, `Microsoft.Cobalt.Base.dll`). Microsoft does not redistribute these assemblies — you have to produce the package yourself from a SharePoint / OOS / OWA installation you are licensed for.

> ⚠️ **License notice.** Both DLLs are derived from Microsoft's proprietary Office Online Server / SharePoint binaries. The resulting NuGet **must not be redistributed publicly**. Anyone consuming the package needs a valid Microsoft license for the SharePoint / OOS / OWA installation that originally produced the binaries. Always make sure your OWA/OOS server and the user connecting to it have valid licenses before you start using it.

## Current build

| Field | Value |
|---|---|
| Source build | `16.0.19725.20210` ([KB5002853](https://www.catalog.update.microsoft.com/Search.aspx?q=KB5002853), SharePoint Server Subscription Edition) |
| Source `Microsoft.CobaltCore.dll` | `2,980,640` bytes, SHA256 `6B4ECD0879FA29D4ACEB05345E7A45F45B3E49DB40A45D83DA617CDA8848E212` |
| Source `Microsoft.Cobalt.Base.dll` | `867,096` bytes |
| Target frameworks | `netstandard2.0;net11.0` |
| Output package | `Microsoft.CobaltCore.16.0.19725.20210.nupkg` (both DLLs bundled) |

## Layout

```
src/
├── Microsoft.CobaltCore.sln
├── Microsoft.Cobalt.Base/         # base library (Cobalt.Base, serialization, etc.)
│   └── Microsoft.Cobalt.Base.csproj
└── Microsoft.CobaltCore/          # main library (Cobalt.Server, BlobStorage, etc.)
    └── Microsoft.CobaltCore.csproj
```

Two projects matching Microsoft's own assembly split. The single output NuGet contains both DLLs under `lib/<tfm>/`.

## Versioning

The package version is the SharePoint file version of the source build (`16.0.19725.20210`), the same value as `FileVersion`. `AssemblyVersion` stays `16.0.0.0`, as in Microsoft's original binaries. A repackage of the same source build (a retarget to a new .NET, a porting fix) keeps the version, so the version already on the feed has to be deleted before the new package is pushed (see [Pushing to a private NuGet feed](#pushing-to-a-private-nuget-feed)).

Because the version is reused, machines that restored the old package keep using their cached copy. Clear it after a republish:

```bash
rm -rf ~/.nuget/packages/microsoft.cobaltcore/16.0.19725.20210
```

## How this build is produced

1. Download the SharePoint Server CU from the [Microsoft Update Catalog](https://www.catalog.update.microsoft.com/Search.aspx?q=KB5002853) (the current build uses KB5002853; pick the `x64` "Security Update for Microsoft SharePoint Server Subscription Edition" entry — yields a `~985 MB` self-extractor named `uber-subscription-kb5002853-fullfile-x64-glb.exe`). Self-extract with `*-fullfile-x64-glb.exe /extract:<dir>`.
2. The relevant patch is `sts-x-none.msp` (~985 MB). MSP files are OLE compound documents containing a single CAB stream named `PATCH_CAB` — extract via the Win32 MSI API (`MsiOpenDatabaseW` + `MsiRecordReadStream`) since 7-Zip's PE handler hides the stream.
3. From the resulting `PATCH.cab`, extract `MICROSOFT.COBALTCORE.DLL` and `MICROSOFT.COBALT.BASE.DLL`.
4. Decompile both DLLs with [`ilspycmd`](https://github.com/icsharpcode/ILSpy/tree/master/ICSharpCode.Decompiler.Console) (`-p` for project output).
5. Apply the porting fixes documented below.
6. `dotnet pack` produces a single `Microsoft.CobaltCore` NuGet containing both DLLs.

## Porting changes from the original .NET Framework v4.8 binaries

Microsoft's binaries target `.NETFramework v4.8` and reference `System.Web` and `System.ServiceModel`, neither of which is available on .NET Core / .NET 5+. All changes below are mechanical replacements that preserve semantics for a non-classic-ASP.NET, non-WCF host.

### `Microsoft.CobaltCore`

- `Cobalt.Server/ProtocolRequestBatchExecutor.GetResponseStreamLength` — original used reflection on `System.Web.HttpWriter._writer.GetBufferedLength`. In a non-classic-ASP.NET host the stream is never an `HttpWriter`, so the original returned `0`. Stubbed to `return 0uL;` and `using System.Web;` removed.

### `Microsoft.Cobalt.Base`

- `ReusableBuffer` — `System.ServiceModel.Channels.BufferManager` replaced with `System.Buffers.ArrayPool<byte>.Shared` (same pooled-buffer API surface).
- `HostServices.GetCopyBuffer` / `GetByteBuffer` / `ReturnCopyBuffer` — same `BufferManager` → `ArrayPool<byte>` swap.
- `Error` exception-type → `ErrorValue` lookup table — rows for types that don't exist in `netstandard2.0` were removed (effect: those exceptions get a generic `ErrorValue` instead of a specific clr-exception code if a peer emits them):
  - `System.ServiceModel.*` (all WCF exception types)
  - `System.Configuration.ConfigurationException`
  - `System.IO.PipeException` (WCF NetNamedPipe)
  - `System.Runtime.Remoting.{RemotingException, RemotingTimeoutException, ServerException}`
  - `System.Security.HostProtectionException`
  - `System.Security.Policy.{PolicyException, XmlSyntaxException}`
  - `System.Security.AccessControl.PrivilegeNotHeldException`
  - `System.Security.Principal.IdentityNotMappedException`
  - `System.UriTemplateMatchException`
- `EnumerableExtensions.SequenceEqual<T>(this IEnumerable<T>, params T[])` — removed entirely. Conflicts with `MemoryExtensions.SequenceEqual<T>(ReadOnlySpan<T>, ReadOnlySpan<T>)` for array call sites (arrays implicitly convert to both types).
- `DictionaryExtensions.AsReadOnly<TKey, TValue>(this IDictionary<TKey, TValue>)` — gated `#if !NET8_0_OR_GREATER`, so only the `netstandard2.0` build compiles it. .NET 8 added `CollectionExtensions.AsReadOnly` with the same signature.
- `DebugAssertUtils.TurnAssertsToExceptions` — `Debug.Listeners` → `Trace.Listeners` (the former was removed in `netstandard2.0`).
- `[InternalsVisibleTo("Microsoft.CobaltCore, PublicKey=…")]` — stripped the `PublicKey=` because this rebuild is unsigned. The IVT is now simple-name-only and matches our unsigned `Microsoft.CobaltCore`.

### Decompiler-artifact fixes

ILSpy's decompilation of optimized release IL produced output that needed manual cleanup:

- 85 files had orphan `Builder<T>` / `Builder<T,U>` / `Enumerator<T>` / `Enumerator<T,U>` references where the decompiler dropped the containing `ImmutableList<>` / `ImmutableDictionary<>` / `ImmutableArray<>` / `ImmutableHashSet<>` prefix. Fixed by a balanced-bracket-aware rewriter and per-call-site type inference (most became `var`).
- ~16 `TryGetValue(key, ref value)` calls converted to `out value` (the IL is byref but the C# binding is `out` — ILSpy didn't recognize the pattern for some struct-typed targets).
- `Values<T,…>.Numeric` static constructor — original built Expression trees from shared `ParameterExpression` locals; decompiler emitted invalid references to `val`/`val2` from a higher scope. Reconstructed.
- `EnumValues<TEnum>` static constructor — spurious `(ImmutableDictionary<string, string>.Builder)(object)` casts removed; the generic `TEnum` form is what's needed.
- `StreamBuffer.ArrayBufferSegment` and other constructors — invalid `base._002Ector(...)` (the IL name for `.ctor`) calls converted to `: base(...)` initializers.
- `SerializedDelayLoadedList<TElement, TId>.ElementAccessor._listChangeCount` field initializer — `_list._changeCount` (illegal: instance state through `this` in field initializer) → `list._changeCount` (the primary constructor parameter).
- `DataElementGraph.GenerationUniqueIdArray` constructor — same `base._002Ector(...)` pattern, reconstructed as base-ctor initializer.
- `HostBlobStoreUpdateState.Builder` / `BxStoreOnBlobStore.{BlobCache.Builder, Builder}` — fields were typed `ImmutableList<X>.Builder` (chosen by the bulk orphan-fixer based on type-arg count) but actual usage required `ImmutableHashSet<X>.Builder`. Per-field corrections.

## How to refresh for a future SharePoint build

1. Find the latest SharePoint Server Subscription Edition CU on the [SharePoint SubE update history page](https://learn.microsoft.com/officeupdates/sharepoint-server-subscription-edition-update-history) and grab its KB number, then download the `uber-subscription-kb<id>-fullfile-x64-glb.exe` self-extractor from the [Microsoft Update Catalog](https://www.catalog.update.microsoft.com/) (search by the KB number).
2. Run the extraction pipeline above (`/extract:` → MSP → `PATCH_CAB` → CAB → DLLs).
3. Decompile with `ilspycmd -p`.
4. `cp -r decompiled/core/* src/Microsoft.CobaltCore/` and same for `base`, keeping the existing `.csproj`, `Properties/AssemblyInfo.cs`, and ported-out files.
5. Re-apply the patches above (most will already be correct in the new decompilation; check the build).
6. Set `<FileVersion>`, `<Version>` and `<PackageVersion>` in **both** csproj files to the new SharePoint file version (`16.0.<build>`). Leave `<AssemblyVersion>` at `16.0.0.0`.
7. `dotnet pack`, push to your private feed.
8. Bump the `Microsoft.CobaltCore` `VersionOverride` in WopiHost's `src/WopiHost.Cobalt/WopiHost.Cobalt.csproj` to the new version.

## Building / packing

Both projects target `netstandard2.0;net11.0`, and the SDK is pinned in `global.json` (any .NET 11 SDK). `System.Collections.Immutable` is referenced only by the `netstandard2.0` build; on `net11.0` it is part of the shared framework.

```bash
dotnet build src/Microsoft.CobaltCore.sln -c Release
dotnet pack src/Microsoft.CobaltCore/Microsoft.CobaltCore.csproj -c Release -o ./nupkg
```

## Pushing to a private NuGet feed

```bash
dotnet nuget push ./nupkg/Microsoft.CobaltCore.16.0.19725.20210.nupkg \
  --source <your-private-feed-url> \
  --api-key <your-key>
```

To republish a version that is already on the feed (for example after a retarget), delete that version first. On GitHub Packages that is the package's settings → **Manage versions**. Pushing with `--skip-duplicate` otherwise silently keeps the old package.

WopiHost's CI consumes this from GitHub Packages via the `COBALT_PACKAGES_TOKEN` secret — see `.github/workflows/integrate.yml` for the auth flow if you're wiring up your own feed.

## Older approach (legacy, .NET Framework / .NET Standard 2.0 only)

Earlier WopiHost builds (Office 2013-era, `15.0.4557.1000`) used a much simpler decompile-and-pack flow against a single `Microsoft.CobaltCore.dll` (no `Microsoft.Cobalt.Base.dll`). That approach is preserved in the [wiki history](https://github.com/petrsvihlik/WopiHost/wiki/Craft-your-own-Microsoft.CobaltCore-NuGet-package/_history) for reference but is no longer recommended — the SubE binaries above ship more cobalt fixes and target both `netstandard2.0` and `net11.0`.
