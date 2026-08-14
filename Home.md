# Finto product and design guide

Finto is a private, evidence-first financial ledger. Its mobile experience is
designed for quick daily understanding and occasional correction, while the
desktop layout preserves denser analysis.

## Information architecture

The compact navigation has five stable destinations: **Summary**, **Blotter**,
**Reports**, **Accounts**, and **More**. Matching suggestions are an occasional
utility under More; review is not a first-class state of every transaction.

- Summary leads with month-to-date spend and a like-for-like comparison.
- Blotter is a neutral, scannable ledger. Compact amount display preferences
  live in an Options sheet; desktop keeps them inline beside totals. Both stay
  separate from filters. Transaction detail includes original statement data
  and provenance under progressive disclosure.
- Reports owns charts and analytical breakdowns.
- Accounts moves from net worth to product groups to dedicated aggregate,
  account, and subaccount pages.
- More contains settings and episodic tools without competing with daily paths.

## Interface rules

- Compact targets are at least 44px and the interface respects safe areas.
- ISO code plus localized name identifies a currency; never repeat the same code
  as secondary text and never use a national flag as a currency identity.
- Sentence-case labels use sans; mono is for aligned figures, dates, and codes.
- Shared type and spacing tokens adapt at 880px, with a narrow refinement at
  520px. Do not create component-specific breakpoints casually.
- Permanent hierarchy, including the tab bar, uses opaque background surfaces
  and hairlines. Opening a sheet, calendar, picker, or drawer applies the shared
  darkened and blurred scrim to the page below it. Translucent material may be
  used inside that elevated layer for pinned headers or floating actions; blur
  is never persistent page decoration.
- Settings exposes preferences and account access, not storage engines,
  connection health, duplicated task navigation, or obvious explanatory copy.
  Sign out sits with identity and specialist API access starts collapsed.
- One vertical scroll surface owns each page. Route changes reset to the top,
  and a crisp one-pixel edge rule communicates whether content continues above
  or below without suggesting an overlay.
- Persistent navigation is excluded from route-transition snapshots. Modal
  surfaces own gestures that begin inside them and contain overscroll, so
  account, filter, category, currency, and date sheets scroll without invoking
  page refresh, while pinch zoom remains available. Single-choice rows use an
  unboxed trailing check.
- Charts align with surrounding content, animate once when they enter the
  viewport, and render statically when Reduced Motion is enabled.
- Reveal-on-entry charts use stable hidden and visible frames, avoiding a flash
  before intersection. Compact transaction detail uses detached Back and Edit
  controls instead of a fixed title bar. Desktop retains one compact drawer row
  with title, Edit, and Close aligned; the mobile Back control is never rendered
  at the desktop breakpoint.
- Green means money in or improvement; red means exceptional negative state.
  Normal spending is neutral, and colour is never the only status signal.
- Empty accounts show one concise state instead of a stack of empty charts.

The implementation follows Apple's official Human Interface Guidelines for
[layout](https://developer.apple.com/design/human-interface-guidelines/layout),
[tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars),
[lists](https://developer.apple.com/design/human-interface-guidelines/lists-and-tables),
[scroll views](https://developer.apple.com/design/human-interface-guidelines/scroll-views),
[sheets](https://developer.apple.com/design/human-interface-guidelines/sheets),
[materials](https://developer.apple.com/design/human-interface-guidelines/materials),
[settings](https://developer.apple.com/design/human-interface-guidelines/settings),
[disclosure controls](https://developer.apple.com/design/human-interface-guidelines/disclosure-controls),
[charts](https://developer.apple.com/design/human-interface-guidelines/charts),
and [motion](https://developer.apple.com/design/human-interface-guidelines/motion).

## Documentation

- [Mobile experience](https://github.com/XGZepto/Finto/wiki/Mobile-Experience) — product hierarchy, interaction rules, acceptance matrix, and screenshot gallery
- [Responsive sanity gallery](https://github.com/XGZepto/Finto/wiki/Responsive-Sanity) — route and interaction evidence at mobile and desktop viewports
- [Operations](https://github.com/XGZepto/Finto/wiki/Operations) — environments, users, maintenance, backup, and deployment
- [API](https://github.com/XGZepto/Finto/wiki/API) — authentication, API keys, access control, and routes
- [Statement formats](https://github.com/XGZepto/Finto/wiki/Statement-Formats) — adding parsers and PDF templates

## Verification

Run `npm --prefix web run capture:mobile` against the populated demo ledger to
validate mobile/desktop overflow, touch targets, themes, selectors, navigation,
scroll edges, account hierarchy, transaction data viewer, chart entry, and
Reduced Motion behavior. Run `npm --prefix web run capture:sanity` to capture
every routable page and reachable interaction state at the canonical mobile and
desktop viewports; its manifest also requires five visible mobile navigation
destinations on every authenticated route. Generated captures stay in the
ignored `.artifacts/design` directory until selected evidence is published to
this wiki. The 2026 uplift is tracked in
[pull request #2](https://github.com/XGZepto/Finto/pull/2).
