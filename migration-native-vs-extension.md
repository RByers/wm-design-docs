# The prototype and the extension, compared

Companion to [migration-overview](./migration-overview.md). The surface documents cover Chromium's
side one review body at a time. This one compares the two implementations and says what each difference
demands: where they agree there is nothing to do, where one side is missing something it gets built, and
where they diverge it gets settled — by a CL or by a conversation, noted with each. The surface
documents carry the code evidence.

The **Phase 1 prototype** ([CL 8631954](https://chromium-review.googlesource.com/c/chromium/src/+/8631954))
keeps all Open Payments, wallet, budgeting, and UI logic in the extension and connects it to Chrome
via the public `chrome.monetization` provider API. The earlier **native prototype**
([CL 4930834](https://chromium-review.googlesource.com/c/chromium/src/+/4930834)) implements the
entire payment engine and `chrome://monetization` UI inside Chromium; the payment-engine gaps and
divergences below are bypassed in Phase 1 and apply to **Phase 2 (future)** (pending Phase 1 launch,
user adoption, and feedback). Where a point is about what ships rather than what a CL does today, it
says Chrome; "native" is the Chromium side in either state.

It does everything in the browser: Blink handles the link, a browser-process Open Payments engine pays,
credentials live in an encrypted database, and `chrome://monetization` is the UI. The extension does the
same jobs from a MAIN-world polyfill, an isolated-world content script and an MV3 service worker, with
Ed25519 keys in `storage.local` and its own popup. Every difference below follows from that split.

---

# Where they agree

Feature detection — `relList.supports('monetization')`, which is how a page asks whether the browser
handles monetization links at all — and the `MonetizationEvent` a page receives on each payment. The
prototype exposes both, the extension polyfills both.

---

# Gaps

**Only the extension has it.** *Note: in Phase 1, the extension keeps all wallet, Open Payments,
budgeting, and UI logic, so only the web-facing items (`MonetizationCurrencyAmount`,
`onmonetization`) apply to Phase 1; the payment-engine and wallet gaps below apply to **Phase 2
(future)** before native payments would retire them.*

- **`MonetizationCurrencyAmount` on `amountSent`.** WebIDL forbids a dictionary as an attribute type, so
  the spec cannot switch to `PaymentCurrencyAmount`
  ([issue 501](https://github.com/interledger/web-monetization-extension/issues/501)). The prototype
  already exposes the interface (`monetization_currency_amount.idl`), Window-visible, no constructor. The
  polyfill landed it in [PR 1469](https://github.com/interledger/web-monetization-extension/pull/1469);
  the yielding version still has to reach users.
- **The `onmonetization` event handler**, which lets a page listen without `addEventListener` — as an
  inline `onmonetization="…"` attribute and as an IDL property. Build both; specified, unimplemented.
- **A `monetization` entry in `chrome.contentSettings`**, the conventional way an extension reads and
  sets a content setting, so the popup can show and change a site's permission. Either build it with
  payments, or agree the popup links to Site Settings instead
  ([migration-extension-api: Site permission](./migration-extension-api.md#site-permission)).
- **Automated key registration** — registering the browser's public key with the user's wallet without
  the user pasting it by hand. Either build it, or agree the extension keeps driving its own `keyAutoAdd`
  flow.
- **Structured error codes** from the browser's wallet flow, against the set the extension already models
  and shows the user. Build them.
- **Open Payments `quote.create`.** Once per session, before the first payment — not before
  every tick. The wallet is the only party that knows whether a debit is payable (fees and the
  path to the receiver). A quote asks that without moving or holding money; later outgoing
  payments send only a `debitAmount`, not the quote id. The number that comes back on a
  too-small quote is `minSendAmount` (`_findMinSendAmount` in `paymentSession.ts`), a floor in the sender's
  scale. The first payment is `max(rate-derived integer, minSendAmount)` (`start` in
  `paymentManager.ts`); later ticks pay in multiples of it (`getPayableAmount`), with no further quote.
  The quote itself is `createPaymentQuote` in `paymentSession.ts`. The prototype requests quote access on
  the grant (`OpenPaymentsFetcher::CreateOutgoingPaymentGrantBody`) but never creates one, so the first
  outgoing payment is the probe — and any failure other than a 403 with "Inactive Token" is
  `RevokeCredentials()`. Build it.
- **One-time pay.** The popup sends a user-chosen amount (`PAY_WEBSITE` → `payOneTime`). It spends an
  existing grant (prefers recurring), not a grant type. The prototype has no `pay` in `monetization.idl`
  and no WebUI form. Distinct from the streaming loop. Settled 2026-09-17: `pay` goes on the extension
  API, gesture-gated — the extension asks, the engine sends from the grant already approved; a WebUI
  form follows only if the page finds a place for one
  ([Workshop I notes](https://docs.google.com/document/d/10ZCMIYPgnwujes7Wb-v2yB9RLekvBYwmRULzl9NG0iE/edit);
  [migration-extension-api: Spending controls](./migration-extension-api.md#spending-controls);
  TBD migration-payment-engine: Where the paying loop lives).
  Until `pay` exists, the extension disables the popup form once `if (chrome.monetization.onPayment)`
  is true.
- **One-time grant and top-up.** The extension stores `recurringGrant` and `oneTimeGrant`; out of
  funds, `addFunds` creates another grant on the same key — recurring replaces recurring, one-time
  can sit beside recurring. Not a third way to pay a site. The prototype is
  `connectWallet(..., renewMonthly)` only. Who drives top-up — WebUI or `addFunds` under the control
  open — is not settled ([migration-extension-api](./migration-extension-api.md)).
- **User-set rate after connect.** The extension edits `rateOfPay` in the popup; defaults come from
  fetched tables (`BUDGET_RECOMMENDATIONS_URL`, `EXCHANGE_RATES_URL`). The prototype sets budget at
  connect only (`monetization_connect_wallet_dialog.ts`: default `'10'`) and has no post-connect rate
  UI. Per-site overrides stay For discussion below.

**Only Chromium ships them.** They arrive new; nothing hands over for them.

- **Permissions-Policy `monetization`.** A site declares which frames may monetize. An extension
  could honour the token itself — parse the header and `allow` attributes, skip frames that are out
  — and has not: not prioritized, and not worth the work when native will do it.
- **CSP `monetization-src`.** Restricts where a wallet address may be fetched from. An extension
  cannot add a directive to Blink's table. The fetch is from the service worker, so page CSP never
  sees the request, and Chrome ignores a name it does not know.
- **Per-site setting** (`MONETIZATION` content setting). Modeled on `PAYMENT_HANDLER` in Phase 1
  (allow/block per site in Site Settings, likely **on by default** since the user installed a
  provider extension, subject to Chrome Privacy review — e.g., prompt-per-site when third-party
  cookies are disabled). The extension never had a Chrome-level per-site setting (`enabled` is
  global). Detail: TBD migration-permission.

---

# Where they diverge

Both implement it, differently. *In Phase 1, payment streaming, rates, grants, cross-currency, and
UI stay in the extension, so the "For discussion" items below are bypassed in Phase 1 and apply to
**Phase 2 (future)**.*

**Web-facing behaviour (Phase 1 & Phase 2).**

- `load` and `error`. In Phase 1, Chrome does not eagerly fetch wallet addresses for non-users
  (avoiding privacy leakage and network overhead for >99% of users); instead the provider extension
  verifies the wallet endpoint and calls `chrome.monetization.reportLoadResult(sessionId, success)`
  ([migration-monetization-link: `load` and `error`](./migration-monetization-link.md#load-and-error)).
- `MonetizationEvent.amountSent`. Always "how much the sender sent" in the **receiver's** currency.
  In Phase 1 the extension passes Open Payments `receiveAmount` via `reportPayment`. *(Phase 2
  future: CL 4930834 had a bug labelling the sender's debit amount with the site's currency, which
  must be fixed if native payments are upstreamed.)*
- Link lifecycle (`rel`, `href`, `disabled`, removal, bfcache freeze). CL 8631954 stops and restarts
  the session cleanly on attribute changes and `disabled` ([migration-monetization-link: Link lifecycle](./migration-monetization-link.md#link-lifecycle)); CL 4930834 did not.

**For discussion *(Phase 2 — future)*.** Design choices, not bugs; each only needs to be settled
before a future Phase 2 native payment engine hands over. Rate, per-site rates, grants,
cross-currency, visibility and pause-all would need to be settled before native payments hand over;
grant continuation and session identity do not. No review thread will surface them, which is why they
are the easiest items here to postpone indefinitely.

- **Rate.** The extension meters an hourly rate, the prototype a monthly budget target. Which promise
  should the user get? Multiplying hourly by hours in a 30-day month gives native a number that
  pays at the same per-second pace **while a session is open**. It is not a conversion of the
  promise: the user who set $0.60/hour meant spend-while-reading, not "empty $432 this month."
  Native only reaches that monthly total if a session runs the whole month. The extension
  spends the user's hourly rate (`rateOfPay` — set at connect, editable in the popup) for each
  hour a monetized page is open. Native takes a monthly number, divides by a 30-day month, and
  pays at that per-second rate while sessions exist. Users who already have `rateOfPay` still
  need a stored value for native at Step 3, or their spend changes when Chrome starts paying.
  Default connect values: what Chrome should suggest when a user connects a wallet, settled on what
  serves that user rather than on what either implementation already does. The extension fetches
  [budget-suggestions](https://github.com/interledger/web-monetization-budget-suggestions), the
  prototype hardcodes `'10'`. A formula, bundled data or no default at all are all open; depending on
  a third-party table needs its own justification, the same question as FX.
- **Interval clock.** When the next tick starts. The extension resets the timer when it kicks off
  the outgoing payment (`start` and `checkAndPayContinuously` in `paymentManager.ts`) — network time sits
  inside the period.
  The prototype reschedules only after the request finishes (`OnPaymentProcessed`,
  `monetization_service_impl.cc`) — period plus RTT. A slow wallet pays less often natively.
  Distinct from visibility pause: this is a live session, every tick.
- **Per-site rates.** Only the extension has them, keyed by hostname wildcard. Port them, or drop them
  and record that as a known regression?
- **Grants and top-up.** Who manages money once native holds the key: WebUI recurring-only, or
  `addFunds` / `updateBudget` so the extension chooses grant shape? Off the Step 3 minimum. User
  activation. Budget or currency change: the extension issues a new grant on the same key; native
  `disconnectWallet` + connect regenerates the key (`connectWallet` generates a fresh pair).
- **Cross-currency.** The prototype never compares the two assets. A mismatch can zero the receive
  amount and revoke the wallet. The extension's browser-side FX fetch (`EXCHANGE_RATES_URL`, plus a
  hardcoded MMAON rate) only seeds min-send and USD defaults; that is not a Chrome dependency.
  Detect and back off, or also port the FX seed?
- **Grant continuation.** The extension finishes by redirect, the prototype polls. Whether the wallets
  people use support polling is a fact to establish rather than a preference to settle.
- **Session identity.** In Phase 1, Chrome supplies an opaque `DOMString` `sessionId` capability
  handle; if Phase 2 adds native session history, reconcile `requestId` vs. `sessionId`.
- **Pause-all.** The extension's global `enabled` / `TOGGLE_PAYMENTS` stops every site; native has no
  equivalent — only the per-origin content setting. WebUI, `chrome.monetization.disable()`, or hide
  the control and deep-link. Not the visibility pause below.
- **Visibility pause.** The extension pauses a hidden document's timer (`pause` in
  `paymentManager.ts`) and, on return or a same-page `reload()`, waits out the last interval
  (`preventOverpaying`, `paymentManager.ts`) — one payment per interval, however often the tab hides.
  The prototype has no visibility handling: nothing in its monetization code reads document visibility,
  and a session lives until its context is destroyed, so a hidden document keeps being paid. Whether
  Chrome pauses, and how it avoids paying again on every return, is open; if it stops and restarts, the
  next payment has to wait until the previous interval would have ended.

---

# Prerequisite for every hand-over

The updated extension needs to ship and reach users before Chrome enables `Monetization` on stable
(and `chrome.monetization` is promoted to stable ahead of or alongside Blink's Intent-to-Ship so the
hand-over happens cleanly in one step).

Today's un-updated extension's detection is all-or-nothing, and split across worlds:

- `content/polyfill.ts` returns early, on its first statement, when `relList.supports('monetization')` is true, dropping the
  whole polyfill: the `MonetizationEvent` class, the `__wm_ext_monetization` bridge that dispatches it,
  and `onmonetization` on `HTMLElement`, `Window` and `Document` (in `content/polyfill.ts`).
- `load` and `error` dispatch from the isolated-world content script
  (`dispatchLoadEvent` in `content/services/monetizationLinkManager.ts`), which never reads `relList.supports`.

So if Blink enabled `relList.supports('monetization')` on stable before an install had updated (or
without `chrome.monetization` available on stable), the extension would stop firing payment events
and keep dispatching `load`/`error`.

That early return was written as double-install protection — its comment reads "already patched" — so
treating it as native detection is a reinterpretation rather than an extension of intent.

**Fix:** probe for the provider API (`chrome.monetization?.onSessionStarted`) for Phase 1, keeping
the fallback polyfill and DOM observer active whenever `chrome.monetization` is absent (and guarding
`onmonetization` with `'onmonetization' in document` so the polyfill never shadows Chrome's accessor).

| The extension asks | Check | Phase |
|---|---|---|
| Does Chrome provide the Phase 1 provider API? | `chrome.monetization?.onSessionStarted` exists | Phase 1 |
| Does Chrome define the handler? | `'onmonetization' in document` | Fallback guard (when polyfilling) |
| Is Chrome paying natively? | `chrome.monetization?.onPayment` exists | Phase 2 (future) |

`onPayment` is checked for existence, not waited on: the extension's loop can send before Chrome's
first event, and the owner is chosen once, at session start
([migration-extension-api: Payment events](./migration-extension-api.md#payment-events)). It stays
absent throughout Phase 1.

Then wait for the updated extension release to reach users before Blink ships `status: "stable"`
([migration-overview: Risks](./migration-overview.md#risks)).

---

# Web Extension changes needed per step

What the updated extension ships in Phase 1 (and in a future Phase 2). See the prototype extension
branch
[`RByers:web-monetization-extension:mp-extension-api`](https://github.com/interledger/web-monetization-extension/compare/main...RByers:web-monetization-extension:mp-extension-api).

**Phase 1 — Monetization provider extension**

- When `chrome.monetization?.onSessionStarted` exists:
  - Consume `chrome.monetization.onSessionStarted`, `onSessionStopped`, `onSessionStateChanged`, and
    `getSessions` instead of `documentObserver` and content-script DOM/visibility tracking.
  - Keep Open Payments wallet verification, budgeting, rate controls, and payment streaming in the
    extension.
  - Report wallet-endpoint verification via `chrome.monetization.reportLoadResult(sessionId, success)`
    (skipping fetch/reporting when the user's wallet is disconnected or paused so sites cannot
    fingerprint paused users).
  - Report each payment via `chrome.monetization.reportPayment(sessionId, details)` so Chrome fires
    `MonetizationEvent`.
- When `chrome.monetization` is absent (older Chrome or non-Chrome browsers):
  - Keep the existing DOM observer and polyfill path, guarding `onmonetization` with
    `'onmonetization' in document` and constructing Chrome's `MonetizationEvent` if already defined.
- Manifest and permission migration (Chrome build):
  - Add `"monetization"` to `permissions` and move `<all_urls>` to `optional_host_permissions`,
    registering content scripts dynamically via `scripting.registerContentScripts` only when
    `chrome.monetization?.onSessionStarted` is absent.
  - New installs on supported Chrome see only the narrow `"monetization"` provider permission (no
    all-sites warning); existing installs keep their stored optional host grant if running an older
    Chrome (`PermissionsManager::GetBoundedExtensionDesiredPermissions`). **Check with the Extensions
    team** that updating from `<all_urls>` to `"monetization"` triggers **no** extension-disable
    warning on existing installs (the plan is to have no such warning;
    [migration-extension-api: Prerequisites](./migration-extension-api.md#prerequisites)).
  - The optional all-sites declaration can be removed once `minimum_chrome_version` passes Phase 1's
    shipping milestone. Key auto-add keeps the wallet-provider hosts it registers per provider.

**Phase 2 (future) — Native payments (Step 3)**

- Do not initialize Payment Manager (or any sessions for that matter) when
  `if (chrome.monetization.onPayment)` indicates that Chromium does it by itself.
- Stop reporting payments; Chrome pays and fires `MonetizationEvent` itself.
- Drive connect / disconnect through `connectWallet` / `finalizeWalletConnection` /
  `disconnectWallet`, or deep-link to `chrome://monetization` if those stay WebUI-only.
- Grant update and out-of-funds: `addFunds` / `updateBudget` if the control open keeps them,
  or link to Chrome UI.
- Refresh the popup balance from `onPayment` and `getWallet`.
- Send one-time pay through `pay`; until it exists, disable `PAY_WEBSITE` and show why.
- Disable custom / per-site rates and show why, unless native has them. That capability is
  For discussion above.
