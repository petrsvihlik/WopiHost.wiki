# End-to-end editing with Collabora Online

Office Online Server / M365 for the Web cannot legally be redistributed in a Docker image, so the AppHost ships [Collabora Online Development Edition](https://www.collaboraonline.com/code/) (the free, redistributable WOPI client from Collabora Productivity) as the optional in-the-loop client for end-to-end editing.

> CODE is **not** a substitute for OOS / M365 for the Web — discovery output and supported features differ — but it exercises the host across a real WOPI client without requiring a Microsoft Volume Licensing agreement or Windows containers.

## Enable it

```jsonc
// infra/WopiHost.AppHost/appsettings.Development.json
{
  "AppHost": { "UseCollabora": true }
}
```

Then `dotnet run --project infra/WopiHost.AppHost`. The Aspire dashboard will show a `collabora` container resource. The first run pulls the `collabora/code` image (~1 GB) and takes a minute or two.

## Open a document

Browse to <http://localhost:6000>, pick a file from `sample/wopi-docs`, and the iframe will load Collabora at `http://localhost:9980/...`. Plain HTTP, signed WOPI proof keys, host-issued JWT access tokens — the whole flow.

## How the wiring works

| Hop | URL | Why |
|---|---|---|
| Browser → Collabora | `http://localhost:9980` | Container's published port. |
| Collabora → WopiHost | `http://host.docker.internal:5000` | `host.docker.internal` is the Docker Desktop alias for the host machine — the WOPI host runs on the host, not in a container. |
| WopiHost → Collabora (discovery) | `http://localhost:9980/hosting/discovery` | Server-to-server, fetched at startup. |

The AppHost overrides `Wopi:ClientUrl`, `Wopi:HostUrl`, `Wopi:Discovery:NetZone`, and `Wopi:Security:DisableProofValidation` env vars on the affected projects when `UseCollabora=true`, so no manual `appsettings.json` edits are needed.

> **NetZone gotcha** — `NetZone` is forced to `ExternalHttp` because Collabora's `/hosting/discovery` XML emits only a single `<net-zone name="external-http">`. Leaving the default `ExternalHttps` filters every action and icon out, and files render with the generic icon and disabled buttons.

> **Proof-key gotcha** — `DisableProofValidation` is flipped on because CODE doesn't sign callbacks with proof keys. The flag throws on startup outside the `Development` environment, so a stray production config cannot silently disable signature checking.

## Linux Docker (not Docker Desktop)

`host.docker.internal` is not auto-mapped on plain Linux Docker. Run the engine with `--add-host=host.docker.internal:host-gateway`, or change the override URLs in `infra/WopiHost.AppHost/Program.cs` to your host's LAN address.

## Caveats

- `extra_params: --o:ssl.enable=false --o:ssl.termination=false` — plain HTTP, dev only.
- Collabora's `domain` env is a regex; the AppHost passes `host\.docker\.internal:5000`. If you remap the WOPI host port, update both sides or Collabora silently rejects callbacks.
- The `WopiHost.Validator` project does not need Collabora — it's a protocol-conformance tool.
- Passing through CODE is not a guarantee of M365 conformance.

## See also

- [Configuration](Configuration) — the `AppHost:*` flags.
- [Architecture](Architecture) — how the iframe + callback flow fits together.
