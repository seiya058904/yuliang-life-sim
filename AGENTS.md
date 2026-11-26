# 《余量》Repository Guide

## Scope & Product Invariants
- React + TS + Vite + Zustand life sim (`PRODUCT.md`, `DESIGN.md`, `package.json`). Preserve Chinese copy, authored IDs, save compatibility, and black/white pixel console (desktop/landscape only; portrait is not an independent target).
- **Gameplay & finance**: browsing consumes no time; preserve pending decision gates (events/offers/rewards/monthly summary) across transitions/reloads; event choices apply once (`pendingReward` is ack-only, `GameEffect` is presentation-only). Keep income, consumption, investment transfer/liquidation/gains/dividends/valuation distinct.
- **Mortgage & investment**: use `mortgageInstallment` actual principal + rounded interest (final installment may be smaller); share rounded unit quote, actual quantity (`minimumUnits`), and `reserveRequired(state, content)` between UI and engine; keep unit price distinct from `currentValuation` and preserve sell-one.
- **Study modifiers**: derive durable modifiers from owned non-consumables via `inventoryModifiers` (once per ID, never copy into saved `modifiers`); keep `studyGainRemainder` migration and forecast parity.
- **Canonical save**: IndexedDB `saves/main` checked by generation/revision in one atomic readwrite transaction (report success only on completion; never fall back to competing `localStorage` writes). Use isolated origin/profile or test seed — never overwrite a player's normal save.

## Verification & Fixed Dependencies
- Use `package.json` scripts (`npm ci`, `npm test`, `npm run test:ci`, `npm run content:validate`, `npm run build`, `npm run e2e`). `test:ci` is Vitest without file parallelism (no Jest flags); `build` uses Pages base `/yuliang-life-sim/`; set `YULIANG_E2E_SERVER=preview` (port `4174`) for production acceptance. CI runs 7 desktop specs (`ui-architecture`, `boot-failure`, `save-concurrency`, `lifecycle-acceptance`, `investment-study`, `adversarial-ui`, `save-request-errors`).
- **Playwright pin**: keep `@playwright/test` exact `1.64.1` in `package.json` with Chromium build `1248` in `%LOCALAPPDATA%\ms-playwright`; never alter version or browser cache without explicit authorization.

## History, Delivery & Known Decisions
- **Preserve**: `.git-broken-20260910/` (forensic backup), `pre-rebuild-20260910` tag, `scripts/reference/` (visual baseline), maintained `scripts/ui-*` tools, and `docs/` handoff ZIPs.
- Pushing `main` triggers `.github/workflows/deploy-pages.yml`; never push, merge, tag, release, or alter remotes without explicit authorization.
- **Audit A04 (2026-10-24)**: malformed unknown-item price in synthetic corrupted save can yield `NaN`/`null` cash on migration; intentionally deferred unless save maintenance is re-authorized.
