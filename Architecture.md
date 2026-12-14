# Architecture

WopiHost is built as a small set of focused libraries with clear seams between the protocol layer, the storage layer, and the host application. This page walks through how the pieces fit together at runtime.

## Component overview

```mermaid
graph TB
    User(["👤 User<br/><sub>browser</sub>"])

    subgraph Frontend ["Frontend samples (sample/)"]
        Web["<b>WopiHost.Web</b> · <b>WopiHost.Web.Oidc</b><br/><sub>file picker · mints access tokens · builds action URLs</sub>"]
    end

    subgraph WopiClient ["WOPI client — 3rd-party"]
        WC["<b>Office Online Server</b><br/><b>Microsoft 365 for the Web</b><br/><b>Collabora Online</b> <sub>(dev only)</sub><br/><b>ONLYOFFICE Docs</b> <sub>(dev only)</sub>"]
    end

    subgraph Backend ["WOPI host backend (sample/WopiHost)"]
        Host["<b>WopiHost</b> host app<br/><sub>composes Core + picks providers from config</sub>"]
        Core["<b>WopiHost.Core</b><br/><sub>Minimal-API endpoints · JWT auth · WOPI proof · bootstrapper</sub>"]
    end

    subgraph Providers ["Pluggable providers"]
        direction LR
        FS["FileSystemProvider"]
        AzS["AzureStorageProvider"]
        Mem["MemoryLockProvider"]
        AzL["AzureLockProvider"]
        Red["RedisLockProvider"]
        Cob["Cobalt <sub>(opt-in MS-FSSHTTP, CobaltCore)</sub>"]
        CB["CellBridge <sub>(opt-in MS-FSSHTTP, open source, beta)</sub>"]
        Cust["⋯ your own"]
    end

    subgraph Libs ["Shared libraries (NuGet)"]
        Abs["<b>Abstractions</b><br/><sub>interfaces</sub>"]
        Disc["<b>Discovery</b><br/><sub>reads client XML</sub>"]
        Url["<b>Url</b><br/><sub>action-URL builder</sub>"]
    end

    %% Runtime request flow
    User ==>|"① pick a file"| Web
    Web ==>|"② iframe → action URL<br/>+ access_token"| WC
    WC ==>|"③ /wopi/* with X-WOPI-* headers<br/>(signed by proof key)"| Host

    %% Composition
    Host --> Core
    Host -. typed DI extension<br/>(referenced + selected) .-> FS
    Host -.-> AzS
    Host -.-> Mem
    Host -.-> AzL
    Host -.-> Red
    Host -.-> Cob
    Host -.-> CB

    %% Frontend uses Url + Discovery to build the action URL
    Web --> Url
    Web --> Disc

    %% Build-time package deps
    Core --> Abs
    Core --> Disc
    Url --> Disc
    Disc --> Abs
    FS --> Abs
    AzS --> Abs
    Mem --> Abs
    AzL --> Abs
    Red --> Abs
    Cob --> Abs
    CB --> Abs

    classDef user fill:#fff8e1,stroke:#8a6d00,color:#000
    classDef sample fill:#e3f2fd,stroke:#0d47a1,color:#000
    classDef client fill:#fff3e0,stroke:#bf360c,color:#000
    classDef host fill:#f3e5f5,stroke:#4a148c,color:#000
    classDef server fill:#e8f5e9,stroke:#1b5e20,color:#000
    classDef provider fill:#fce4ec,stroke:#880e4f,color:#000
    classDef lib fill:#ede7f6,stroke:#311b92,color:#000

    class User user
    class Web sample
    class WC client
    class Host host
    class Core server
    class FS,AzS,Mem,AzL,Red,Cob,CB,Cust provider
    class Abs,Disc,Url lib
```

> **Reading the diagram**
> - **Thick arrows (`==>`)** are the runtime request flow, numbered ①–③.
> - **Thin solid arrows (`-->`)** are build-time package references.
> - **Dashed arrows (`-.->`)** mark providers the host pulls in by referencing the package and calling its typed `services.Add{Provider}{StorageOrLock}Provider(...)` extension at composition time — Core itself does not reference them.

## How it works

1. **Frontend** (`sample/WopiHost.Web`, `sample/WopiHost.Web.Oidc`) — your web app. It authenticates the user, mints a host-issued WOPI access token (with per-resource permissions baked in via `IWopiPermissionProvider`), uses **`WopiHost.Url`** + **`WopiHost.Discovery`** to build the WOPI client's action URL, and embeds it in an iframe.
2. **WOPI client** (Office Online Server, Microsoft 365 for the Web, or — for local development — Collabora Online and ONLYOFFICE Docs) — the third-party renderer that displays / edits the document. It loads the iframe URL, then calls back to your host with `/wopi/*` requests signed by the WOPI proof key.
3. **Backend host** (`sample/WopiHost`) — composes **`WopiHost.Core`** with one storage provider and one lock provider. Each provider ships a typed `services.Add{Provider}{StorageOrLock}Provider(...)` extension; the host references the packages it wants and calls those extensions directly. Core handles all the WOPI REST endpoints, JWT validation, proof-key validation, the bootstrapper, and dispatch to your providers.
4. **Pluggable providers** — implement `IWopiStorageProvider` (+ optionally `IWopiWritableStorageProvider`) and/or `IWopiLockProvider`, expose a typed `services.AddMyProvider(...)` extension, and reference the package. Ships out of the box:
   - **Storage**: `WopiFileSystemProvider` (local disk), `WopiAzureStorageProvider` (Blob Storage)
   - **Locks**: `MemoryLockProvider` (single-instance / dev), `WopiAzureLockProvider` (Azure blob leases, strongest cross-instance exclusion), `WopiRedisLockProvider` (best-effort single-Redis, conditional CAS via `SET IFEQ`/`DELIFEQ`, requires Redis 8.4+ — fits hosts that already run Redis)
   - **Optional co-authoring (MS-FSSHTTP)**: two interchangeable implementations of `ICobaltProcessor`, of which a host registers at most one (see [Cobalt](Cobalt)):
     - `WopiHost.Cobalt`, built on the licensed `Microsoft.CobaltCore` package from a private feed.
     - `WopiHost.CellBridge`, built on the open-source [cellbridge](https://github.com/PatrickMatthiesen/cellbridge) library and published on NuGet as an experimental prerelease.
5. **Your own app** — drop in your own frontend + backend host using the same NuGet packages. The contract surface lives in **`WopiHost.Abstractions`**.

## What this design buys you

- **Use the sample applications** as starting points for your own WOPI-enabled apps.
- **Embed the WOPI client** in your own UI without forking the protocol layer.
- **Reference individual WopiHost packages** to customize the backend.
- **Implement custom providers** for your specific storage / locking infrastructure.
- **Test easily** with the included validator and sample implementations.

## See also

- [Configuration](Configuration) — `Wopi:*` and `AppHost:*` knobs.
- [Extending WopiHost](Extending-WopiHost) — interfaces, custom providers, the minimal-host snippet.
