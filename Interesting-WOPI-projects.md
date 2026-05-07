# Interesting WOPI projects

A curated list of other WOPI host implementations and related projects, useful when cross-referencing spec interpretation, locking strategies, proof-key handling, and edge cases. The annotations summarise current state and what's specifically worth a look — most of these are dormant or archived, so treat them as references, not dependencies.

For a deeper audit that compared several of these against the [WOPI REST spec](https://learn.microsoft.com/microsoft-365/cloud-storage-partner-program/rest/), see [#359](https://github.com/petrsvihlik/WopiHost/issues/359).

---

## Production-grade hosts

These are actively maintained and run real workloads — the most useful references for "how does a real WOPI host handle X."

### [cs3org/wopiserver](https://github.com/cs3org/wopiserver)
Python (Flask) WOPI host, used in production at CERN and integrated by ownCloud, Nextcloud, and other CS3-aligned EFSS providers. Files surface only — no containers/folders/ecosystem/bootstrap, no proof-key validation. Worth studying for: handling of OOS / Microsoft 365-for-the-Web JSON-shaped lock mutations (`wopilockstrictcheck=False` mode), recovery-copy-on-lock-mismatch (`storeForRecovery`), external-lock detection (LibreOffice `.~lock.*` files, MS Office desktop locks), and the way it bolts CS3API-specific extensions (`iop/*`, `bridge/*`) on top of the core protocol.

### [SenseNet/sensenet](https://github.com/SenseNet/sensenet) — `src/Services.Wopi/`
Full .NET (ASP.NET Core middleware) CMS with a WOPI subsystem. Spec coverage is partial — `DELETE`, `RENAME`, all container/folder/ecosystem/bootstrap surfaces return `501 Not Implemented`, no proof-key validation — but the **mapping** from WOPI lock semantics onto SenseNet's existing CMS lock model is the genuinely interesting part: `WopiNodeOperationValidator` plugs into the CMS-wide `INodeOperationValidator` chain so any write path (REST, internal services, admin tools) sees WOPI locks, while the WOPI controller "punches through" via a per-request marker. Also has a tolerant lock-id comparer for the OOS JSON-mutation quirk and per-request-type `WopiRequest` subclasses parsed from `HttpContext`.

---

## .NET sample frameworks

Archived but well-shaped enough to study for patterns. Don't expect spec-completeness or modern .NET.

### [apulliam/WOPIFramework](https://github.com/apulliam/WOPIFramework)
.NET Framework 4.6.1 + ASP.NET Web API 2, archived December 2020. Files surface only. Two patterns worth a look: typed per-action **Request/Response classes with named factory methods** (`LockResponse.Conflict(existingLock, reason)` is hard to misuse), and **`CheckFileInfoResponse` decomposed into eight role interfaces** (`IUserPermissions`, `IFileUrlProperties`, `IBreadcrumbProperties`, `IPostMessageProperties`, `IWopiHostCapabilities`, …) that slice the ~70-property spec response by section. Be aware: the proof-key validator strips `:443`/`:44300` from the URL before signing — that's a [spec violation](https://learn.microsoft.com/microsoft-365/cloud-storage-partner-program/rest/concepts#proof-keys), don't copy it.

### [OfficeDev/PnP-WOPI](https://github.com/OfficeDev/PnP-WOPI)
Microsoft's official sample (legacy ASP.NET Framework MVC + Web API), archived April 2020. Single-project layout, DocumentDB + Azure Blob storage hardcoded together, many request types commented out as "NO DOCS" or "ONENOTE ONLY". The one mildly interesting idea: the access token claim binds `container + docId` together (defence-in-depth against token replay across containers when file ids collide). Spec coverage is otherwise thinner than petrsvihlik/WopiHost, and there are no tests.

---

## Cobalt / MS-FSSHTTP demonstrations

### [thebitllc/WopiBasicEditor](https://github.com/thebitllc/WopiBasicEditor)
Archived November 2017. ~6 source files, single C# console app using `HttpListener`. Explicit purpose was demonstrating Cobalt / MS-FSSHTTP wiring against `Microsoft.CobaltCore.dll`. The README itself flags "use at your own risk" and "no co-authoring." The `WopiHostLockingStore : HostLockingStore` shape (overriding `HandleWhoAmI`, `HandleServerTime`, returning `CoauthStatusType.Alone`) is the canonical CobaltCore integration and matches what `WopiHost.Cobalt` does.

### [marx-yu/WopiHost](https://github.com/marx-yu/WopiHost)
C#, BSD-3-Clause, dormant since April 2019 (250+ stars). Targets Office Online Server 2016 specifically and advertises "no Cobalt required" for DOCX/XLSX/PPTX editing — meaning it leans on OOS's non-Cobalt code paths rather than implementing MS-FSSHTTP. Useful as a reference if you're working against pre-M365 OOS deployments where the Cobalt requirement is the hardest part to satisfy; otherwise superseded by Cobalt-capable hosts.

---

## Historical / minimal demos

### [jacob-l/WopiHost](https://github.com/jacob-l/WopiHost)
Two commits in May 2014, ASP.NET MVC 5. Independent project that happens to share the name with this one (not a fork). Predates most of the WOPI spec revisions that matter today — single-app demo against the original Office Web Apps Server. Of historical interest only.

---

If you know of a project that should be added (or annotated differently), open an issue or a PR against this wiki page.
