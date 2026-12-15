# 《余量》Repository Guide

## Scope & Product Invariants
- Preserve Chinese copy, authored IDs, save compatibility, and black/white pixel console (desktop/landscape only; portrait is not an independent target).
- **Gameplay & finance**: browsing consumes no time; preserve pending decision gates (events/offers/rewards/monthly summary) across transitions/reloads; event choices apply once (`pendingReward` is ack-only, `GameEffect` is presentation-only). Keep income, consumption, investment transfer/liquidation/gains/dividends/valuation distinct.
- **Mortgage & investment**: use `mortgageInstallment` actual principal + rounded interest (final installment may be smaller); share rounded unit quote, actual quantity (`minimumUnits`), and `reserveRequired(state, content)` between UI and engine; keep unit price distinct from `currentValuation` and preserve sell-one.
- **Study modifiers**: derive durable modifiers from owned non-consumables via `inventoryModifiers` (once per ID, never copy into saved `modifiers`); keep `studyGainRemainder` migration and forecast parity.
- **Canonical save**: IndexedDB `saves/main` checked by generation/revision in one atomic readwrite transaction (report success only on completion; never fall back to competing `localStorage` writes). Use isolated origin/profile or test seed — never overwrite a player's normal save.

- Use `npm run test:ci` for serial Vitest files and `YULIANG_E2E_SERVER=preview` for production E2E. Keep the exact Playwright pin and local Chromium cache unchanged without explicit authorization.
- **Preserve**: `.git-broken-20260910/` (forensic backup), `pre-rebuild-20260910` tag, `scripts/reference/` (visual baseline), maintained `scripts/ui-*` tools, and `docs/` handoff ZIPs.
- Pushing `main` triggers `.github/workflows/deploy-pages.yml`. Tags require explicit authorization.
- **Audit A04 (2026-10-24)**: malformed unknown-item price in synthetic corrupted save can yield `NaN`/`null` cash on migration; intentionally deferred unless save maintenance is re-authorized.
