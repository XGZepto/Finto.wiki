# Mobile experience

Finto's compact layout is a thumb-scale financial ledger. It uses square,
data-dense surfaces, clear hierarchy, and progressive disclosure.

## Product hierarchy

- **Summary answers the daily question.** Month-to-date spend and its
  like-for-like comparison lead. Income, net, savings rate, and longer-range
  flow support it. Clicking a flow month opens the blotter for that month.
- **Blotter supports rapid scanning.** Merchant, category, and amount form a
  consistent line. Exceptional states get a marker. Matching suggestions are
  available under More.
- **Accounts owns financial position.** Net worth leads to consistently aligned
  institution rows. A net-worth time series sits under the snapshot when more
  than one point exists. Products with multiple subaccounts have their own aggregate
  page; every subaccount and standalone account has a dedicated detail page.
  Those pages collect balance, transaction count, cardholders, top spending,
  money flow, monthly outflow, structure, and recent activity. Empty analytics
  are omitted. Investment products open an investment-specific view with dated
  value history, previous-valuation change, member accounts, and fund allocation.
- **Reports owns analysis.** Charts are placed beside the summary they explain,
  remain dense at both breakpoints, and reveal once when they enter the scroll
  viewport. The selected period supplies the default aggregate breakdown. Month
  bars support multi-selection and recalculate every total, breakdown, and
  drill-down for the exact selected month set. Reduced Motion produces the
  complete static chart immediately.
- **Ask answers ledger questions.** The reply is structured text with an
  analysis-scope card. Figures come from SQL tools; repeat questions reuse a
  stored answer until the ledger revision changes. On a phone, Ask lives under
  More.
- **Transaction detail is a page on mobile.** Merchant and booked amount lead;
  native charge and exchange rate stay adjacent. Editable annotations follow
  the ordinary facts. Original statement fields and provenance remain available
  under one disclosure.

## Interaction and visual rules

- The five mobile tabs are stable top-level destinations: Summary, Blotter,
  Reports, Accounts, and More. Recurring and Ask stay under More on a phone.
  Each tab opens a top-level destination.
- Compact interactive targets are at least 44px (`--control-h` follows
  `--touch-h` under 880px). Selects and calendars become bottom sheets with a
  scrim, explicit close target, safe-area padding, search where useful, and
  keyboard dismissal. On desktop those menus render on a root overlay host,
  sized to the trigger and capped at 360px. A failed page load shows an error
  banner instead of an empty shell. The compact filter bar stays sticky and
  keeps a chip row of active filters.
- A currency row contains two complementary facts: ISO code and localized name.
  The selected checkmark communicates state. On mobile, Converted/Native and
  reporting currency live in a
  compact **Options** sheet; on desktop they remain inline beside the totals.
  Both stay separate from transaction filters.
- The app has one vertical page scroller. Route changes reset its offset.
- Route snapshots are disabled for app navigation. The mobile tab bar and
  desktop sidebar retain stable geometry and opacity. A sheet owns every gesture
  that begins inside it, including downward movement at its top edge.
- A single-choice selector uses one trailing check.
  Select, filter, calendar, category, and account sheets scroll independently
  and use contained overscroll. Pinch zoom remains available on every modal surface.
- Typography uses shared responsive tokens; labels are sentence case, figures
  and aligned codes use mono, and reading sizes step up on compact screens.
  Spacing uses the shared scale. Card height follows its content. Mobile account
  heroes and account groups use the same page gutters.
- `--bg`, `--panel`, `--panel-2`, and hairlines express permanent hierarchy.
  Persistent navigation is opaque. Backdrop blur belongs to an active modal
  relationship: opening a sheet, calendar, picker, or drawer applies the shared
  darkened and blurred scrim to the page below it. Translucent material may remain
  inside that elevated surface for its pinned header or floating actions.
  Theme-aware shadows apply to open overlays and detached controls. Light mode
  uses 10–12% neutral ambient shadows.
- Settings contains user-controlled preferences and account access. Destructive
  session actions stay with identity; specialist API access is collapsed until
  requested. Copy names the control or state.
- Merchant/issuer marks use a real brand asset when one exists and a consistent
  semantic fallback otherwise. Currency controls use ISO codes and localized names.
- Ordinary spending is neutral. Green denotes money in or improvement; red is
  reserved for exceptional negative state. Status combines colour with text or shape.
- Motion is brief, runs on first entry, and is disabled under
  `prefers-reduced-motion`.
- Reveal-on-entry charts have a stable hidden first frame and an explicit visible
  final frame. Mobile transaction detail places detached Back and Edit controls
  over the surface.

