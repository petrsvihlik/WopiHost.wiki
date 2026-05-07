# Useful resources

External documentation, reference projects, and background reading worth bookmarking.

## WOPI specification & official docs

- [Microsoft Cloud Storage Partner Program — REST API](https://learn.microsoft.com/microsoft-365/cloud-storage-partner-program/rest/) — the canonical WOPI documentation.
- [MS-WOPI: Office Protocols specification](https://learn.microsoft.com/openspecs/office_protocols/ms-wopi/6a8bb410-68ad-47e4-9dc3-6cf29c6b046b) — the formal protocol spec.
- [Apply for the Cloud Storage Partner Program (CSPP)](https://learn.microsoft.com/microsoft-365/cloud-storage-partner-program/online/apply-for-cspp-program) — required to integrate with M365 for the Web.
- [Test Microsoft 365 for the web integration](https://learn.microsoft.com/microsoft-365/cloud-storage-partner-program/online/build-test-ship/testing) — how M365 evaluates a WOPI host.
- [WOPI-Validator](https://learn.microsoft.com/microsoft-365/cloud-storage-partner-program/online/build-test-ship/validator) — Microsoft's interactive validator (the `WopiHost.Validator` sample bundles this).

## MS-FSSHTTP (Cobalt)

- [MS-FSSHTTP specification](https://learn.microsoft.com/openspecs/sharepoint_protocols/ms-fsshttp/6d078cbe-2651-43a0-b460-685ac3f14c45)
- See the [Cobalt](Cobalt) page for context on when you need this.

## Building a WOPI host

- [Office Web Apps WOPI Host and URL paths](https://www.cicoria.com/office-web-appswopi-host-and-url-paths/)
- [Office Online integration via WOPI Host (Richard diZerega)](https://github.com/OfficeDev/PnP-WOPI) — [video walkthrough](https://www.youtube.com/watch?v=9lGonu0eoGA)
- [Interesting WOPI projects](Interesting-WOPI-projects) — curated list of other WOPI host implementations and what's worth a look in each.

## Building a WOPI client

- [SharePoint 2013: Building your own WOPI Client, part 1](https://www.wictorwilen.se/blog/sharepoint-2013-building-your-own-wopi-client-part-1/)
- [SharePoint 2013: Building your own WOPI Client, part 2](https://www.wictorwilen.se/blog/sharepoint-2013-building-your-own-wopi-client-part-2/)

## Office Online Server / OWA operations

- [Deploy Office Online Server](https://learn.microsoft.com/officeonlineserver/deploy-office-online-server)
- [Office Online Server release schedule](https://learn.microsoft.com/officeonlineserver/office-online-server-release-schedule) — Microsoft only supports the latest version.
- [Test viewing documents using the Office Online Server viewer](https://learn.microsoft.com/office/troubleshoot/administration/test-viewing-documents-by-using-office-online-server-viewer)
- [`Remove-OfficeWebAppsMachine`](http://sharepointjack.com/2014/fun-configuring-office-web-apps-2013-owa/) — tearing down an OWA instance.
- [Promoting a sandbox VM to a Domain Controller](https://social.technet.microsoft.com/wiki/contents/articles/12370.windows-server-2012-set-up-your-first-domain-controller-step-by-step.aspx) — OOS / OWA deployment requires the server to be domain-joined.
