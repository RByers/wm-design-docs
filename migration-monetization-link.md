# The monetization link surface — working notes

Sketch, not a finished document. Companion to
[migration-overview](./migration-overview.md).

This surface is the **monetization link**: `<link rel=monetization>` and what a page uses to declare
it, detect it, and observe it, plus the Permissions-Policy token that decides which frames may use it.

The pieces, each a section below. All of them land in Phase 1:

- the `Monetization` runtime feature — starts at `status: "test"`, then `"experimental"` once
  working end-to-end, then `"stable"` at I2S
- `relList.supports('monetization')` — feature detection
- `load` and `error` on the `<link>` — wallet-address verification reported by the provider extension
- `MonetizationEvent` — the interface (dispatched in Phase 1 via `chrome.monetization.reportPayment`,
  and in future Phase 2 by Chrome's native engine)
- `onmonetization` — the event handler
- the link lifecycle — when a payment session starts and stops (including bfcache freeze)
- the Permissions-Policy `monetization` token
- WebDriver automation — hard requirement for I2S so WPTs cover the full web-exposed surface

Two nearby APIs are reviewed by separate owners: `monetization-src` is the CSP directive that
restricts allowed wallet URLs (also a **hard requirement for Phase 1 I2S**; TBD migration-csp), and
the `MONETIZATION` site setting / optional `navigator.permissions.query({name: "monetization"})`
(TBD migration-permission).

The Phase 1 prototype is [CL 8631954](https://chromium-review.googlesource.com/c/chromium/src/+/8631954)
(superseding the web-facing pieces of the earlier full-native prototype
[CL 4930834](https://chromium-review.googlesource.com/c/chromium/src/+/4930834)).

Applies to everything below:

- All of it ships together in Phase 1 ([migration-overview](./migration-overview.md#steps)).
- Approval is Blink API owners, 3 LGTMs, under the `Monetization` Intent-to-Ship chain.
- The spec's "Link type" section — the keyword, the `load`/`error` triggers, the lifecycle — is a
  monkey patch for HTML, so that text ends up WHATWG's (if upstream PRs lag, API owners can approve
  shipping based on open PRs or the monkey-patch spec).

---

# Prerequisites

The `Monetization` runtime feature starts at `status: "test"` (superseding
[CL 8359628](https://chromium-review.googlesource.com/c/chromium/src/+/8359628)'s no-`status`
starting point) so basic `.tentative` WPTs run directly without a separate `VirtualTestSuites` entry
([migration-gating: The ladder](./migration-gating.md#the-ladder)). Once the experimental
`chrome.monetization` provider API is wired up and working end-to-end with the extension,
`Monetization` upgrades to `status: "experimental"` (with `blink::features::kMonetization` listed in
`content_switch_dependent_feature_overrides.cc` so browser-side `MonetizationService` binding
follows `--enable-experimental-web-platform-features`). At Intent-to-Ship it moves to
`status: "stable"` and WPTs drop `.tentative`. `renderer/platform` OWNERS review the feature entry,
or any API owner by its per-file rule; the `onmonetization` CL, `core/dom` OWNERS.

---

# `relList.supports('monetization')`

**Spec** — defined. "Checking if Web Monetization is supported" tells authors to call `supports()` with
the keyword. The keyword itself is defined in the monkey-patched section, and is not registered as a link
relation anywhere yet — [WICG/webmonetization#503](https://github.com/WICG/webmonetization/issues/503) is
open on that, blocked on a stable spec reference. Spec-side work; nothing in Chromium waits on it.

**Do** — add `monetization` to the link supported tokens under the runtime feature, in
`RelList::ValidateTokenValue` (`rel_list.cc`). Keep the check out of the token set beside it: that set is a
`DEFINE_STATIC_LOCAL`, fixed for the process, and Blink reads a Blink feature per execution context
([migration-gating: Notes](./migration-gating.md#notes)). The prototype puts the check inside that set. Nothing else on this surface has to land first.
[CL 8359696](https://chromium-review.googlesource.com/c/chromium/src/+/8359696), with the tests below.

**Order** — today's un-updated WM extension bails out of its polyfill as soon as
`relList.supports('monetization')` is true, so `Monetization` stays off on stable until the updated
WM extension has rolled out and `chrome.monetization` is promoted to stable ahead of (or alongside)
Blink's Intent-to-Ship ([migration-native-vs-extension](./migration-native-vs-extension.md)).

**Test** — `.tentative` WPTs asserting `supports('monetization')` is true, running directly under
`status: "test"` (no `VirtualTestSuites` entry needed just to enable `Monetization`) and dropping
`.tentative` at Intent-to-Ship. `compression-dictionary`, another token in that set, has a WPT of
the same shape (`fetch/compression-dictionary/dictionary-fetch-with-link-element.tentative.https.html`).

The shared keyword table (`external/wpt/html/semantics/rellist-feature-detection.html`) is the eventual
home. It covers the link types HTML defines and every engine runs it, so `monetization` can move there
once the keyword is registered, and listing it there before then only fails the engines that do not have
it.

---

# `load` and `error`

**Spec** — defined, with triggers: fire `load` at the element on success, `error` otherwise; in the
monkey-patched section, so that text ends up WHATWG's.

Defined is not settled. [#344](https://github.com/WICG/webmonetization/issues/344) asks whether `load`
fires once the wallet address is merely well-formed or once the fetch and parse have finished.
[#343](https://github.com/WICG/webmonetization/issues/343) asks where the events fire for a link given as
an HTTP `Link:` header, where there is no element to fire at and `error` collides with `window.onerror`.
Both have been open since 2023.

**Design choice (provider-reported, not browser-fetched):** An earlier version of this plan proposed
having Chrome eagerly fetch and parse every `<link rel=monetization>` wallet address JSON in the
browser for *every* visitor so that `load`/`error` would never reveal whether a visitor has a wallet
([#741](https://github.com/WICG/webmonetization/pull/741), [#502](https://github.com/WICG/webmonetization/issues/502)).
However, issuing eager cross-origin wallet fetches (leaking every visitor's IP and `Origin`, plus
network overhead) for the >99% of Chrome users who do not use Web Monetization is unacceptable from a
privacy and performance standpoint. Conversely, revealing wallet presence on a site where the user
has explicitly installed a provider extension and allowed monetization is far more acceptable, since
`MonetizationEvent` already reveals payment capability on that site anyway.

Accordingly, **Phase 1 delegates wallet verification to the provider extension** via
`chrome.monetization.reportLoadResult(sessionId, success)` (without delaying the document's `load`
event):

- **Privacy boundary:** If no provider extension is installed, or if the user blocks monetization for
  a site in Site Settings, Chrome never notifies an extension and neither `load` nor `error` fires —
  keeping opted-out and non-monetization users completely indistinguishable and incurring zero network
  traffic. When a user has disconnected or paused their wallet, the extension can likewise skip
  fetching and reporting so sites only see `load`/`error` when the user actively enables payments.
- **Spec follow-up:** The normative line in [#741](https://github.com/WICG/webmonetization/pull/741)
  requiring `load` to fire independently of permission/wallet state will need to be reconciled with
  this provider-gated model (and this choice also partially addresses [#502](https://github.com/WICG/webmonetization/issues/502)).
- **CSP redirect caveat:** Blink enforces `monetization-src` pre-request on `<link href>` before
  notifying the extension; any subsequent HTTP redirects occur inside the extension's fetch and are
  not subject to page CSP post-request checks.

**Do** — in Blink (`MonetizationSession`), fire `error` immediately for invalid/non-HTTPS `href`
URLs, enforce SecureContext, Permissions-Policy, and CSP `monetization-src`, then notify the browser
(`CreateSession`). When the provider extension calls `reportLoadResult(sessionId, success)` (guarded
per `sessionId` so multiple installed providers cannot double-fire), queue a networking task to
dispatch `load` or `error` on the `<link>` element.

**Test** — covered via **WebDriver automation** WPTs (simulating provider load success, load failure,
and blocked/no-provider states) plus `ExtensionApiTest` browser tests covering `reportLoadResult` and
Site Settings blocking.

---

# `MonetizationEvent`

**Spec** — defined, with IDL. The current attributes are `amountSent`, `incomingPayment` and
`walletAddress`; `amount`, `assetCode`, `assetScale`, `receipt` and — since
[PR 520](https://github.com/WICG/webmonetization/pull/520) landed on 2026-09-15 — `paymentPointer` are
marked deprecated, and [#733](https://github.com/WICG/webmonetization/issues/733) is to remove them.
[PR 744](https://github.com/WICG/webmonetization/pull/744) specifies how the constructor turns the init
dictionary's amount into the attribute's interface.

**Do** — land `MonetizationEvent` and `MonetizationCurrencyAmount` in Phase 1 under
`RuntimeEnabled=Monetization`. The event carries the current attributes (`amountSent`,
`incomingPayment`, `walletAddress`) and none of the deprecated ones. `amountSent`'s type is the
second interface (`monetization_currency_amount.idl`: Window-visible, no constructor, `currency` and
`value`). The constructor init is `MonetizationEventInit`, whose `amountSent` is a
`PaymentCurrencyAmount` dictionary — allowed on dictionaries, not the same type as the attribute. In
Phase 1, `MonetizationSession::OnPayment` dispatches the event when the provider extension calls
`chrome.monetization.reportPayment` (or via WebDriver automation in WPT).

**Ship `walletAddress`, not `paymentPointer`.** CL 8631954 already uses `walletAddress`; the earlier
CL 4930834 prototype still had deprecated `paymentPointer`.

**Keep the constructor exposed.** Specified in [PR 744](https://github.com/WICG/webmonetization/pull/744)
and useful for tests and fallback polyfills.

**Test** — WPTs for the interface, constructor reflection, and bubbling dispatched events (via
WebDriver automation, `.tentative` until I2S), plus `ExtensionApiTest` coverage for `reportPayment`.
*(In future Phase 2, native-engine browser tests will additionally verify `amountSent` uses Open
Payments `receiveAmount` in the receiver's asset rather than CL 4930834's sender-debit bug.)*

---

# `onmonetization`

**Spec** — specified in [PR 697](https://github.com/WICG/webmonetization/pull/697): `onmonetization` on a
`partial interface mixin GlobalEventHandlers`, as both an event handler IDL attribute and a content
attribute, on all elements, `Document` and `Window`. Nothing outstanding spec-side. Extending that mixin
from another spec is routine — `global_event_handlers.idl` already carries Pointer Events and Selection
API the same way.

**Do** — both handler forms, under `Monetization` and its Intent, as a CL of their own: every handler in
`global_event_handlers.idl` is gated on the feature of its event (`OverscrollGestures`,
`CSSScrollSnapChangeEvent`), and `MonetizationEvent` is already under `Monetization`. The mixin's reach
is what API owners will ask about; bubbling element events get `GlobalEventHandlers` handlers
(`onscrollend`, `onscrollsnapchange`), and `monetization` bubbles. If the objection comes at
Intent-to-Ship, a `RuntimeEnabled` name of its own on the member splits it then, in one line. Splitting
it late costs the extension nothing: the polyfill already guards on `'onmonetization' in document` to
avoid shadowing Chrome's accessor, and that guard is the probe a feature of its own would need
([migration-native-vs-extension](./migration-native-vs-extension.md)).

- `[RuntimeEnabled=Monetization] attribute EventHandler onmonetization;` in `global_event_handlers.idl`
  → `el.onmonetization`, and a property on every element, document and window in Chrome
- a name in `html_attribute_names.json5` plus a row in the attribute-to-event table in `html_element.cc`
  → `<link onmonetization="…">`; the rows there carry no feature check and need none — the attribute
  binds a listener for an event that fires only under the feature

The event type itself needs nothing: `event_type_names.json5` registers it, so
`addEventListener('monetization', …)` already works.

**Test** — WPT for both forms, handler bound above the `<link>` so a link-scoped implementation fails.

---

# Link lifecycle

**Spec** — in review. [#724](https://github.com/WICG/webmonetization/pull/724) closes
[#698](https://github.com/WICG/webmonetization/issues/698). Its 2026-10-07 revision (`7b8be16`) takes up our
review of 2026-10-01: a link has one *associated payment session* or null; the type gets its own
fetch-and-process algorithm that stops that session before running HTML's default one, so every trigger —
an `href` that no longer parses included — stops first; a response is ignored once a newer fetch became
appropriate; the session stops when the element stops creating a "monetization" link or being
browsing-context connected (`rel` and `href` removal). `disabled` only makes the setup steps return false;
its conformance in HTML is [#755](https://github.com/WICG/webmonetization/issues/755). That session starts
when the wallet address JSON parses, immediately before `load` — under
[#741](https://github.com/WICG/webmonetization/pull/741), after `load` is queued and only if the permission
is granted. Left: the "cannot navigate" step was dropped, so only the flows draft ends the sessions of a
document that stops being fully active; a failed response still starts a session (the "Otherwise" binds to
the session-limit step; #741 fixes it); the flows draft still carries its own re-process rule, which Michael
will adjust separately.

**Do** — re-run processing on `rel`, `href`, and `disabled`, stopping the previous payment session
and starting a new one (as well as stopping on element removal, navigation, bfcache freeze, or
document close). Visible as `onSessionStopped` / `onSessionStarted` to the provider extension and
`load`/`error` firing on the new value; `disabled` behaves as removal so re-enabling starts fresh.

`HTMLLinkElement` holds one `LinkResource` in `link_` and re-enters through `Process()` — a
`LinkStyle` for a stylesheet link, a `MonetizationSession` (directly inheriting `LinkResource` in
CL 8631954) for this one. Resetting the session's Mojo receiver at the top of `Process()`, on
`OwnerRemoved()`, and when `disabled` is toggled cleanly stops the old session on the browser side
(CL 8631954 already handles `disabled` in `html_link_element.cc`).

**Test** — per attribute (`rel`, `href`, `disabled`), removal, and bfcache freeze: covered via
WebDriver WPTs and `ExtensionApiTest` browser tests.

**Note** — while `disabled` is set the extension keeps adding up what it would have paid, then sends the
whole amount once the attribute is removed. #698 records that as a bug on its side, so it is not the
reference for `disabled`.

---

# Permissions-Policy `monetization` token

**Spec** — defined. "Permissions Policy integration" declares a policy-controlled feature named
`monetization`, default allowlist `'self'`.

**Approval** — Blink as usual, plus the Permissions-Policy owners for the code, a different set again.

**Do** — one entry in
`services/network/public/cpp/permissions_policy/permissions_policy_features.json5`, carrying
`depends_on: ["Monetization"]` so the token appears and disappears with this surface's feature. Nothing
hands over; an extension cannot add Permissions-Policy tokens.

**Test** — expectation updates and WPTs. With `status: "test"`, the token appears in default
`webexposed/feature-policy-features-expected.txt` and `isolated-permissions-policy` expectations
while remaining absent from `virtual/stable/webexposed/feature-policy-features-expected.txt` until
Intent-to-Ship.

**Not the site setting, despite the name.** Same shape as `payment`: `Permissions-Policy: monetization=()`
blocks a frame whatever the user configured in Site Settings, and blocking a site in Site Settings
prevents sessions whatever the policy allows. `MonetizationServiceImpl::CreateSession` enforces both.

---

# WebDriver automation

**Hard requirement for Phase 1 Intent-to-Ship.** Because Phase 1 delegates wallet verification and
payment dispatch to a provider extension (which WPTs cannot install), the Web Monetization spec needs
an automated testing section modeled on the
[Digital Credentials automated testing spec](https://www.w3.org/TR/digital-credentials/#automated-testing),
wired up via WebDriver in Chromium.

This allows WPTs (marked `.tentative` until I2S) to simulate a monetization provider end-to-end —
inspecting active sessions, triggering `load`/`error` results, and dispatching `MonetizationEvent`s —
covering the entire web-exposed surface without requiring browser-specific tests.

---

# Parity testing

Per-CL tests sit with each piece above. Parity across the hand-over belongs to no CL, and nothing verifies
it on either side today: one page driven against both implementations — extension-only, native-only, and
both installed with detection active — asserting the same events in the same order with the same payloads.
The both-installed run is what catches double dispatch and the polyfill's all-or-nothing bail.

Little to inherit. The prototype's own tests are `monetization_event_test.cc`, which no `BUILD.gn`
references, so it never runs; a case in `privacy_page_index_test.ts`; and an expectation row in
`content_security_policy_test.cc`. The token's appearances in the feature-policy expectations and the
isolated-permissions-policy WPT are enumeration lists, not behaviour tests.
