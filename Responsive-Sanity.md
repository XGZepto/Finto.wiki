# Responsive sanity gallery

The visual suite captures each product route at 390×844 and 1440×960 against
the populated demo ledger. Generated captures stay local under
`.artifacts/design`; selected evidence is published here deliberately.

Desktop select and date menus must stay trigger-width (capped at 360px) on the
root overlay host. Compact controls must measure 44px; desktop controls 36px.
Ask answers render as structured text with an analysis-scope card, not raw
Markdown or prompt-cache badges.

## Route coverage

| Route | Mobile | Desktop |
|---|---|---|
| Sign in | [mobile](images/sanity/mobile/login.png) | [desktop](images/sanity/desktop/login.png) |
| Summary | [mobile](images/sanity/mobile/summary.png) | [desktop](images/sanity/desktop/summary.png) |
| Reports | [mobile](images/sanity/mobile/reports.png) | [desktop](images/sanity/desktop/reports.png) |
| Recurring | [mobile](images/sanity/mobile/recurring.png) | [desktop](images/sanity/desktop/recurring.png) |
| More | [mobile](images/sanity/mobile/more.png) | [desktop](images/sanity/desktop/more.png) |
| Blotter | [mobile](images/sanity/mobile/blotter.png) | [desktop](images/sanity/desktop/blotter.png) |
| Timeline | [mobile](images/sanity/mobile/timeline.png) | [desktop](images/sanity/desktop/timeline.png) |
| Accounts | [mobile](images/sanity/mobile/accounts.png) | [desktop](images/sanity/desktop/accounts.png) |
| Import | [mobile](images/sanity/mobile/import.png) | [desktop](images/sanity/desktop/import.png) |
| Instalments | [mobile](images/sanity/mobile/instalments.png) | [desktop](images/sanity/desktop/instalments.png) |
| Investments | [mobile](images/sanity/mobile/investments.png) | [desktop](images/sanity/desktop/investments.png) |
| Matching suggestions | [mobile](images/sanity/mobile/matching-suggestions.png) | [desktop](images/sanity/desktop/matching-suggestions.png) |
| Integrity | [mobile](images/sanity/mobile/integrity.png) | [desktop](images/sanity/desktop/integrity.png) |
| Ask | [mobile](images/sanity/mobile/ask.png) | [desktop](images/sanity/desktop/ask.png) |
| Settings | [mobile](images/sanity/mobile/settings.png) | [desktop](images/sanity/desktop/settings.png) |

## Interaction coverage

| Area | Evidence |
|---|---|
| Modal depth | [currency sheet](images/sanity/mobile/summary-reporting-currency.png), [display options](images/sanity/mobile/blotter-display-options.png), [filters](images/sanity/mobile/blotter-filters.png) |
| Filter selectors | [account](images/sanity/mobile/blotter-account-selector.png), [date](images/sanity/mobile/blotter-date-selector.png) |
| Transaction viewer | [detail](images/sanity/mobile/blotter-transaction-detail.png), [edit](images/sanity/mobile/blotter-transaction-edit.png), [statement data](images/sanity/mobile/blotter-statement-data.png), [desktop detail](images/sanity/desktop/blotter-transaction-detail.png) |
| Account hierarchy | [group](images/sanity/mobile/account-group.png), [subaccount](images/sanity/mobile/account-subaccount.png), [standalone](images/sanity/mobile/account-standalone.png) |
| Analytics controls | [report options](images/sanity/mobile/reports-options.png), [timeline amount](images/sanity/mobile/timeline-amount-mode.png), [timeline dimension](images/sanity/mobile/timeline-dimension-selector.png) |
| Report month selection | [mobile multi-select](images/mobile/reports-month-selection.png), [desktop multi-select](images/desktop/reports-month-selection.png) |
| Investment hierarchy | [mobile valuation history](images/mobile/investments-history.png), [desktop valuation history](images/desktop/investments-history.png) |
| Import and integrity | [institution selector](images/sanity/mobile/import-institution-selector.png), [all instalments](images/sanity/mobile/instalments-all.png), [all integrity periods](images/sanity/mobile/integrity-all-periods.png) |
| Settings | [API access](images/sanity/mobile/settings-api-access.png), [theme selector](images/sanity/mobile/settings-theme-selector.png) |

The machine-readable capture inventory is stored with the evidence at
[`images/sanity/manifest.json`](images/sanity/manifest.json).

## Narrow Android regressions

The focused mobile suite also runs at 360×800, matching the field captures that
exposed dense-filter, account-row, and report-total failures. It asserts stable
five-tab navigation throughout routing, compact active-filter presentation,
non-overlapping report figures, and single-line account metadata.

| Reports | Active filters | Accounts |
|---|---|---|
| ![360px reports](images/mobile/reports-narrow-after.png) | ![360px active filters](images/mobile/blotter-active-filters-narrow-after.png) | ![360px accounts](images/mobile/accounts-narrow-after.png) |
