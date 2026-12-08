# Web Monetization: Chromium Rollout Plan

**Phase 1 prototype** [CL 8631954](https://chromium-review.googlesource.com/c/chromium/src/+/8631954)
([extension branch](https://github.com/interledger/web-monetization-extension/compare/main...RByers:web-monetization-extension:mp-extension-api),
[provider sketch](https://docs.google.com/document/d/1oFYCe4nHlJyktxIv44jPC5mgqQLVzs1CeK05sWSUM7k/edit)) ·
**Phase 2 (future) native prototype** [CL 4930834](https://chromium-review.googlesource.com/c/chromium/src/+/4930834) · **Spec**
[webmonetization.org/specification](https://webmonetization.org/specification/) · **Tracking bug**
[crbug/1031476](https://crbug.com/1031476) · **Chrome Status**
[Web Monetization](https://chromestatus.com/feature/4917148755689472) · **Extension**
[interledger/web-monetization-extension](https://github.com/interledger/web-monetization-extension)

**Goal:** bring Web Monetization to Chromium in two phases without disrupting existing extension users:

- **Phase 1 — Monetization provider extension:** ship `<link rel=monetization>`, its events,
  WebDriver automation, CSP (`monetization-src`), Permissions-Policy, and Chrome Site Settings wired
  to a lower-level, public `chrome.monetization` provider API. Wallet verification, Open Payments,
  budgeting, and UI stay in the extension, keeping the most contentious and privacy-sensitive logic
  out of the browser while letting the WM extension drop `<all_urls>` host permissions and content
  scripts in favour of a narrow `"monetization"` ("act as monetization provider") permission.
- **Phase 2 (future) — Native payment engine and WebUI:** pending successful launch, user adoption,
  and feedback from Phase 1, move wallet management, Open Payments streaming, and
  `chrome://monetization` into Chrome itself (building on the earlier prototype CL 4930834).

The two phases are not mutually exclusive: Phase 1 is the complete, shippable initial milestone, and
keeps Phase 2's spending, wallet-connection, and control-plane decisions off the critical path.

The extension yields before Chrome ships the web-exposed feature to stable, not after. It ships an
update that conditionally uses `chrome.monetization` when present and falls back to its existing
polyfill otherwise; we promote the extension API to stable ahead of (or alongside) Blink's
Intent-to-Ship so existing users never break
([migration-native-vs-extension](./migration-native-vs-extension.md)).

---

# Surfaces

A **surface** is the work grouped by who approves it: a web-exposed change goes to Blink API owners, a
new extension API through the Extensions API proposal process. One capability can need work on several
surfaces at once. Each entry names what the surface covers and who signs it off.

## Monetization link

- **What:** `<link rel=monetization>` handling and its events (`load`, `error`, `MonetizationEvent`,
  `onmonetization`), Permissions-Policy (`monetization`), and WebDriver automation (modeled on the
  [Digital Credentials automation spec](https://www.w3.org/TR/digital-credentials/#automated-testing))
  so the web-exposed surface is testable via WPT. Wallet verification is delegated to the provider
  extension via `reportLoadResult` rather than Chrome issuing eager fetches for non-users.
- **Approval:** Blink API owners, 3 LGTMs — the full Blink launch: Intent-to-Prototype and Ship, plus
  TAG review, a spec (including the automation section), WPT, cross-vendor signals, and ChromeStatus
  Privacy, Security, and Enterprise reviews. No origin trial: the extension's usage data answers the
  experimentation questions at Ship. Irreversible once shipped, as anything Blink ships is.
- **Detail:** [migration-monetization-link](./migration-monetization-link.md).

## CSP directive

- **What:** the `monetization-src` directive (with fallback to `default-src`) — parsing and
  enforcement in the renderer and network service so strict-CSP sites (`default-src 'self'` / `'none'`)
  are protected against HTML-injected `<link rel=monetization>` tags and cannot be broken retroactively
  later.
- **Approval:** CSP owners for the implementation, Blink API owners under the Phase 1 Intent-to-Ship
  chain. **Hard requirement for Phase 1 I2S**: because `monetization-src` falls back to `default-src`,
  adding it after shipping `<link rel=monetization>` would be a breaking change for sites with strict
  `default-src` policies. Upstream spec PRs go to W3C WebAppSec (CSP) and WHATWG (Fetch), but if those
  PRs lag, Blink API owners can approve shipping based on PRs or the monkey-patch spec text.
- **Detail:** TBD migration-csp.

## Extension API

- **What:** `chrome.monetization` — in **Phase 1**, a public provider API (`onSessionStarted`,
  `onSessionStopped`, `onSessionStateChanged`, `getSessions`, `reportLoadResult`, `reportPayment`)
  allowing any extension with the `"monetization"` ("act as monetization provider") permission to back
  `<link rel=monetization>` without host permissions or content scripts. In **Phase 2 (future)**,
  optional wallet-management and spending-control methods.
- **Approval:** lands experimentally (`[nodoc]`, pre-stable / `--enable-experimental-extension-apis`)
  for end-to-end validation with the WM extension, then completes Chrome Security, Privacy, Legal,
  UX (including extension permission UX), and Extensions team review to promote to stable ahead of
  or alongside Blink's Intent-to-Ship (plus WECG engagement as appropriate).
- **Detail:** [migration-extension-api](./migration-extension-api.md).

## Permission

- **What:** the user's per-site setting — the `MONETIZATION` content setting and Site Settings UI,
  modeled on `PAYMENT_HANDLER` (allow/block per site and globally). Expected to be **on by default**
  (ultimately gated by whether the user installed a provider extension), subject to iteration during
  Chrome Privacy review (e.g., defaulting to prompt-per-site when third-party cookies are disabled).
  `navigator.permissions.query({name: "monetization"})` can expose this state if retained in spec.
- **Approval:** Permissions owners, with Chrome Privacy, Security, and UX, notifying
  `permissions-core@`. Internal UI/setting review; any web-exposed Permissions API name ships under
  the Phase 1 Intent-to-Ship.
- **Detail:** TBD migration-permission.

## Payment engine *(Phase 2 — future)*

- **What:** everything that moves money natively in Chrome — keys, credentials, the Open Payments
  client, wallet connection, and the paying loop. Deferred past Phase 1 pending successful Phase 1
  launch, user adoption, and feedback. Grant management (top-up, one-time grant vs recurring-only) is
  the same control open as `addFunds` ([migration-extension-api](./migration-extension-api.md)).
- **Approval:** internal Chrome code, but not an ordinary owners review — its Mojo interface is pinned
  to IPC security owners, so the usual chain cannot approve it alone.
- **Detail:** TBD migration-payment-engine.

## User control *(Phase 2 — future)*

- **What:** Chrome's native control UI at `chrome://monetization`: wallet connection, budget and rate
  management, session history. Deferred to Phase 2 (future).
- **Approval:** Chrome product and UX, with security and privacy. Internal only; no external body.
- **Detail:** TBD migration-user-control.

---

# Reaching users

Phase 1 follows Chromium's standard feature progression rather than introducing a custom
`chrome://flags` opt-in entry for end users ([migration-gating: The ladder](./migration-gating.md#the-ladder)):
Blink APIs start at `status: "test"` with `.tentative` WPTs, upgrade to `status: "experimental"` once
the experimental extension API works end-to-end (usable on pre-stable channels or with
`--enable-experimental-extension-apis`), and ship to `status: "stable"` only after Intent-to-Ship
approval.

Who may *call* `chrome.monetization` is gated by channel in `_permission_features.json` (and nothing
happens on any path until a user installs a monetization provider extension and connects a wallet).
To avoid breaking existing extensions when Blink sets `status: "stable"`, the extension API is
promoted to stable channels **ahead of (or at the same time as)** the Blink Intent-to-Ship, after
the updated WM extension has rolled out.

What has to be true before a surface ships to stable users:

| Surface | Phase | Prerequisite |
|---|---|---|
| Monetization link, WebDriver automation, CSP, Permissions-Policy | Phase 1 | Blink I2S (TAG, vendor signals, security/privacy/enterprise), non-tentative WPTs, updated extension rolled out, extension API promoted to stable |
| Provider Extension API (`chrome.monetization`) | Phase 1 | Chrome security, privacy, UX (permission string), and Extensions team approval |
| Permission / Site Settings | Phase 1 | Permissions & privacy review (confirming default-on vs. prompt policy) |
| Payment engine, native control UI | Phase 2 (future) | Successful Phase 1 launch, user adoption, and feedback; spending & control-plane decisions settled |

---

# Steps

## Phase 1 — Monetization provider extension

The implementation and launch sequence for Phase 1. Everything builds toward one end-to-end
shippable state where Chrome owns `<link rel=monetization>`, policy enforcement, site settings, and
session/visibility lifecycle, and any extension with the `"monetization"` permission can act as the
monetization provider without host permissions or content scripts.

1. **Blink web-exposed API entrypoints.** Land `<link rel=monetization>`, `relList.supports('monetization')`,
   `MonetizationEvent`, `MonetizationCurrencyAmount`, and `onmonetization` behind a `status: "test"`
   `RuntimeEnabledFeature` (`Monetization`), covered by basic `.tentative` WPT IDL tests.
2. **WebDriver automation.** Add an automation section to the Web Monetization spec (modeled on the
   [Digital Credentials spec](https://www.w3.org/TR/digital-credentials/#automated-testing)) and wire
   it up in Chromium so WPTs can exercise the full web-exposed API surface end-to-end. Hard
   requirement before I2S.
3. **CSP and Permissions-Policy integration.** Land `monetization-src` (falling back to `default-src`)
   and Permissions-Policy `monetization` (default `'self'`), tested by additional WPTs. Hard
   requirement before I2S; if upstream WebAppSec/WHATWG spec PRs lag, Blink API owners can approve
   shipping based on PRs or the monkey-patch spec text.
4. **Chrome permissions / Site Settings UI.** Add the `MONETIZATION` content setting and Site
   Settings UI (modeled on payment handlers, allowing users to enable/disable monetization per site).
   Expected to be on by default (gated by installing a provider extension), with room to iterate in
   privacy review (e.g., prompt-per-site when third-party cookies are disabled). Covered by Chromium
   browser tests.
5. **Update the Web Monetization extension.** Ship a conditional update to the WM extension supporting
   the new `chrome.monetization` provider API when present and falling back to its existing polyfill
   otherwise, moving `<all_urls>` to optional host permissions so Chrome installs with the native API
   need no content script or all-sites access
   ([migration-native-vs-extension](./migration-native-vs-extension.md#web-extension-changes-needed-per-step)).
6. **Experimental extension API and end-to-end validation.** Land the `[nodoc]` `chrome.monetization`
   provider API on pre-stable channels / `--enable-experimental-extension-apis` (not yet exposed on
   Chrome stable), covered by `ExtensionApiTest` browser tests and validated end-to-end with the WM
   extension. Upgrade the Blink `Monetization` feature to `status: "experimental"` here once
   end-to-end monetization works.
7. **Chrome security, privacy, and UX review.** Complete internal reviews — in particular iterating on
   the extension permission UX so users clearly understand the access granted (e.g., *"monitor time
   spent on any web page that supports web monetization"*), and verifying with the Extensions team
   that updating existing WM extension installs triggers **no** disable-prompt permission warning
   ([Risks](#risks)).
8. **Promote extension API to stable channels.** Work with the Extensions team to enable
   `chrome.monetization` on stable channels ahead of (or alongside) Blink's Intent-to-Ship, so
   existing extensions can switch onto the native provider API before `relList.supports('monetization')`
   turns true on stable.
9. **Blink Intent-to-Ship.** File TAG review and vendor signals well ahead of ship, complete public
   security, privacy, and enterprise reviews, and on 3 LGTMs land the CL setting `status: "stable"`
   and removing `.tentative` from the WPTs.

---

## Phase 2 (future) — Native payments and WebUI

*Future work, pending successful launch, user adoption, and feedback from Phase 1.* These steps build
on Phase 1 if and when wallet management, payment streaming, and native UI move into Chrome itself
(starting from the earlier prototype CL 4930834).

### Step 3 — payments

Chrome takes over everything that touches money. Wallet management first, then the paying loop.

**Wallet management.** Keys, connection, and the Open Payments grant.

- **Wallet methods.** `chrome.monetization` gains `connectWallet`, `finalizeWalletConnection`,
  `disconnectWallet` — WebUI-only in CL 4930834. `getWallet` comes with them and
  reaches extensions too. Who may call them is the Phase 2 open decision, binding here, not at Step 4: only
  `chrome://monetization`, or the extension API too, probably behind a user activation requirement.
- **Grants.** Top-up, one-time grant, and budget change ride that same decision
  (TBD migration-payment-engine: Grants).
- **Rate.** The extension meters an hourly rate; native meters a monthly budget target.
  Those are different promises, not a unit mismatch
  (TBD migration-payment-engine: Rate and amount contract).

**Payment streaming.** The paying loop and `onPayment`. The extension retires its engine and stops
reporting payments. Who decides how much and how often is still open: if the meter stays
extension-side, the API has to expose `pay()` — which one-time payments also need.

The extension stops paying on `if (chrome.monetization.onPayment)` — existence, not a firing.
The event stays absent until streaming
([migration-native-vs-extension](./migration-native-vs-extension.md)).

Internal review; the Mojo interface is pinned to IPC security owners, and the wallet methods re-enter
the extension API proposal.

### Step 4 — WebUI

Chrome has its own control UI at `chrome://monetization` — the only one on Android, and the only one for
users without the extension.

The decision taken at Step 3 settles whether it is *also* the only place a user can connect a wallet or
change a budget or rate — the operations that authorize or change spending. If it is, the extension's UI
can show status but cannot offer those controls, and has to send the user here for them. Until that
settles the extension keeps its UI as it is, which makes this the one step where it may give up nothing
at all.

Internal review; no external body.

---

# Risks

Things with no owner or no lever. The technical gaps are in the surface documents.

**Spec upstreaming and `load`/`error` semantics.** The WM spec marks its "Link type" section a monkey
patch for HTML and its CSP section (`monetization-src` and the Fetch destination) as destined for CSP
and Fetch. We should submit upstream PRs to WHATWG and W3C WebAppSec, though Blink API owners can
approve shipping based on open PRs or monkey-patch spec text if those bodies move slowly. Open spec
issues also include what `load` reports ([#344](https://github.com/WICG/webmonetization/issues/344)),
where events fire for HTTP `Link:` headers ([#343](https://github.com/WICG/webmonetization/issues/343)),
and reconciling the Privacy Considerations text in [#741](https://github.com/WICG/webmonetization/pull/741)
with provider-reported `load`/`error` ([migration-monetization-link: `load` and `error`](./migration-monetization-link.md#load-and-error)).
The `onmonetization` IDL has landed ([PR 697](https://github.com/WICG/webmonetization/pull/697)), and
[#724](https://github.com/WICG/webmonetization/pull/724) covers the link lifecycle.

**The extension's update rollout and permission warning.** Promoting `chrome.monetization` to stable
ahead of (or alongside) Blink's `status: "stable"` prevents breakage once the updated extension has
reached users, but the Web Store paces the update rollout and users who never update are a long tail:
with today's un-updated release, enabling `relList.supports('monetization')` drops its polyfill so a
monetized page gets `load`/`error` twice and no `monetization` event at all
([migration-native-vs-extension: Prerequisite for every hand-over](./migration-native-vs-extension.md#prerequisite-for-every-hand-over)).
The rollout is silent only if the update triggers **no** extension-disable permission warning: the plan
is to have no such warning on update (we need to confirm with the Extensions team how migrating from
`<all_urls>` to `"monetization"` / `optional_host_permissions` behaves on existing installs, even if
fresh installs show a narrower provider permission warning;
[migration-extension-api: Prerequisites](./migration-extension-api.md#prerequisites)).

# Out of scope

**Android — deferred.** Chrome for Android phones ships no extensions, so the migration half of this
document has nothing to attach to there: no dual path, no feature detection, no hand-over. The
upstreaming half applies to the engine, which has no desktop-only dependency, but not to user control:
`chrome://monetization` is built for desktop only and reaches the browser through the extension API's
WebUI context, which Android phones do not compile, and the permission prompt has no Android icon.
Moving the page onto a Mojo page handler is the one Android prerequisite the desktop plan takes on,
since it also removes the WebUI-only members from the extension API proposal
(TBD migration-user-control); the Android build of the page, its prompt
icon and Site Settings entry, an entry from Android Settings, key registration without an extension
and a visibility pause wait.

It is also the case with no extension in the picture at all, which makes it the clearest view of the end
state and of what a browser-only Web Monetization looks like. That is worth reading once the prototype is
upstreamed and the shape is visible, not designed around now.
