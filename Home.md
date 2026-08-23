# Finto product and design guide

Finto is a private, evidence-first financial ledger. Its mobile experience is
designed for quick daily understanding and occasional correction, while the
desktop layout preserves denser analysis.

## Information architecture

The compact navigation has five stable destinations: **Summary**, **Blotter**,
**Reports**, **Accounts**, and **More**. Matching suggestions, Recurring, and
Ask are available under More.

Desktop groups Recurring and Ask with Summary, Blotter, Reports, and Accounts
under **Money**. The sidebar footer **More** remains the tools overflow.

- Summary leads with month-to-date spend and a like-for-like comparison.
  Clicking a flow month opens the blotter for that month.
- Blotter is a neutral, scannable ledger. Compact amount display preferences
  live in an Options sheet; desktop keeps them inline beside totals. Both stay
  separate from filters. Transaction detail includes original statement data
  and provenance under progressive disclosure.
- Reports owns charts and analytical breakdowns.
- Accounts moves from net worth to product groups to dedicated aggregate,
  account, and subaccount pages. The snapshot includes a net-worth time series
  when enough history exists.
- Ask answers ledger questions with structured text and an analysis-scope card.
- More contains settings and episodic tools.

## Interface rules

- Shared controls use one height token: 36px on desktop and 44px at the 880px
  compact breakpoint. Compact targets remain at least 44px and the interface
  respects safe areas. Failed page loads show an error banner instead of an
  empty shell.
- Desktop select and date menus render on a root overlay host, sized to the
  trigger and capped at 360px, so the blotter scroll pane cannot clip them and
  Account search cannot stretch across the viewport.
- Currency controls show an ISO code and localized name.
- Sentence-case labels use sans; mono is for aligned figures, dates, and codes.
- Shared type and spacing tokens adapt at 880px, with a narrow refinement at
  520px. Components use these shared breakpoints.
- Permanent hierarchy, including the tab bar, uses opaque background surfaces
  and hairlines. Opening a sheet, calendar, picker, or drawer applies the shared
  darkened and blurred scrim to the page below it. Translucent material may be
  used inside that elevated layer for pinned headers or floating actions.
- Settings exposes preferences and account access. Sign out sits with identity,
  and specialist API access starts collapsed.
- One native vertical scroll surface owns each page. Route changes reset to the
  top; there is no decorative top/bottom scroll-edge state.
- Route-transition snapshots are disabled. Modal
  surfaces own gestures that begin inside them and contain overscroll, so
  account, filter, category, currency, and date sheets scroll independently.
  Pinch zoom remains available. Single-choice rows use an
  unboxed trailing check.
- Charts align with surrounding content, animate once when they enter the
  viewport, and render statically when Reduced Motion is enabled.
- Reveal-on-entry charts use stable hidden and visible frames. Compact transaction
  detail uses detached Back and Edit controls. Desktop uses one compact drawer
  row with title, Edit, and Close aligned.
- Green means money in or improvement; red means exceptional negative state.
  Normal spending is neutral. Status combines colour with text or shape.
- Empty accounts show one concise state.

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
scroll surfaces, account hierarchy, transaction data viewer, chart entry, and
Reduced Motion behavior. Run `npm --prefix web run capture:sanity` to capture
every routable page and reachable interaction state at the canonical mobile and
desktop viewports; its manifest also requires five visible mobile navigation
destinations on every authenticated route. Generated captures stay in the
ignored `.artifacts/design` directory until selected evidence is published to
this wiki. The 2026 uplift is tracked in
[pull request #2](https://github.com/XGZepto/Finto/pull/2).
