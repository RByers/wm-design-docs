# The extension API surface — working notes

Companion to [migration-overview](./migration-overview.md).

This document describes `chrome.monetization`, the API the Web Monetization extension uses to hand its
work over to Chrome, one step at a time. Chrome's own `chrome://monetization` page uses the same API
(TBD migration-user-control).

The part of the API that extensions can use is specified in the [Web Monetization Extensions API][spec],
a WICG draft.

Each section says which feature switch it ships behind, observe or payments
([migration-gating: Terms](./migration-gating.md#terms)), and who may call it
([Access models](#access-models)), and ends with the questions still open about it. Everything is
tested with `ExtensionApiTest` browser tests, because web platform tests can't reach extension APIs.

---

# Prerequisites

These have to be in place before any of the API reaches users.

- **The permission.** An extension lists `"monetization"` in its manifest to use `chrome.monetization`.
  The permission becomes available on the stable channel once the observe switch first reaches opt-in users
  ([migration-gating: User opt-in](./migration-gating.md#user-opt-in)).
  The permission alone turns nothing on: each method and event also waits for its feature.
- **No install warning.** Some permissions come with a warning Chrome shows the user, such as "Read
  your browsing history". If an extension update adds such a permission, Chrome switches the
  extension off until the user accepts it, and many users never do. The extension gets this API
  through an update, so `monetization` must have no warning, or the hand-over would switch the
  extension off for those users ([migration-overview: Risks](./migration-overview.md#risks)). The CL
  that defines the permission lists it among those with no warning (`skip` in
  `PermissionsTest.PermissionMessages`).
- **Tied to the link.** `chrome.monetization` exists only while the `Monetization` feature, which turns
  on the `<link>`, is on. The first CL adds that check to every part of the API
  ([migration-gating: Notes](./migration-gating.md#notes)).

**Open questions**

- Whether Chrome's launch review lets `monetization` have no warning. If it wants one, we ask that it
  fold into the "Read and change all your data on all websites" warning the extension's users accepted
  at install, as `tabs` and `webNavigation` do. The update then shows them nothing new.

---

# Observing sessions

*This is Step 2 — observe in the [overview][step-2].* Chrome tells the extension when a session starts,
stops, pauses or resumes. The extension still makes the payments and reports each one through the API,
and Chrome fires the page's `MonetizationEvent` ([Payment reports](#payment-reports)). With nothing left
to do inside pages, the extension drops its content script and its access to all sites
([migration-native-vs-extension: Web Extension changes needed per step][nve-steps]).

## Sessions

Each monetization `<link>` on a page has its own session ([Link type "monetization"][wm-link]). The
[`Session`][spec-session] each call passes names it by `tabId`, `frameId`, `sessionId` and the
`walletAddress` it pays to. The calls below tell the extension which pages are being monetized, in place
of its content script. They ship behind the observe switch, and any extension with the `monetization` permission can
use them.

- `onStarted(session)` — monetization turned on for the link: the session became active for the first
  time, and the extension starts paying ([`onStarted`][spec-onstarted], [#655][i655]).
- `onStopped(session)` — the session ended ([`onStopped`][spec-onstopped],
  [Link type "monetization"][wm-link]), for example because the tab closed or the page removed its
  `<link>`.
- `onPaused(session)` / `onResumed(session)` — *proposed here*, for the pause in [#762][i762]. Something
  the session needs, such as the page being visible, went away or came back, and the extension stops or
  resumes paying. The session keeps its `sessionId`.
- `getSessions({tabId})` — *proposed here.* Returns the sessions running right now, for the extension's
  background worker, which loses what it collected from events whenever Chrome stops it.

**Open questions**

- When a session starts and ends. Proposed on [#762][i762]: a session pauses instead of ending while
  one of its conditions fails, such as the page being hidden or the user's permission withdrawn;
  [#741][i741] still reads that permission once, when the link loads.
- Whether the events are per session, per document or per tab ([#655][i655]). The spec gives each session
  its own pair today, and the only reply on the issue argues for keeping it.
- Whether `Session` carries the receiver's resolved wallet address, which the extension pays with
  (asset code and scale, auth server); Chrome has already fetched it ([#655][i655]).
- The type of `sessionId`: the spec has `long`, 32 bits, while Chromium keeps a 64-bit id and the
  extension uses UUID strings (issue to file).
- Adding `getSessions` (issue to file).

## Payment reports

The extension still makes the payments at this step, but without its content script it can't fire
`MonetizationEvent` on the page. Instead it tells Chrome about each payment, and Chrome fires the event.
Together with the link and sessions, this is the first state we can ship, the one the link's
Intent-to-Ship covers ([migration-overview: The first shippable state][first-shippable];
[#1484](https://github.com/interledger/web-monetization-extension/issues/1484)). It ships behind the observe switch,
and only the Web Monetization extension can call it: no other extension should be able to tell a page
that money moved.

- `reportPayment(sessionId, amountSent, incomingPayment)` — fires `MonetizationEvent` with these values
  on the session's link ([migration-monetization-link: MonetizationEvent][link-event]). It fails if the
  session is unknown or in another frame, or if Chrome is already making the payments itself.

It is removed once the payments switch is cleaned up; until then, turning that switch off hands paying
back to the extension, which needs it again.

**Open questions**

- Private or public: Rick Byers' [provider-extension sketch][rick-sketch] makes it public for any
  extension that acts as a monetization provider.
- Kept out of the spec, as a private method in the Chromium proposal ([#723][i723]).

---

# Native payments

*This is Step 3 — payments in the [overview][step-3].* Chrome holds the user's wallet and makes the
payments. The extension keeps its controls and UI and drives them through the API
([migration-native-vs-extension: Web Extension changes needed per step][nve-steps]).

## Payment events

- `onPayment(session)` — Chrome made a payment for this session; `getWallet` returns the new balance.
  It's in the spec ([`onPayment`][spec-onpayment]), ships behind the payments switch, and any extension with the
  `monetization` permission can listen to it.

Because `onPayment` exists only while the payments switch is on, the extension checks for it to learn whether
Chrome makes the payments
([#1487](https://github.com/interledger/web-monetization-extension/issues/1487);
[migration-native-vs-extension: Prerequisite for every hand-over][nve-prereq]).

## Wallet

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

## Spending controls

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

## Site permission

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

# The WebUI page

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
| A. An allowlist of extension IDs | `reportPayment` | Chrome does this only for its own and partners' extensions; [`new_api_proposal.md`][api-proposal] prefers public APIs |
| B. Public, for any extension with the `monetization` permission | sessions, payment events, the controls (with a user gesture) | depends on the WebExtensions Community Group accepting a third-party extension that controls payments |
| C. Only the `chrome://monetization` page | the wallet connection methods, unless extensions may call them | no third party to trust, but the extension then can't offer those controls (TBD migration-user-control) |

---

# Approval

New extension APIs follow [`extensions/docs/new_api_proposal.md`][api-proposal]. As outside proposers,
Igalia and Interledger raise the API in the [WebExtensions Community Group][wecg] and find a sponsoring
browser: a vendor committed to implementing it soon, which for Chrome means a sponsor inside Google,
found through `extension-api-reviews@chromium.org`. A formal proposal then goes to the community group,
and once the browser vendors agree, the Chrome sponsor takes it through Chrome's launch reviews
(security, privacy, legal, API review and DevRel), typically four to six weeks. Code lands only after the
proposal is approved ([migration-gating: Off](./migration-gating.md#off)).

Approval comes in two rounds:

1. **The link, and the extension's move onto it.** Chrome handles the monetization link under its own
   Blink review ([migration-monetization-link](./migration-monetization-link.md)), and the extension stops watching pages: [Observing sessions](#observing-sessions) is
   the first proposal. Its code lands behind the observe switch once approved and ships with the link's
   Intent-to-Ship, as the first shippable state
   ([migration-overview: The first shippable state][first-shippable]).
2. **Everything else, for now.** [Native payments](#native-payments) and the
   [WebUI page](#the-webui-page)'s calls are the second proposal, behind the payments switch. The spending
   controls have to be final before that switch ships: once something reaches the stable channel without
   a gate, it can't be changed.

[spec]: https://webmonetization.org/specification/extensions-api/
[wecg]: https://github.com/w3c/webextensions
[api-proposal]: https://chromium.googlesource.com/chromium/src/+/main/extensions/docs/new_api_proposal.md
[workshop]: https://docs.google.com/document/d/10ZCMIYPgnwujes7Wb-v2yB9RLekvBYwmRULzl9NG0iE/edit
[spec-getwallet]: https://webmonetization.org/specification/extensions-api/#getwallet
[spec-onstarted]: https://webmonetization.org/specification/extensions-api/#onstarted
[spec-onstopped]: https://webmonetization.org/specification/extensions-api/#onstopped
[wm-link]: https://webmonetization.org/specification/#link-type-monetization
[spec-session]: https://webmonetization.org/specification/extensions-api/#session
[spec-onpayment]: https://webmonetization.org/specification/extensions-api/#onpayment
[link-event]: ./migration-monetization-link.md#monetizationevent
[nve-steps]: ./migration-native-vs-extension.md#web-extension-changes-needed-per-step
[nve-prereq]: ./migration-native-vs-extension.md#prerequisite-for-every-hand-over
[first-shippable]: ./migration-overview.md#the-first-shippable-state
[rick-sketch]: https://docs.google.com/document/d/1oFYCe4nHlJyktxIv44jPC5mgqQLVzs1CeK05sWSUM7k/edit
[i655]: https://github.com/WICG/webmonetization/issues/655
[i723]: https://github.com/WICG/webmonetization/issues/723
[i741]: https://github.com/WICG/webmonetization/pull/741
[i762]: https://github.com/WICG/webmonetization/issues/762
[step-2]: ./migration-overview.md#step-2--observe
[step-3]: ./migration-overview.md#step-3--payments
[step-4]: ./migration-overview.md#step-4--webui