These choices follow Apple's official guidance on [layout](https://developer.apple.com/design/human-interface-guidelines/layout),
[lists and tables](https://developer.apple.com/design/human-interface-guidelines/lists-and-tables),
[tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars),
[scroll views](https://developer.apple.com/design/human-interface-guidelines/scroll-views),
[sheets](https://developer.apple.com/design/human-interface-guidelines/sheets),
[materials](https://developer.apple.com/design/human-interface-guidelines/materials),
[settings](https://developer.apple.com/design/human-interface-guidelines/settings),
[disclosure controls](https://developer.apple.com/design/human-interface-guidelines/disclosure-controls),
[charts](https://developer.apple.com/design/human-interface-guidelines/charts),
[motion](https://developer.apple.com/design/human-interface-guidelines/motion), and
[accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility).

## Acceptance matrix

`web/scripts/capture-mobile.mjs` is the repeatable visual acceptance check. Run
`npm --prefix web run capture:mobile` to validate and refresh images, or
`npm --prefix web run test:mobile-ux` for assertions only.

`npm --prefix web run capture:sanity` complements the focused acceptance pass.
It captures every routable product page plus reachable drawers, sheets,
selectors, disclosures, modes, and detail levels at 390×844 and 1440×960. The
generated inventory is in `.artifacts/design/sanity/manifest.json`; each authenticated
mobile route must retain all five visible navigation destinations.

Published route and interaction evidence is indexed in the
[responsive sanity gallery](https://github.com/XGZepto/Finto/wiki/Responsive-Sanity).

| Concern | Automated evidence |
|---|---|
| Mobile sizing | Every core route at 390×844 @2x; no page overflow; every visible control ≥44px |
| Narrow Android sizing | Field regressions at 360×800: report totals do not collide, active filters remain compact, and account rows do not truncate redundant metadata |
| Desktop preservation | Core, settings, group, and account detail routes at 1280×800; no horizontal overflow |
| Theme hierarchy | Summary, Accounts, and Settings captured in both dark and light themes |
| Selector quality | Sheet owns viewport bottom; has search, names, one code occurrence, selected mark, and dismiss target |
| Navigation | Exact five-tab order; no Review tab; routed account pages reset to scroll top |
| Ledger semantics | No review progress or completion chrome; filters and amount display remain separate |
| Detail/data viewer | Full-screen mobile transaction detail, currency, 44px back target, statement-data disclosure, and no overflow |
| Account symmetry | Standalone and grouped headers differ by no more than 1px; group, subaccount, and standalone detail pages are exercised |
| Scroll surface | One native vertical page scroller; no decorative top/bottom edge chrome |
| Chart behavior | Below-fold chart waits for intersection, animates on entry, and becomes static under Reduced Motion |
| Report selection | Month bars support multiple selected months; totals, category breakdown, and blotter drill-down use the same exact set |
| Investment history | Investment groups and member accounts open dated valuation charts with previous-valuation change and allocation detail |
| Material hierarchy | Every modal scrim is darkened and blurred; permanent navigation and content remain opaque |
| Light elevation | Detached transaction controls, selectors, and calendars use low-opacity theme shadows; ordinary surfaces remain shadowless |
| Settings relevance | No storage engine, connection status, workspace group, or duplicate Import link; API access starts collapsed |
| Navigation continuity | Routed content and persistent navigation have no snapshot transition; 18 animation frames retain five visible tabs with stable geometry and opacity |
| Sheet gesture ownership | Overflowing selector scrolls; contained gesture leaves pull-to-refresh at rest; pinch zoom remains enabled |
| Selector semantics | Selected single-choice row has an unboxed trailing check |
| Chart stability | Donut is hidden before intersection and completes to visible on reveal |
| Transaction actions | Mobile title bar is absent; detached Back and Edit targets remain at least 44px |
| Desktop transaction actions | Mobile Back is absent; title, Edit, and Close share one compact aligned row |

## Current screens

| Summary | Ledger |
|---|---|
| ![Summary](images/mobile/summary-after.png) | ![Blotter](images/mobile/blotter-after.png) |

| Currency selector | Display options |
|---|---|
| ![Reporting currency sheet](images/mobile/summary-currency-sheet-after.png) | ![Display options](images/mobile/blotter-options-after.png) |

| Transaction detail | Statement data and provenance |
|---|---|
| ![Transaction detail](images/mobile/blotter-transaction-after.png) | ![Statement data](images/mobile/blotter-statement-data-after.png) |

| Accounts overview | Product aggregate |
|---|---|
| ![Accounts](images/mobile/accounts-inset-groups.png) | ![Account group](images/mobile/account-group-after.png) |

| Standalone account | Subaccount |
|---|---|
| ![Standalone account](images/mobile/account-standalone-after.png) | ![Subaccount](images/mobile/account-subaccount-after.png) |

| Reports chart entry | Settings |
|---|---|
| ![Reports flow](images/mobile/reports-flow-after.png) | ![Settings](images/mobile/settings-after.png) |

| Multi-month report | Investment history |
|---|---|
| ![Selected report months](images/mobile/reports-month-selection.png) | ![Investment valuation history](images/mobile/investments-history.png) |

| Desktop multi-month report | Desktop investment history |
|---|---|
| ![Desktop selected report months](images/desktop/reports-month-selection.png) | ![Desktop investment valuation history](images/desktop/investments-history.png) |

| Advanced settings | Light settings |
|---|---|
| ![API access disclosure](images/mobile/settings-api-after.png) | ![Light settings](images/mobile/settings-light-after.png) |

| Desktop transaction detail |
|---|
| ![Aligned desktop transaction actions](images/mobile/blotter-transaction-desktop-after.png) |

| Light mobile | Desktop accounts |
|---|---|
| ![Light accounts](images/mobile/accounts-light-after.png) | ![Desktop accounts](images/mobile/accounts-desktop-after.png) |

| 360px reports | 360px active filters | 360px accounts |
|---|---|---|
| ![Narrow reports](images/mobile/reports-narrow-after.png) | ![Narrow blotter filters](images/mobile/blotter-active-filters-narrow-after.png) | ![Narrow accounts](images/mobile/accounts-narrow-after.png) |

| Light transaction | Light account selector | Light date sheet |
|---|---|---|
| ![Light transaction detail](images/mobile/blotter-transaction-light-after.png) | ![Light account selector](images/mobile/blotter-account-selector-light-after.png) | ![Light date sheet](images/mobile/blotter-date-sheet-light-after.png) |
