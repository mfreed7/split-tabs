# Opening links in a split tab

Authors: [Mason Freed](https://github.com/mfreed7) (@mfreed7)  
Last updated: Nov 111, 2026

Based on, and with credit to, the original explainer
["Allow target navigation at split tab"](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/SplitTab/NavigationInSplitTab/explainer.md)
by [XU Zhengyi](mailto:zhengyixu@microsoft.com) (Microsoft). This document
re-works that proposal, most significantly by moving the opt-in from the
`target` parameter to the `windowFeatures` parameter of `window.open()`.

See https://github.com/whatwg/html/issues/13153 for the standards
discussion.

## Status of this Document

This document is a starting point for engaging the community and standards
bodies in developing collaborative solutions fit for standardization. As the
solutions to problems described in this document progress along the
standards-track, we will retain this document as an archive and use this
section to keep the community up-to-date with the most current standards venue
and content location of future work and discussions.

* This document status: **Active**
* Expected venue: [WHATWG Issue](https://github.com/whatwg/html/issues/13153)
* **Current version: this document**
* Demo: [source](https://github.com/mfreed7/split-tabs/blob/main/test/demo.html), [run](https://mfreed7.github.io/split-tabs/test/demo.html)

## Introduction

Split screen scenarios are increasingly common. In addition to dual
screen devices (i.e. physical split screen), browsers including Chrome,
Edge, Firefox, Arc, Whale, Vivaldi, and others ship split tab (i.e.
virtual split screen) features, where two tabs are tiled side-by-side
within a single browser window. When using a split tab, there are
multiple cases in which users want to open a link and view it
side-by-side with the source page (see [Use Cases](#use-cases)).

Today there is no way for a web author to request that a navigation open into a
split tab. The existing navigation targets (`_blank`, `_self`, `_parent`,
`_top`) cannot express this, and `windowFeatures` only offers `popup`, which
opens a separate, detached browser window. Without `popup`, `window.open()`
opens the content as a normal new top-level view (a new tab or a new browser
window, depending on browser and user settings), which is the only other option
available.

This explainer proposes a way for web authors to *request* that a link open in
a split tab, alongside the current page.

## Goals

- Provide an API that allows websites to request that a navigation open in a
  split tab, alongside the page initiating the navigation.
- Allow the site to express a preference for basic layout aspects of the
  resulting split (which side the new content appears on, and roughly how much
  space it occupies).
- Degrade gracefully (as if `split` had not been requested — e.g. a normal new
  tab or browser window, per user settings) when the user agent does not support
  split tabs, or when the user agent decides a split is not appropriate.

## Non-Goals

- Physical split screen / multi-monitor placement. The
  [Window Management API](https://developer.mozilla.org/en-US/docs/Web/API/Window_Management_API)
  is the appropriate tool for those more complicated cases: it exposes screen
  details and allows precise placement of windows across multiple displays,
  behind a permission prompt. This proposal is a permission-free hint for the
  common case of opening content next to the current page, within a single
  browser window.
- Guaranteeing a particular window arrangement. Everything here is a request;
  the user agent remains in control.
- Reading back the resulting layout, or detecting whether the request was
  honored. See [Other things considered](#other-things-considered).

## Use Cases

Any site that wants a link to be viewed next to its source page:

- On a search engine results page (SERP), the user can open results in a split
  tab without navigating away from the SERP.
  ([example image from the original explainer](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/SplitTab/NavigationInSplitTab/split_tab_example.png))
- An in-page agent or assistant can open a page it is working with in a split
  tab and remain visible alongside it — e.g. the agent's UI on the right, the
  page it is driving on the left — so the user can watch and intervene instead
  of losing the agent behind a tab switch. Because the opener relationship is
  preserved (see [Behavior](#behavior)), the two views can coordinate with
  `postMessage` and the agent retains a handle to navigate or close the view it
  opened. Anything deeper — observing or automating a *cross-origin* page — is
  out of scope here and would need a separate API; this proposal covers
  placement, not inspection.
- A design, layout, or coding tool can present its source/editor pane in one
  split and a live preview of the result in the other, as two real tabs rather
  than an `iframe`. Unlike an `iframe`, the preview gets a full top-level
  navigable: its own viewport size, top-level-only APIs, and no ancestor
  styling or embedding restrictions. The editor keeps a handle to the preview,
  so it can push updates to it as the source changes.
- On a video site, the user can watch a video in a split tab while continuing
  to browse other results in the source page.
- On a news feed, social media, or shopping site, the user can open an
  article/post/product in a split tab and keep browsing the feed or list.
- On an office automation (OA) system or email site, the user can preview
  external document links in a split tab.
- Documentation sites can open a linked reference or sample next to the tutorial
  the user is reading.

## Proposed Solution

Add a set of features to the `windowFeatures` (third) parameter of
[`window.open()`](https://html.spec.whatwg.org/multipage/nav-history-apis.html#dom-open-dev).

The table below lists the complete set of window features after this proposal.
The three rows marked **New** are the additions; the rest are the existing
mechanisms, included for context. `popup` selects a detached window and is
configured by `width`/`height`/`left`/`top`; `split` selects a split tab and is
configured by `splitposition`/`splitsize`.

| Feature | Value | Meaning | New? |
| --- | --- | --- | --- |
| *(none)* | — | Default. With an empty or absent feature string, the content opens normally according to browser and user settings (typically a new tab in the current window, or a new browser window). | |
| `popup` | boolean | Open the content in a separate, detached browser window ("popup") instead of a normal tab or browser window. | |
| `width` / `innerWidth` | integer CSS pixels | Requested viewport width of the popup. Only applies when a popup is requested. | |
| `height` / `innerHeight` | integer CSS pixels | Requested viewport height of the popup. Only applies when a popup is requested. | |
| `left` / `screenX` | integer CSS pixels | Requested screen x-position of the popup. Only applies when a popup is requested. | |
| `top` / `screenY` | integer CSS pixels | Requested screen y-position of the popup. Only applies when a popup is requested. | |
| `noopener` | boolean | The new navigable has no opener, and `window.open()` returns `null`. | |
| `noreferrer` | boolean | Omit the `Referer` header; also implies `noopener`. | |
| `location`, `toolbar`, `menubar`, `resizable`, `scrollbars`, `status` | boolean | Legacy and ignored, except as inputs to [checking if a popup window is requested](https://html.spec.whatwg.org/multipage/nav-history-apis.html#popup-window-is-requested). | |
| `split` | boolean | Request that the new navigable be opened as a split tab, alongside the opener. | **New** |
| `splitposition` | `left`, `right`, `top`, `bottom` | Which side of the current tab the new content should appear on. Optional; the user agent picks a default (likely `right`, or the inline-end side). Only applies when a split is requested. Not all values need to be supported by the browser - see "Fallback" under [Behavior](#behavior). | **New** |
| `splitsize` | percentage, e.g. `30` | The share of the split, in percent, to give to the **new** content. The current page gets the remainder. Optional; the user agent picks a default (likely `50`). Only applies when a split is requested. | **New** |

`split` is deliberately parallel to `popup`: it is a boolean window feature
requesting a particular kind of "container" for the new content, and it is
mutually exclusive with `popup`.

### Examples

A live demo is available: [source](https://github.com/mfreed7/split-tabs/blob/main/test/demo.html), [run](https://mfreed7.github.io/split-tabs/test/demo.html).

```js
// Basic: request a split tab.
window.open("https://www.example.com", "_blank", "split");

// Open on the left, taking 30% of the width.
window.open("https://www.example.com", "_blank",
            "split,splitposition=left,splitsize=30");

// Stacked split, new content on the bottom.
window.open("https://www.example.com", "_blank",
            "split,splitposition=bottom");

// The opener relationship is intact, as with any window.open() call, so the
// two views can coordinate. This is what the agent and live-preview use cases
// are built on.
const preview = window.open("/preview", "_blank", "split,splitsize=50");
preview.postMessage({source}, origin);

// Opt out of the opener relationship explicitly, if desired.
window.open("https://www.example.com", "_blank", "split,noopener");
```

### Behavior

- **Opt-in only, and user-gesture gated.** Split tab requests are subject to
  the same popup-blocking rules as any other `window.open()` call, i.e. they
  generally require [transient activation](https://html.spec.whatwg.org/multipage/interaction.html#transient-activation).
- **The opener is preserved**, as with any other `window.open()` call. A split
  tab is *not* forced to `noopener`: `window.opener` is set, and
  `window.open()` returns a window handle, just as it does for a popup or a new
  tab today. Authors who want the two pages disconnected write
  `"split,noopener"`, and sites can protect themselves with
  [`Cross-Origin-Opener-Policy`](https://html.spec.whatwg.org/multipage/browsers.html#cross-origin-opener-policies).
  - Forcing `noopener` would remove a capability the same call already has.
    `window.open(url, "_blank")` returns a working window handle today, with no
    permission and no opt-in. Showing that content in a split instead of a tab
    does not change what the handle can do.
  - It would break the agent and live-preview use cases, which need the handle.
    It also would not prevent same-origin pages from communicating, since they
    can use `BroadcastChannel` regardless, so it would mostly block the
    cross-origin `postMessage` case.
  - Side-by-side content does raise a spoofing concern, discussed in
    [Privacy and Security Considerations](#privacy-and-security-considerations).
    The mitigation there is browser UI, not an API restriction.
- **Mutually exclusive with `popup`.** Because both features describe the
  container for the new content, they are mutually exclusive. When both are
  specified, `split` wins, and the `popup` request is ignored. (Except if `split`
  isn't possible - see "Fallback" below.)
- **User agent discretion.** The user agent may ignore `split`,
  `splitposition`, and/or `splitsize` entirely — for example on a narrow
  window, on mobile, or based on user settings. It may also clamp `splitsize`
  to a usable range.
- **Fallback.** When a split is not created, the user agent acts as if `split`
  had not been requested: the navigation opens normally according to browser
  and user settings (typically a new tab or a new browser window, rather than
  a popup). The one exception: if the author specified both `split` and
  `popup`, and the split is not created, the fallback is a popup, since that is
  what the author asked for otherwise. (For browsers that do not implement this
  proposal at all, see [Legacy fallback](#legacy-fallback-and-mitigation)
  below.)
- **`close()` works and collapses the split.** The view was opened by script,
  so it is script-closable, and `newWindow.close()` behaves as it would for a
  popup or a script-opened tab. Closing the split view should end the split and
  return the remaining view to the full window, the same as when the user
  closes one side of a split. A page can also close itself out of a split with
  `window.close()`. This needs no new API and no spec change; it follows from
  `close()` already working on script-opened top-level views. The resulting
  layout is up to the user agent.
- **If the window is already split, the request falls back normally.** When
  the page making the request is itself already in a split — whether the user
  created it or a previous `split` call did — this proposal does not define a
  way to replace the other side, since that would evict content the user
  deliberately placed there. The navigation falls back as described above (e.g.
  a new tab or browser window, per user settings) instead. A page that wants to
  update a split it opened can navigate or `postMessage` the handle it already
  has (but see
  [Reusing a split after a COOP navigation](#reusing-a-split-after-a-coop-navigation)).
- **Named targets take precedence.** As today, if the `target` parameter names
  an existing navigable, that navigable is navigated and the window features
  are ignored. Authors should use `_blank`.
- **`splitsize` parsing.** Parsed as an integer percentage; invalid or
  out-of-range values are ignored (treated as "user agent default"), consistent
  with how other window features handle invalid input.

### Spec

See the [HTML spec PR](https://github.com/whatwg/html/pull/13245).

### Legacy fallback (and mitigation)

In browsers that do not implement this proposal, `"split"` is an unrecognized
feature name, but the feature string is *non-empty*, so
[checking if a popup window is requested](https://html.spec.whatwg.org/multipage/nav-history-apis.html#popup-window-is-requested)
returns **true**. In other words, on today's browsers
`window.open(url, "_blank", "split")` opens a **popup window**, which
might not be the desired fallback.

Authors can opt out of that explicitly, because an explicit false `popup`
feature short-circuits the popup check. Because
[parsing a boolean feature](https://html.spec.whatwg.org/multipage/nav-history-apis.html#concept-window-open-features-parse-boolean)
returns `false` for any value other than `""`, `"yes"`, `"true"`, or a non-zero
integer, `popup=0`, `popup=false`, `popup=no`, or `popup=split` all work
(paired with `,split`):

```js
// Split tab where supported; normal tab/window (per user settings) everywhere else.
window.open("https://www.example.com", "_blank", "popup=0,split");
// Equivalently:
window.open("https://www.example.com", "_blank", "popup=0,split");
```

Note: because `"split"` also parses as `false` under the boolean-feature rules
above, an alternative design under consideration is to recognize `popup=split`
directly in the spec — giving the desired non-popup fallback on legacy browsers
without a separate `popup=0` workaround (at the cost of overloading `popup`
with a non-boolean value). See [Open Questions](#open-questions).


### Pros

- `split` is analogous to `popup`: both describe *how* the new content is
  presented, and the mutual exclusivity is visible in the syntax.
- No new reserved `target` keyword, so there is no risk of colliding with
  existing frames named `_split`, and no interaction with
  [valid navigable target names](https://html.spec.whatwg.org/multipage/document-sequences.html#valid-navigable-target-name).
- The `windowFeatures` string is extensible, so `splitposition` and `splitsize`
  (and future hints) fit without new syntax.
- Unrecognized features are ignored by design, so the additional hints degrade
  gracefully on their own.

### Cons

- `windowFeatures` is only available via `window.open()`, which is
  JavaScript-only. See [Declarative form](#declarative-form) for
  companion proposal to provide a declarative alternative for all of
  `window.open()`.
- `windowFeatures` is an unstructured, legacy string format. It is likely not
  the format that would be designed from scratch today, but it already exists
  for this purpose and is familiar to developers.

## Declarative form

The imperative API above is the core of the proposal, but the SERP use case is
built on plain anchors. Requiring a click handler and a `window.open()` call to
open a link in a split gives up middle-click, the context menu, and the other
native link behaviors.

This section sketches a declarative counterpart. It is not split tab specific:
the missing capability in HTML is expressing how the new view should be
presented, and `split` is one answer to that.

### The attribute

Add a `windowfeatures` content attribute to elements that already support
`target` — `<a>`, `<area>`, and `<form>` — carrying a restricted window
features string:

```html
<!-- Open in a split, on the right, taking 40% of the window. -->
<a href="https://example.com"
   target="_blank"
   windowfeatures="split,splitposition=right,splitsize=40">Open in a split tab</a>

<!-- The declarative equivalent of window.open(url, "_blank", "popup,width=500,height=700"). -->
<a href="https://example.com"
   target="_blank"
   windowfeatures="popup,width=500,height=700">Open in a popup</a>
```

The attribute is parsed with the
[existing window features tokenizer](https://html.spec.whatwg.org/multipage/nav-history-apis.html#concept-window-open-features-tokenize),
so there is one syntax and one parser. It reflects in IDL as `windowFeatures`.

### Which features are allowed

Not all of them:

| Feature | In the attribute? | Why |
| --- | --- | --- |
| `split` | Yes | The primary motivation for the attribute. |
| `splitposition` | Yes | Presentation hint. |
| `splitsize` | Yes | Presentation hint, clamped by the user agent. |
| `popup` | Yes | Without it, the attribute only serves splits, and HTML still cannot express what JavaScript can. |
| `width` / `height` | Yes | The popup analogue of `splitsize`. |
| `left` / `top` | Yes | Same rationale as `width`/`height`; the user agent is free to override or clamp both. |
| `noopener` / `noreferrer` | No | Already expressible with `rel`. |
| `location`, `toolbar`, `menubar`, `resizable`, `scrollbars`, `status` | No | Legacy, ignored, and meaningful only as popup-detection inputs. |

Disallowed and unrecognized features are ignored, as window features generally
are.

### Behavior

- **Only applies when a new top-level view is created.** With
  `target="_self"`, `_parent`, `_top`, or the name of an existing navigable,
  the attribute is ignored.
- **`target` is implied.** If `windowfeatures` requests a `popup` or `split`
  and `target` is absent, the navigation targets a new top-level view, as
  though `target="_blank"` had been specified. An explicit `target="_blank"` is
  not required. (See also [Interaction with `<base target>`](#interaction-with-base-target).)
- **`rel` governs the opener.** A `target="_blank"` anchor
  [implies `noopener`](https://html.spec.whatwg.org/multipage/links.html#link-type-noopener),
  and that does not change here; `rel="opener"` restores it. So
  `windowfeatures` controls presentation and `rel` controls the relationship.
  Note that this makes the declarative default the opposite of the imperative
  one, which follows from each surface keeping its established behavior.
- **Fallback behavior.** A browser that does not know the attribute ignores it,
  and the link opens normally (e.g. a new tab or browser window, per browser
  and user settings). The `popup=0` / `popup=false` workaround described above
  is not needed here, because an unknown attribute does nothing, whereas an
  unknown feature string implies a popup.
- **User activation.** Following a link is a user gesture, so these navigations
  are subject to the same popup blocking rules as any other, with no special
  casing.

## Alternatives Considered

### A new `target` keyword (`_split`) — the original proposal

The [original explainer](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/SplitTab/NavigationInSplitTab/explainer.md)
proposed a new navigable target name, `_split`, usable both as
`<a target="_split">` and as `window.open(url, "_split")`, falling back to
`_blank` when split tabs are unsupported.

**Pros**
- Works declaratively in HTML, with no JavaScript required.
- A natural extension of an attribute authors already understand.

**Cons**
- Target names are not extensible: there is no natural way to express
  "left/right" or a split percentage.
- `_split` and `_blank`/`_self` are mutually exclusive, but that is implicit; a
  window feature makes the exclusivity with `popup` explicit.
- On unsupported browsers, `_split` is treated as an ordinary frame name. If
  the page already has a frame named `_split`, that frame is navigated instead.
  ([Names beginning with `_` are reserved](https://html.spec.whatwg.org/multipage/document-sequences.html#valid-navigable-target-name),
  but content in the wild may not respect that.)
- Opener behavior would differ between supported and unsupported browsers. The
  original proposal forced `noopener` for `_split`, but an unsupported browser
  treating `_split` as an ordinary name does not, so the same markup would
  silently produce an opener on some browsers and not others. The
  `windowFeatures` form does not have this problem: the opener behaves the same
  everywhere, and is controlled by the existing `noopener` feature.

### A boolean `split` content attribute on `<a>`

Add e.g. `<a href="..." split>`. Superseded by
[Declarative form](#declarative-form), which uses a feature string instead of
one attribute per option, and so extends to the positioning and sizing hints.

### The Window Management API

[Window Management](https://developer.mozilla.org/en-US/docs/Web/API/Window_Management_API)
already solves the general "place this content somewhere specific" problem, and
is the right answer for multi-monitor and precise placement scenarios. It is
not a good fit here because:

- It requires the `window-management` permission, which is a heavy prompt for
  "open this link next to me".
- It positions *browser windows* on *screens*; it has no concept of a split tab
  inside a single browser window, which is the user-visible feature being
  targeted here (including its tab-strip grouping, resize affordance, and
  lifetime).
- It is not available in all browsers, and is deliberately gated because it
  exposes substantial screen information.

## Other things considered

### Feature detection

There are two separate aspects of feature detection to distinguish:

1. **Detecting API support:** Authors can detect whether the browser supports
   these features by checking for the reflected IDL attribute:

   ```js
   const supported = 'windowFeatures' in HTMLAnchorElement.prototype;
   ```

2. **Detecting whether a split tab will actually be created:** Authors cannot
   detect whether requesting a split will actually produce a split tab at any
   particular time. The original proposal considered an API like
   `navigator.splitTabSupported` so that authors could branch on split tab
   availability, but that is omitted here, because:

   - It adds a fingerprinting surface: whether a split tab is available is a
     function of browser, browser version, window size, form factor, and possibly
     user settings — all correlated bits that are otherwise not exposed.
   - It is unreliable in practice. Support is dynamic (a window that is too narrow
     now may be wide enough later), so a boolean read at page load is easily
     stale.
   - The request/fallback model above means authors mostly do not need it: the
     call is safe to make unconditionally, and falls back to normal opening
     behavior (e.g. a new tab or browser window, per user settings).

   If a compelling use case for outcome detection appears, options that leak less
   include a CSS media feature, or reporting only after a user gesture. In any case,
   the value would still be a hint rather than a guarantee.

### Reporting the actual result

An API to explicitly report whether the split was created, or what size it
ended up at, is intentionally not proposed, for the same fingerprinting reasons
as above. This is only a partial guarantee now that the opener is preserved: a
page holding a window handle can infer something about the result, just as it
can for a popup today. That is no worse than `window.open()` today, and not
worth breaking the main use cases to prevent.

### Resizing or repositioning the split afterwards

Out of scope. `splitposition` and `splitsize` are hints applied at open time
only; there is no API to change the split later. Once open, the split is
controlled by the user and the user agent. (Closing does work; see
[Behavior](#behavior).)

### Forcing `noopener`

Considered and rejected; see [Behavior](#behavior).

### Focus

Most/all browsers today will move focus to the newly-opened popup
window or new tab, for a call to `window.open()` with user activation.
This proposal would keep that same behavior for opening a split tab -
focus would move into the newly-opened split tab, rather than staying
within the existing tab. The exception would be for the declarative
API, when the user uses Ctrl/Command modifiers to open the new tab
leaving focus in the existing document.

### Interaction with `<base target>`

When a link has no `target` attribute but its `windowfeatures` requests
`split` or `popup`, the implied `_blank` takes precedence over the document's
`<base target>`. The attribute is on the link itself, so it is treated as more
specific than the page-wide default, in the same way that a link's own `target`
already overrides `<base target>`. Otherwise, on a page whose `<base target>`
names a frame, `windowfeatures` would silently do nothing.

### Reusing a split after a COOP navigation

A page can reuse a split it opened by navigating the handle, or by naming it
(`window.open(url, "myPane", "split")`, then `target="myPane"`). This stops
working if the split navigates to a document whose
[`Cross-Origin-Opener-Policy`](https://html.spec.whatwg.org/multipage/browsers.html#cross-origin-opener-policies)
doesn't match the opener's (for example, many large sites send
`same-origin-allow-popups`). That forces a browsing context group switch, which
by design clears the target name and leaves the opener's handle reporting
`closed`. A later request by that name then opens a new view instead, which in
an already-split window falls back normally (e.g. an ordinary tab or browser
window, per user settings).

This is existing COOP behavior, identical to what happens with popups and tabs
today, and is intentional: COOP exists to sever exactly this relationship. This
proposal does not work around it (e.g., by letting the browser replace a split
the page previously opened), since that would let the opener keep controlling
content that opted out of being controlled.

## Privacy and Security Considerations

### Privacy

- No new information is exposed to the page. The page cannot learn whether a
  split tab was created, what size it is, or whether the feature is supported.
  This is a deliberate change from the original proposal, which exposed
  `navigator.splitTabSupported`.
- Preserving the opener does not change this. A handle to a cross-origin window
  exposes nothing readable beyond what `window.open()` already exposes.

### Security

- **No new capability.** A split tab is reached through `window.open()`, and
  grants exactly what `window.open()` grants today: an opener relationship
  unless `noopener`/`noreferrer` is specified, subject to the usual user
  activation and popup blocking rules. The only difference is where the content
  is displayed.
- **Adjacent-pane spoofing is the one new consideration.** Because the two
  views are visible simultaneously and one can navigate the other (in either
  direction, via the opener relationship), an attacker-controlled pane can
  change what is displayed immediately next to a victim pane. Two aggravating
  factors:
  - Browser UI may show the URL only for the *focused* pane, so a navigation of
    the unfocused pane can be less visible than the equivalent navigation of a
    foreground tab.
  - Combined with `splitsize`, a page could request a small adjacent pane that
    appears to be part of its own UI.

  The mitigation is browser UI rather than an API restriction: user agents
  should make the origin of *each* pane clear, and should make the boundary
  between panes visually unambiguous. This is required regardless of this
  proposal, since a user can already place two unrelated tabs in a split
  manually, and reverse tabnabbing via `window.open()` already exists.
- **`splitsize` should be clamped** by the user agent. A page should not be able
  to request a 1% sliver, or a 99% split that effectively hides the opener.
- **Implementation note (not security):** keeping the opener means the two
  views stay related, so same-site panes may end up sharing a renderer process,
  and therefore a main thread. Both panes are visible at once in a split, so
  one janking the other is more noticeable than for a background tab. This is
  an implementation concern rather than a reason to restrict the API; sites
  that want the separation can use `Cross-Origin-Opener-Policy` or `noopener`.

See also the [Security and Privacy Questionnaire](#security-and-privacy-questionnaire) below.

## Open Questions

- **Naming.** `split` / `splitposition` / `splitsize` are placeholders.
  Alternatives: `splittab`, `splitside`, `splitratio`, `splitwidth`.
- **`popup=0` ergonomics / `popup=split`.** Should the spec do something to
  make the legacy fallback less error-prone, or is documenting `"popup=0,split"`
  / `"popup=false,split"` sufficient? One option is to accept `popup=split` as
  syntax for requesting a split: because existing browsers parse `"split"` as
  `false` under the boolean-feature rules, `window.open(url, "_blank",
  "popup=split")` would automatically fall back to a non-popup tab/window on
  legacy browsers. On the other hand, overloading `popup` with a non-boolean
  value may be confusing, and cannot by itself express "split if possible,
  otherwise fall back to a popup" (which `"split,popup"` supports).
- **Opener controls.** The opener is preserved by default (see
  [Behavior](#behavior)). Are the existing controls — `noopener` for the
  opener's choice, `Cross-Origin-Opener-Policy` for the openee's — sufficient,
  or is there a case for split-specific behavior? Relatedly, should a split
  *opened by* a cross-origin navigation chain behave any differently?
- **Position values.** Are `top`/`bottom` worth specifying, given that not all
  browsers support stacked splits? Should the values instead be logical
  (`inline-start` / `inline-end` / `block-start` / `block-end`) so they respect
  writing mode and directionality?
- **Existing splits.** A request from an already-split window falls back
  normally (see [Behavior](#behavior)). Is that too strict? A page arguably
  should be allowed to replace a split *it* opened and still holds a handle to,
  though it can already do that by navigating the handle. Relatedly, on user
  agents that support three or more panes, should a second request add a pane
  rather than fall back?

## Security and Privacy Questionnaire

Feature: `split`, `splitposition`, `splitsize` window features for
`window.open()`, and the `windowfeatures` content attribute on `<a>`, `<area>`,
and `<form>`.

### 2.1. What information does this feature expose, and for what purposes?

None. The page cannot query whether split tabs are supported, or whether a
split was created. (As with any `window.open()`, the page can observe ordinary
viewport changes, such as `resize`, which are already exposed.)

### 2.2. Do features in your specification expose the minimum amount of information necessary to implement the intended functionality?

Yes. A proposed `navigator.splitTabSupported` was deliberately dropped to avoid
fingerprinting.

### 2.3. Do the features in your specification expose personal information, personally-identifiable information (PII), or information derived from either?

No.

### 2.4. How do the features in your specification deal with sensitive information?

N/A. No sensitive information is handled.

### 2.5. Does data exposed by your specification carry related but distinct information that may not be obvious to users?

No.

### 2.6. Do the features in your specification introduce state that persists across browsing sessions?

No.

### 2.7. Do the features in your specification expose information about the underlying platform to origins?

No.

### 2.8. Does this specification allow an origin to send data to the underlying platform?

No. Only layout hints (position enum, integer percentage) are passed to the
user agent, which validates and clamps them.

### 2.9. Do features in this specification enable access to device sensors?

No.

### 2.10. Do features in this specification enable new script execution/loading mechanisms?

No.

### 2.11. Do features in this specification allow an origin to access other devices?

No.

### 2.12. Do features in this specification allow an origin some measure of control over a user agent's native UI?

Yes, limited: a page can *request* that a new tab open as a split alongside it,
with a position and size hint. Mitigations:

- Requires user activation; subject to normal popup blocking.
- The user agent may ignore the request; fallback is normal non-popup opening
  behavior (e.g. a new tab or browser window, per user settings).
- Only honored when the opener is the active tab in a normal browser window
  and is not already split (user-placed splits are never replaced).
- `splitsize` is clamped (10–90% in Chromium).
- User click modifiers (e.g. Ctrl/Cmd-click) take precedence.
- The user retains full control to resize, rearrange, or close the split.
- Adjacent-pane spoofing is mitigated in browser UI by clearly indicating the
  origin of each pane and the boundary between panes. Users can already create
  such splits manually.

### 2.13. What temporary identifiers do the features in this specification create or expose to the web?

None.

### 2.14. How does this specification distinguish between behavior in first-party and third-party contexts?

No distinction beyond existing `window.open()` / link navigation rules (user
activation, iframe `sandbox` `allow-popups`, etc.).

### 2.15. How do the features in this specification work in the context of a browser's Private Browsing or Incognito mode?

Identically to normal mode. Nothing is exposed or persisted.

### 2.16. Does this specification have both "Security Considerations" and "Privacy Considerations" sections?

Not yet; there is no spec. The appropriate parts of this questionnaire will be included in the spec.

### 2.17. Do features in your specification enable origins to downgrade default security protections?

No. The opener relationship is the same as for any `window.open()` (or link
`rel`) navigation; `noopener`, `noreferrer`, and COOP work as usual.

### 2.18. What happens when a document that uses your feature is kept alive in BFCache (instead of getting destroyed) after navigation, and potentially gets reused on future navigations back to the document?

Nothing feature-specific. The hints apply only at open time; no state is kept
in the document.

### 2.19. What happens when a document that uses your feature gets disconnected?

Nothing feature-specific; same as `window.open()` from a disconnected document.

### 2.20. Does your spec define when and how new kinds of errors should be raised?

No. Invalid or unsupported values are silently ignored.

### 2.21. Does your feature allow sites to learn about the user's use of assistive technology?

No.

### 2.22. What should this questionnaire have asked?

N/A.
