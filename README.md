# Web Monetization in Chromium: design docs

Design documents for bringing [Web Monetization](https://webmonetization.org/specification/) into
Chromium in two phases: **Phase 1** ships `<link rel=monetization>` wired to a public provider
extension API (prototype [CL 8631954](https://chromium-review.googlesource.com/c/chromium/src/+/8631954))
so the [Web Monetization extension](https://github.com/interledger/web-monetization-extension) can drop
all-sites host permissions and content scripts; **Phase 2 (future)** moves the payment engine and
control UI into Chrome natively (earlier prototype
[CL 4930834](https://chromium-review.googlesource.com/c/chromium/src/+/4930834)).

Start with the rollout plan; the others each cover one part of it.

| Document | What it covers |
|---|---|
| [Rollout plan](migration-overview.md) | The Phase 1 provider-extension plan, future Phase 2 native steps, and required approvals |
| [The monetization link](migration-monetization-link.md) | `<link rel=monetization>`: its spec status, WebDriver automation, and what Chromium lands for it |
| [The extension API](migration-extension-api.md) | `chrome.monetization`: the Phase 1 provider API and future Phase 2 native-payment surface |
| [The prototype and the extension, compared](migration-native-vs-extension.md) | How the extension hands over in Phase 1, and where the native prototype diverges for future Phase 2 |
| [Gating](migration-gating.md) | How features progress from `test` and experimental to shipped |

Links marked **TBD** point to documents not published yet.

Feedback is welcome as issues or pull requests.
