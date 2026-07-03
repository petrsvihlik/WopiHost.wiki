# End-to-end editing with Collabora Online

Office Online Server / M365 for the Web cannot legally be redistributed in a Docker image, so the AppHost ships [Collabora Online Development Edition](https://www.collaboraonline.com/code/) (the free, redistributable WOPI client from Collabora Productivity) as the in-the-loop client for end-to-end editing.

> CODE is **not** a substitute for OOS / M365 for the Web — discovery output and supported features differ — but it exercises the host across a real WOPI client without requiring a Microsoft Volume Licensing agreement or Windows containers.

## On by default

`AppHost:UseCollabora` defaults to `true` in code — `infra/WopiHost.AppHost/Program.cs` reads it with `GetValue("AppHost:UseCollabora", defaultValue: true)` — so `dotnet run --project infra/WopiHost.AppHost` brings up a `collabora` container alongside the other resources. The first run pulls the `collabora/code` image (~1 GB) and takes a minute or two. (The default deliberately lives in code rather than a committed `appsettings.Development.json` entry, so a contributor's local override is never defeated by a higher-precedence committed flag.)

To turn it off — e.g. you don't have Docker Desktop, or you want a slimmer dev loop — set `"AppHost": { "UseCollabora": false }` in `infra/WopiHost.AppHost/appsettings.Development.json`, an environment variable, or the command line; all of them override the code default.

## Open a document

Browse to the `wopihost-web` URL shown in the Aspire dashboard, pick a file from `sample/wopi-docs`, and the iframe will load Collabora at `http://localhost:9980/...`. Plain HTTP, signed WOPI proof keys, host-issued JWT access tokens — the whole flow. (Collabora's port is fixed at 9980; the frontend's is allocated dynamically by Aspire.)

## How the wiring works

| Hop | URL | Why |
|---|---|---|
| Browser → Collabora | `http://localhost:9980` | Container's published port. |
| Collabora → WopiHost | `http://host.docker.internal:5050` | `host.docker.internal` is the Docker Desktop alias for the host machine — the WOPI host runs on the host, not in a container. |
| WopiHost → Collabora (discovery) | `http://localhost:9980/hosting/discovery` | Server-to-server, fetched at startup. |

The AppHost overrides `Wopi:ClientUrl`, `Wopi:HostUrl`, `Wopi:Discovery:NetZone`, and `Wopi:Security:DisableProofValidation` env vars on the affected projects when `UseCollabora=true`, so no manual `appsettings.json` edits are needed.

> **NetZone gotcha** — `NetZone` is forced to `ExternalHttp` because Collabora's `/hosting/discovery` XML emits only a single `<net-zone name="external-http">`. Leaving the sample's configured `ExternalHttps` filters every action and icon out, and files render with the generic icon and disabled buttons.

> **Proof-key gotcha** — `DisableProofValidation` is flipped on because CODE doesn't sign callbacks with proof keys. The flag throws on startup outside the `Development` environment, so a stray production config cannot silently disable signature checking.

## Linux Docker (not Docker Desktop)

`host.docker.internal` is not auto-mapped on plain Linux Docker. Run the engine with `--add-host=host.docker.internal:host-gateway`, or change the override URLs in `infra/WopiHost.AppHost/Program.cs` to your host's LAN address.

## Caveats

- `extra_params: --o:ssl.enable=false --o:ssl.termination=false` — plain HTTP, dev only.
- Collabora's `domain` env is a regex allow-list of the WOPI hosts it will accept callbacks from; the AppHost passes `host\.docker\.internal.*`. The trailing `.*` is a wildcard that matches the host on **any** port, so this regex itself never needs touching when you remap ports. What *does* have to stay in sync is the host's actual listening port (`5050`) and the callback URL Collabora is handed (`Wopi:HostUrl` → `http://host.docker.internal:5050`) — change one without the other and Collabora silently rejects the callbacks.
- The `WopiHost.Validator` project does not need Collabora — it's a protocol-conformance tool.
- Passing through CODE is not a guarantee of M365 conformance.

## See also

- [Configuration](Configuration) — the `AppHost:*` flags.
- [Architecture](Architecture) — how the iframe + callback flow fits together.
