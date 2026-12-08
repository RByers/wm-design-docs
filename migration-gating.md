# Gating: how a feature gets enabled

The Web Monetization plan ([migration-overview](./migration-overview.md)) ships in two phases:
**Phase 1** wires `<link rel=monetization>` to a public provider extension API
([CL 8631954](https://chromium-review.googlesource.com/c/chromium/src/+/8631954)), and **Phase 2
(future)** moves payments and WebUI into Chrome (earlier prototype [CL 4930834][cl-4930834]). This
document describes how features progress from `test` and experimental to shipped, how the extension
detects hand-over, and what disabling a feature does not reach or undo. The surface documents say
what each CL must carry; [Each feature's path](#each-features-path) links them.

---

# Terms

- **CL, landing** — a change list, Chromium's unit of code review; it lands when it merges.
- **surface, step** — the overview's terms. A surface is the work grouped by who approves it, one
  document each. A step is one job the extension does today that moves into Chrome behind a feature
  (below) ([migration-overview: Surfaces](./migration-overview.md#surfaces),
  [Steps](./migration-overview.md#steps)).
- **extension, native, extension API** — the Web Monetization extension implements the specification
  today. Native is the same functionality implemented in Chrome itself. The extension API is
  `chrome.monetization`, through which the extension talks to Chrome once Chrome takes a job over. A
  **hand-over** is the moment one job moves from the extension to Chrome.
- **payment session** — the active period for a `<link rel=monetization>` element. In Phase 1, it
  begins once the link passes SecureContext, Permissions-Policy, CSP `monetization-src`, and site
  settings (notifying the provider extension via `onSessionStarted`) and ends when the link changes
  or is removed, or the document navigates, freezes in bfcache, or closes.
- **Finch** — Google's server-side feature configuration. It can enable a feature for a percentage
  of users, which is a Finch rollout, or switch it off, which is a kill switch
  ([What disabling does not reach or undo](#what-disabling-does-not-reach-or-undo)).
- **feature** — one switchable part of the plan. Every feature has a `base::Feature`, Chromium's
  on/off switch, which `--enable-features`, Chrome's flags page and Finch can set. A feature is
  either a Blink feature or a browser feature (below).
- **Blink feature** — a feature declared in `runtime_enabled_features.json5`, the feature list of
  Blink, the renderer; Chromium calls it a Blink runtime feature. The entry gives two switches. The
  **Blink flag** is read by Blink code. The generated `base::Feature`, `blink::features::kX`, is read
  by browser code.
  Overriding the `base::Feature` also sets the Blink flag, never the reverse. `Monetization` is the
  plan's Blink feature; it gates the Phase 1 web-exposed surface
  ([Notes](#notes)).
- **browser feature** — a feature declared with `BASE_FEATURE` alone, with no
  `runtime_enabled_features.json5` entry, so its `base::Feature` is its only switch; browser and
  Blink code can both read it.
- **dependent feature** — a browser feature that acts on what `Monetization` produces; in **Phase 2
  (future)**, `payments` gates the native payment engine and `chrome://monetization`
  ([The features](#the-features)).
- **web-exposed** — a change a web page can observe, such as a new API, element behaviour or event.
- **Intent-to-Prototype, Intent-to-Ship** — the blink-dev emails that gate landing and shipping a
  web-exposed change; the first is an FYI, the second needs three API owners' approval
  ([Which rungs a feature takes](#which-rungs-a-feature-takes)).
- **rung, the ladder** — the standard Chromium progression from `test` (`status: "test"`), to
  `experimental` (`status: "experimental"` + experimental extension API on pre-stable /
  `--enable-experimental-extension-apis`), to `shipped` (extension API promoted to `stable`, then
  Blink `status: "stable"` after Intent-to-Ship). The plan takes no origin trial and no custom
  `chrome://flags` opt-in entry for end users.
- **experimental flags** — Chromium's existing `chrome://flags/#enable-experimental-web-platform-features`
  for Blink features at `status: "experimental"`, and `chrome://flags/#extension-apis`
  (`--enable-experimental-extension-apis`) for experimental extension APIs.
- **waterfall** — enabling on trunk and letting it reach stable through canary, dev and beta.
- **probe** — a check the extension makes to see whether Chrome is doing a job yet
  ([Feature detection](#feature-detection-in-the-extension)).

---

# The features

In **Phase 1**, gating stays simple:

- **`Monetization`** (Blink runtime feature, generating `blink::features::kMonetization`) is the
  root feature for the entire Phase 1 web-exposed surface: `<link rel=monetization>`,
  `relList.supports('monetization')`, `MonetizationEvent`, `onmonetization`, Permissions-Policy
  `monetization`, CSP `monetization-src`, and the browser-side `MonetizationService` binder.
  Shipping `monetization-src` under Phase 1 (rather than deferring it behind a separate network
  flag) avoids a retroactive breaking change for sites with strict `default-src` CSP policies
  ([migration-overview: CSP directive](./migration-overview.md#csp-directive)).
- **`chrome.monetization` (Phase 1 provider API)** is gated separately by release channel in
  `_permission_features.json` (marked `[nodoc]` while experimental, promoted to `stable` ahead of
  or alongside Blink's Intent-to-Ship). Sessions only fire while `Monetization` is enabled, so
  promoting the extension API namespace to `stable` first does not expose any web-facing behaviour
  until Blink ships `status: "stable"`.

A piece of `Monetization` that cannot ship with the rest can still be split into a Blink feature of
its own in one line — for example `onmonetization` if API owners object at Intent-to-Ship, or a
Permissions API name if spec text lags
([migration-monetization-link: onmonetization][link-onmonetization]).

**Phase 2 (future):** if native payments and `chrome://monetization` move into Chrome later, they
sit behind a separate `payments` browser feature (declared via `BASE_FEATURE` and tied to
`Monetization` via `feature_flag` + `requires_delegated_availability_check`, as described in
[Notes](#notes)), so Phase 2 can move on its own schedule without affecting Phase 1.

---

# The ladder

Phase 1 follows Chromium's standard feature progression rather than adding a custom `chrome://flags`
opt-in entry for end users (which would violate Chromium's
[`flag_expiry.md`][flag-expiry] guidance against depending on expiring flags and would put opt-in
users outside Finch kill-switch reach).

| Rung | What turns it on | In code |
|---|---|---|
| Test | WPT / web tests only; off for all users unless `--enable-features=Monetization` | `status: "test"` on `Monetization` in `runtime_enabled_features.json5`; WPTs marked `.tentative` ([Test](#test)) |
| Experimental | pre-stable channel or `--enable-experimental-web-platform-features` + `--enable-experimental-extension-apis` | `status: "experimental"` on `Monetization` + `content_switch_dependent_feature_overrides.cc` line for `kMonetization`; extension API `[nodoc]` on pre-stable (`trunk`/`canary`/`dev`) ([Experimental](#experimental)) |
| Shipped (Extension API → Blink) | on everywhere: extension API promoted to `stable` first (or together), then Blink `status: "stable"` after I2S | `_permission_features.json` channel set to `stable`, then `status: "stable"` on `Monetization` by waterfall and `.tentative` removed from WPTs; `kMonetization` remains as a Finch kill switch until cleanup ([Shipped](#shipped)) |

### Test

Web-exposed Blink entrypoints (link handling, `relList.supports`, `MonetizationEvent`,
`onmonetization`, Permissions-Policy, CSP `monetization-src`, and WebDriver automation) land behind
`status: "test"`. This keeps the feature completely off for users while allowing `.tentative` WPTs
to run directly without a dedicated `VirtualTestSuites` entry just to enable the flag.

### Experimental

The `chrome.monetization` provider API lands experimentally (`[nodoc]`, gated to pre-stable channels
or `--enable-experimental-extension-apis`, not exposed on Chrome stable) so it can be validated
end-to-end with the updated WM extension and tested via `ExtensionApiTest`.

Once end-to-end monetization works with the extension, `Monetization` upgrades to
`status: "experimental"`. Because `--enable-experimental-web-platform-features` sets only the Blink
flag and leaves `blink::features::kMonetization` off by default, `kMonetization` is also added to
`content_switch_dependent_feature_overrides.cc` so browser-side `MonetizationService` binding turns
on alongside the Blink flag ([Notes](#notes)). Early testers can try the full Phase 1 flow on
pre-stable Chrome channels or by enabling the experimental flags.

### Shipped

After Chrome security, privacy, legal, and UX reviews complete (including permission UX review),
shipping happens in two coordinated steps:

1. **Promote `chrome.monetization` to `stable` channels** (with the Extensions team) ahead of, or at
   the same time as, Blink's Intent-to-Ship — once the updated WM extension has rolled out. This
   ensures existing WM extension users switch cleanly onto `chrome.monetization` before
   `relList.supports('monetization')` becomes true on stable.
2. **Blink Intent-to-Ship:** after TAG review, vendor signals, public security/privacy/enterprise
   reviews, and 3 API-owner LGTMs, set `Monetization` to `status: "stable"` (shipping by waterfall,
   not a Finch rollout, per [`flag_guarding_guidelines.md`][flag-guarding]) and drop `.tentative`
   from WPTs.

### Which rungs a feature takes

- **Web-exposed features (`Monetization`, including CSP `monetization-src` and Permissions-Policy)**
  climb `test` → `experimental` → `shipped` via Intent-to-Ship and waterfall rollout.
- **Extension APIs (`chrome.monetization`)** progress by release channel in
  `_permission_features.json` (`trunk`/pre-stable experimental → `stable` after Chrome launch
  reviews), with no Blink Intent-to-Ship of their own.
- **Phase 2 (future) native payments (`payments` browser feature)** will use a `BASE_FEATURE`
  (off → experimental/pre-stable → shipped by waterfall) once Phase 1 has launched and Phase 2 is
  scoped.

### Each feature's path

| Feature | Phase | Declared as | Progression | Surface doc |
|---|---|---|---|---|
| `Monetization` (link, events, Permissions-Policy, CSP `monetization-src`) | Phase 1 | Blink runtime feature (`kMonetization`) | `test` → `experimental` → `stable` (I2S waterfall) | [migration-monetization-link](./migration-monetization-link.md#prerequisites) |
| `chrome.monetization` provider API | Phase 1 | Extension API + `_permission_features.json` channel | `[nodoc]` experimental (pre-stable / `--enable-experimental-extension-apis`) → `stable` (ahead of / with I2S) | [migration-extension-api](./migration-extension-api.md#phase-1--provider-api) |
| `payments` (native engine & WebUI) | Phase 2 (future) | browser `BASE_FEATURE`, read via `feature_flag` ([Notes](#notes)) | off → experimental → shipped | [migration-extension-api](./migration-extension-api.md#native-payments), TBD migration-payment-engine, TBD migration-user-control |

---

# Feature detection in the extension

Detection runs one way: the extension probes Chrome, and Chrome never checks for the extension.

In **Phase 1**, the extension needs a single primary probe: checking whether
`chrome.monetization?.onSessionStarted` exists. When it does, the extension consumes Chrome's
session/visibility events, calls `reportLoadResult` and `reportPayment`, and skips registering its
content script. When `chrome.monetization` is absent (older Chrome or non-Chrome browsers), the
extension falls back to its existing DOM observer and polyfill — guarding `onmonetization` with
`'onmonetization' in document` so it never shadows Chrome's accessor.

In **Phase 2 (future)**, the extension probes `chrome.monetization?.onPayment` to detect when Chrome
takes over payment streaming itself.

The full probe table and extension changes are in
[migration-native-vs-extension](./migration-native-vs-extension.md).

---

# What disabling does not reach or undo

The Finch kill switch switches `blink::features::kMonetization` off without a Chrome update (only a
Google owner can activate it). Because a command-line switch takes precedence over Finch
(`base/feature_list.h`), the kill switch does not reach developers who explicitly passed
`--enable-features=Monetization` or turned on `#enable-experimental-web-platform-features`. Once
`Monetization` ships to `status: "stable"`, the kill switch reaches every standard user (unlike a
custom `chrome://flags` opt-in entry, which would have bypassed Finch).

In **Phase 2 (future)**, disabling a native payments feature would stop gated code while leaving
stored credentials and live Open Payments grants behind (TBD migration-payment-engine).

---

# Notes

Any code reads a `base::Feature` with `base::FeatureList::IsEnabled`. Blink code reads a Blink
feature with `RuntimeEnabledFeatures::XEnabled(context)`, or with `[RuntimeEnabled=X]` in IDL, and
never with `IsEnabled`: a `base::Feature` sees the experimental flag only if it is on the list
described below ([Experimental](#experimental), [RuntimeEnabledFeatures.md][rte-features]).

By default the Blink flag of a Blink feature takes the state of its `base::Feature` whenever that
`base::Feature` is enabled or overridden. That is how `--enable-features` and Finch reach Blink.
`blink::features::kMonetization` is therefore `Monetization`'s kill switch.

`content/public/common/content_switch_dependent_feature_overrides.cc` is the list of
`base::Feature`s that command-line switches override. Every entry under the experimental flag turns
one on ([Experimental](#experimental)). The plan lists `blink::features::kMonetization`
under the experimental flag, as the experimental entries `JavaScriptImportText`,
`GlobalPrivacyControlTest` and `SpecCompliantXmlMimeTypes` already are. The line is needed because
the `MonetizationService` binder checks `kMonetization`, as defense in depth against a renderer that
asks for the service with the feature off. The list's overrides are registered after
`--enable-features` and before Finch's (`RegisterExtraFeatureOverrides` in
`components/variations/service/variations_field_trial_creator.cc`). The first override of a feature
wins (`base/feature_list.h`). So the kill switch does not reach `kMonetization` for a user with the
experimental flag on
([What disabling does not reach or undo](#what-disabling-does-not-reach-or-undo)).

With `status: "test"`, web tests and `.tentative` WPTs run with `Monetization` enabled automatically
(without needing a `VirtualTestSuites` entry), while `virtual/stable` runs with
`--stable-release-mode` so the feature remains hidden on stable expectations until Intent-to-Ship.

**Phase 2 (future) browser feature mechanics:** if a separate `payments` browser feature is added in
Phase 2, it can be declared via `BASE_FEATURE` in `third_party/blink/public/common/features.h` (so
`extensions/common`, `chrome/browser`, and `components/monetization` can all read it), wired to
`_api_features.json` via `kFeatureFlags[]` in `extensions/common/features/feature_flags.cc`, and
tied to `blink::features::kMonetization` using `requires_delegated_availability_check` (registered
in `chrome/common/initialize_extensions_client.cc`, mirroring Controlled Frame's pattern) and
`MonetizationUIConfig::IsWebUIEnabled` for `chrome://monetization`.

[cl-4930834]: https://chromium-review.googlesource.com/c/chromium/src/+/4930834
[link-onmonetization]: ./migration-monetization-link.md#onmonetization
[flag-expiry]: https://chromium.googlesource.com/chromium/src/+/main/docs/flag_expiry.md#Do-Not-Depend-On-Flags
[flag-guarding]: https://chromium.googlesource.com/chromium/src/+/main/docs/flag_guarding_guidelines.md#Prefer-waterfall-rollout-for-platform-changes
[rte-features]: https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/platform/RuntimeEnabledFeatures.md#Blink-Features-and-Chromium-Features
