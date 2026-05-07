# Cobalt (MS-FSSHTTP)

In the past (in Office Web Apps 2013), some HTTP actions required support for the [MS-FSSHTTP](https://learn.microsoft.com/openspecs/sharepoint_protocols/ms-fsshttp/6d078cbe-2651-43a0-b460-685ac3f14c45) protocol — also known as **Cobalt**. This is no longer true with Office Online Server 2016+.

However, if the WOPI client discovers (via the [`SupportsCobalt`](https://learn.microsoft.com/microsoft-365/cloud-storage-partner-program/rest/files/checkfileinfo#supportscobalt) property) that the WOPI host supports Cobalt, it will use it because it is more efficient for co-authoring.

## Why it's not built by default

Cobalt support depends on `Microsoft.CobaltCore.dll` (and, for the modern build, `Microsoft.Cobalt.Base.dll`). These DLLs are part of Office Web Apps 2013 / Office Online Server / SharePoint, and **their license does not allow public redistribution** — so they are not part of this repository, and the public NuGet feed does not host a `Microsoft.CobaltCore` package.

If you clone the repo and try to build, you will see an error along the lines of `Microsoft.CobaltCore.*.nupkg can't be found`. You have two choices:

## Option 1 — build the NuGet yourself

If your organization has a valid Microsoft license for SharePoint / OOS / OWA, follow the [Craft your own Microsoft.CobaltCore NuGet package](Craft-your-own-Microsoft.CobaltCore-NuGet-package) guide. The output is a `Microsoft.CobaltCore.<version>.nupkg` you drop into a private feed; the rest of the build then "just works."

> ⚠️ The resulting package **must not be redistributed publicly**. Anyone consuming it needs a valid Microsoft license for the SharePoint / OOS / OWA installation that originally produced the binaries.

## Option 2 — skip Cobalt

If you don't need MS-FSSHTTP — which, again, OOS 2016+ does not require — unload `WopiHost.Cobalt` and its tests from the solution and the build proceeds normally. The WOPI host will still serve everything else; only the more efficient co-authoring path is unavailable, and `CheckFileInfo` will report `SupportsCobalt = false`.

## See also

- [Craft your own Microsoft.CobaltCore NuGet package](Craft-your-own-Microsoft.CobaltCore-NuGet-package) — step-by-step build instructions.
- [`WopiHost.Cobalt` README](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Cobalt/README.md) — what the package wires up at runtime.
- [MS-FSSHTTP specification](https://learn.microsoft.com/openspecs/sharepoint_protocols/ms-fsshttp/6d078cbe-2651-43a0-b460-685ac3f14c45) — the protocol itself.
