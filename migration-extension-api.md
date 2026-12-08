# The extension API surface — working notes

Companion to [migration-overview](./migration-overview.md).

This document describes `chrome.monetization`. In **Phase 1**, it is a lower-level, public provider
API ([provider sketch][rick-sketch], prototype
[CL 8631954](https://chromium-review.googlesource.com/c/chromium/src/+/8631954)) that lets the Web
Monetization extension (or any provider extension) back `<link rel=monetization>` without host
permissions or content scripts. In **Phase 2 (future)**, pending Phase 1 launch, user adoption, and
feedback, it may grow native-payment and WebUI surfaces (as sketched in the
[Web Monetization Extensions API][spec] WICG draft).

Everything is tested with `ExtensionApiTest` browser tests, because web platform tests can't reach
extension APIs.

---

# Prerequisites

These have to be in place before any of the API reaches users.

- **The permission.** An extension lists `"monetization"` in its manifest to act as a monetization
  provider via `chrome.monetization`. The API starts marked `[nodoc]` and gated to pre-stable
  channels / `--enable-experimental-extension-apis`, then is promoted to the `stable` channel ahead
  of (or alongside) Blink's Intent-to-Ship
  ([migration-gating: The ladder](./migration-gating.md#the-ladder)).
- **Permission UX and no update-disable warning.** For fresh installs, Chrome security, privacy, and
  UX review will iterate on a clear, narrow permission description (e.g., *"act as monetization
  provider"* / *"monitor time spent on any web page that supports web monetization"*) replacing
  *"Read and change your data on all websites"*. For existing installs updating from `<all_urls>` to
  `"monetization"`, **the plan is to trigger no permission warning that disables the extension on
  update** ([migration-overview: Risks](./migration-overview.md#risks)).
- **Tied to the link.** `chrome.monetization` sessions only fire while the `Monetization` Blink
  feature is enabled (note that promoting the API namespace to `stable` ahead of Blink I2S lets the
  updated extension probe for `chrome.monetization` cleanly before `relList.supports('monetization')`
  flips on).

**Open questions**

- **Check update-warning behaviour with the Extensions team:** verify that migrating an existing
  extension from `<all_urls>` (moved to `optional_host_permissions`) to `"monetization"` produces no
  disable-prompt warning on update — e.g., by ensuring `"monetization"` folds under the already-granted
  all-sites host permission (as `tabs` and `webNavigation` do) or carries no escalating warning on
  update.

---

# Phase 1 — Provider API

*This is Phase 1 in the [overview][phase-1].* Chrome owns `<link rel=monetization>` parsing,
SecureContext / Permissions-Policy / CSP `monetization-src` enforcement, Chrome Site Settings, and
document/visibility lifecycle; any extension with the `"monetization"` permission can act as the
monetization provider. With nothing left to do inside pages, the WM extension drops its static
content script and all-sites host permissions
([migration-native-vs-extension: Web Extension changes needed per step][nve-steps]).

## Sessions

Each active `<link rel=monetization>` element in a document has its own session
([Link type "monetization"][wm-link]). The `Session` dictionary carries:

- `sessionId` (`DOMString`) — opaque capability handle uniquely identifying this `<link>` session.
- `walletAddress` (`DOMString`) — resolved HTTPS URL from `<link href="...">`.
- `documentOrigin` (`DOMString`) — serialized security origin of the document (e.g.
  `"https://example.com"`); full URL path and query are omitted for privacy.
- `tabId` (`long`) — tab ID containing the document, or `-1` if not in a tab.
- `frameId` (`long`) — frame ID (`0` for the outermost main frame).
- `visible` (`boolean`) — whether the document is currently visible
  (`document.visibilityState === "visible"`).

Events and queries (public to any extension with the `"monetization"` permission):

- `onSessionStarted(session)` — fired when a valid `<link rel="monetization" href="...">` element
  connects (or its `href` changes) after passing SecureContext, Permissions-Policy, CSP
  `monetization-src`, and the site's `MONETIZATION` content setting.
- `onSessionStopped(sessionId)` — fired when the session ends because the element was removed, its
  `href`/`rel`/`disabled` attribute changed, or the document navigated away, was frozen in bfcache,
  or closed.
- `onSessionStateChanged({sessionId, visible})` — fired when the document's visibility state changes
  (e.g., switching tabs or minimizing the window), letting the extension pause or resume streaming.
- `getSessions(filter?)` — retrieves all active `Session`s (with optional `{tabId}` filter), for MV3
  service worker wakeups or opening the popup UI.

## Load and payment reports

Because Chrome does not issue eager wallet-address fetches for non-monetization users
([migration-monetization-link: `load` and `error`](./migration-monetization-link.md#load-and-error)),
and payment streaming stays in the extension during Phase 1, the provider reports both outcomes back
to Chrome using the opaque `sessionId` capability handle. Both methods are **public** to any
extension with the `"monetization"` permission (not allowlisted or temporary):

- `reportLoadResult(sessionId, success)` — reports whether the extension verified the session's
  `walletAddress` as a valid Open Payments endpoint; instructs Chrome to queue a `load` (`true`) or
  `error` (`false`) event on the `<link>` element. Chrome should guard per `sessionId` (e.g., first
  result wins) so multiple installed provider extensions cannot double-fire `load`/`error`.
- `reportPayment(sessionId, details)` — dispatches a bubbling `MonetizationEvent` on the session's
  `<link>` element ([migration-monetization-link: MonetizationEvent][link-event]), where `details`
  is `PaymentDetails`:
  - `amountSent` (`CurrencyAmount`: `{currency, value}`)
  - `incomingPayment` (`DOMString`) — incoming payment URL at the receiver
  - `walletAddress` (`DOMString?`) — optional canonical wallet address URL (defaults to the session's
    `walletAddress`).

Both methods fail if `sessionId` is invalid or expired.

**Open questions**

- Aligning the Phase 1 provider IDL (`onSessionStarted`/`onSessionStopped`/`onSessionStateChanged`,
  `reportLoadResult`, `reportPayment`) with the WICG Extensions API draft ([#655][i655], [#723][i723],
  [#762][i762]).
- Behaviour if multiple monetization provider extensions are installed at once (e.g., first-wins
  guard on `reportLoadResult`, or user-selectable active provider in future).

---

# Phase 2 (future) — Native payments and WebUI

*Future work, pending successful launch, user adoption, and feedback from Phase 1.* The sections
below capture the earlier design for moving wallet management, payment streaming, and
`chrome://monetization` into Chrome itself, gated behind a future `payments` switch.

## Native payments

*This is Step 3 — payments in the [overview][step-3].* Chrome holds the user's wallet and makes the
payments. The extension keeps its controls and UI and drives them through the API
([migration-native-vs-extension: Web Extension changes needed per step][nve-steps]).

### Payment events

- `onPayment(session)` — Chrome made a payment for this session; `getWallet` returns the new balance.
  It's in the spec ([`onPayment`][spec-onpayment]), ships behind the payments switch, and any extension with the
  `monetization` permission can listen to it.

Because `onPayment` exists only while the payments switch is on, the extension checks for it to learn whether
Chrome makes the payments
([#1487](https://github.com/interledger/web-monetization-extension/issues/1487);
[migration-native-vs-extension: Prerequisite for every hand-over][nve-prereq]).

### Wallet

All of this ships behind the payments switch. How Chrome holds the wallet and its keys is in
TBD migration-payment-engine: Keys and Open Payments ownership.

- `getWallet()` → `Wallet?` — the connected wallet and its balance, or `null` if there is none. It's in
  the spec ([`getWallet()`][spec-getwallet]); extensions with the permission and the
  `chrome://monetization` page can call it.
- `connectWallet({address, budget, renewMonthly})` → public key — starts connecting a wallet and returns
  the key to register with it.
- `finalizeWalletConnection()` → `Wallet` — finishes the connection once the user approves it at the
  wallet; fails with `tab_closed` if the user closes the consent tab
  (TBD migration-payment-engine: Wallet connection).
- `disconnectWallet()` — disconnects the wallet.

**Open questions**

- Whether extensions may call the three connection methods, or only the `chrome://monetization` page
  (TBD migration-user-control: The open decision;
  [#1485](https://github.com/interledger/web-monetization-extension/issues/1485)). Settled before the
  payments proposal.

### Spending controls

These keep the extension's controls working once Chrome pays: the [Sep 17 workshop][workshop] kept the
controls in the extension, going through the API. They ship behind the
payments switch, and extensions with the permission can call them; `updateBalance` may stay with the
`chrome://monetization` page (below).

- rate — sets how much Chrome pays over time.
- per-site rate — sets a different rate for one site.
- `pay` — makes a one-time payment to a site.
- `enable` / `disable` — turns paying on or off everywhere.
- `updateBalance` — adds funds to the wallet's grant.

Anything that starts spending, or spends more, needs a user gesture (`ExtensionFunction::user_gesture()`).
A click in the popup counts; `disable` needs none.

**Open questions**

- Speccing them in the Extensions API ([#723][i723]): the issue lists `setRate` (default and per-site),
  `pay`, `updateBalance` and `enable`/`disable`, leaves the names open, and waits on other work.
- What the rate method takes: an hourly rate, as the extension has, or a monthly budget, as Chrome's
  engine has. The [Sep 17 workshop][workshop] kept Chrome's budget for now; [#723][i723] is to define it
  (TBD migration-payment-engine: Rate and amount contract).
- Per-site rate: the [Sep 17 workshop][workshop] put it on this API, while
  [#740](https://github.com/WICG/webmonetization/pull/740) stores it as data on the site's permission.
- Who may call `updateBalance`: the extension if it may call the wallet connection methods
  ([Wallet](#wallet)), otherwise only the `chrome://monetization` page.

### Site permission

This lets the popup show and change a site's permission, the per-site version of `enable` / `disable`,
through a new `monetization` entry in Chromium's existing `chrome.contentSettings` API. The permission
itself is not part of this API. It ships behind the payments switch, and extensions with the
`contentSettings` permission can use it.

- `get` — whether the site is allowed, blocked or set to ask.
- `set` / `clear` — allows or blocks one site, as extensions already can for `camera`.

**Open questions**

- Whether the popup needs this, or links to Site Settings instead. `contentSettings` has an install
  warning, so the extension would have to ask for it when the popup first uses it.

---

## The WebUI page

*This is Step 4 — WebUI in the [overview][step-4].* These are only for Chrome's own
`chrome://monetization` page, and ship behind the payments switch.

- `querySessions(searchTerm)` — returns the history of past sessions.
- `clearData()` — clears the stored monetization data.

**Open questions**

- Whether extensions need the history. The extension plans to call `querySessions` for its popup and icon
  ([#1488](https://github.com/interledger/web-monetization-extension/issues/1488)); live sessions come from
  `getSessions` ([Sessions](#sessions)), and the history carries page URLs and titles, as browsing history
  does.
- Moving the page onto a Mojo page handler, which Android needs. That takes these methods and the
  wallet connection methods out of `chrome.monetization`
  (TBD migration-user-control).

---

# Access models

Who may call a method is set in `_api_features.json`. There are three options:

| Model | Used for | Notes |
|---|---|---|
| A. An allowlist of extension IDs | *(unused in Phase 1)* | Chrome does this only for its own and partners' extensions; [`new_api_proposal.md`][api-proposal] prefers public APIs |
| B. Public, for any extension with the `monetization` permission | **Phase 1:** all provider API events and functions (`onSessionStarted`, `onSessionStopped`, `onSessionStateChanged`, `getSessions`, `reportLoadResult`, `reportPayment`). **Phase 2 (future):** payment events and spending controls (with user gesture) | Clean public provider model replacing `<all_urls>`; relies on clear permission UX reviewed by Chrome Security, Privacy, UX, and Extensions |
| C. Only the `chrome://monetization` page | **Phase 2 (future):** wallet connection methods and WebUI history, unless extensions may call them | No third party to trust, but the extension then can't offer those controls (TBD migration-user-control) |

---

# Approval

New extension APIs follow [`extensions/docs/new_api_proposal.md`][api-proposal] and the
[WebExtensions Community Group][wecg] process, with a Chrome sponsor inside Google taking the launch
through Chrome's security, privacy, legal, UX, API review, and DevRel gates.

Approval comes in two phases:

1. **Phase 1 — Provider API.** Land the `[nodoc]` experimental API on pre-stable channels /
   `--enable-experimental-extension-apis` to validate end-to-end with the WM extension, complete
   Chrome security, privacy, UX (including permission UX), and Extensions team review, and promote
   the API to `stable` ahead of (or alongside) Blink's Intent-to-Ship so existing extensions can
   migrate before `relList.supports('monetization')` goes stable
   ([migration-overview: Phase 1][phase-1]).
2. **Phase 2 (future) — Native payments and WebUI.** Pending Phase 1 launch, adoption, and feedback,
   [Native payments](#native-payments) and [The WebUI page](#the-webui-page) go through a separate
   proposal behind a future `payments` switch, with spending controls finalized before shipping on
   stable.

[spec]: https://webmonetization.org/specification/extensions-api/
[wecg]: https://github.com/w3c/webextensions
[api-proposal]: https://chromium.googlesource.com/chromium/src/+/main/extensions/docs/new_api_proposal.md
[workshop]: https://docs.google.com/document/d/10ZCMIYPgnwujes7Wb-v2yB9RLekvBYwmRULzl9NG0iE/edit
[spec-getwallet]: https://webmonetization.org/specification/extensions-api/#getwallet
[wm-link]: https://webmonetization.org/specification/#link-type-monetization
[spec-onpayment]: https://webmonetization.org/specification/extensions-api/#onpayment
[link-event]: ./migration-monetization-link.md#monetizationevent
[nve-steps]: ./migration-native-vs-extension.md#web-extension-changes-needed-per-step
[nve-prereq]: ./migration-native-vs-extension.md#prerequisite-for-every-hand-over
[phase-1]: ./migration-overview.md#phase-1--monetization-provider-extension
[rick-sketch]: https://docs.google.com/document/d/1oFYCe4nHlJyktxIv44jPC5mgqQLVzs1CeK05sWSUM7k/edit
[i655]: https://github.com/WICG/webmonetization/issues/655
[i723]: https://github.com/WICG/webmonetization/issues/723
[i762]: https://github.com/WICG/webmonetization/issues/762
[step-3]: ./migration-overview.md#step-3--payments
[step-4]: ./migration-overview.md#step-4--webui
