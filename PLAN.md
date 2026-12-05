# Plan
Append-only log of completed phases. Most recent phase last. Do not rewrite history.
## Phase 5 — AI Coach, persistent logging & cross-account UX (2026-05-17)
Scope: Budget Coach panel, deterministic spending forecast, dedicated Categories settings page, cross-account transactions page, persistent `app_logs` table, admin-mode gating, and Plaid consent-error UX.
Highlights:
- AI Budget Coach integrated into the budget page via `src/components/BudgetCoachSection.tsx` (collapsible, fixed-height, three panels: forecast, insights, chat). Anthropic-backed routes live under `src/app/api/ai/` (`chat/`, `insights/monthly/`, `forecast/`, `debt-plan/`). Context builder at `src/lib/ai/context.ts` includes per-category spent vs. budgeted, income sources, APRs, historical averages, and pace.
- Spending forecast is intentionally **pure math** (no LLM cost). Fix in `src/app/api/ai/forecast/route.ts` and `src/lib/ai/context.ts` prevents false alarms for fixed monthly bills by skipping naive day-of-month extrapolation on single-transaction-per-month patterns.
- New cross-account transactions page at `src/app/(app)/transactions/page.tsx`, rendered by `src/components/TransactionsList.tsx`. Supports `category`/`month`/`account` query params with inline edit, recategorize, and delete via existing Server Actions.
- Budget-grid category management lifted out into a dedicated page: `src/app/(app)/settings/categories/page.tsx` with `src/components/CategoryManager.tsx`. Filters out `isSystem` and `isTransfer` groups.
- Persistent app logger at `src/lib/logger.ts` (`appLog()`); `warn`/`error` rows persist into the new `app_logs` table (`src/db/schema.ts:280`) via a fire-and-forget insert. All AI routes wrap in `try/catch` and emit through `appLog()`.
- Admin-mode toggle via `src/lib/admin-mode.ts` (`localStorage: budget_admin_mode`) hides destructive Plaid maintenance actions behind a switch in Security settings.
- Transfer detection broadened: `revertIncorrectTransfers()` in `src/lib/actions.ts` un-flags any historically imported transfer whose payee no longer matches `TRANSFER_RE`. CC bill payments must NOT be transfers — they should still feed the CC Payment category.
- Plaid `ADDITIONAL_CONSENT_REQUIRED` / `PRODUCT_NOT_READY` errors on investments/liabilities sync surface as inline re-link prompts; consent re-link loop fixed in `src/components/AccountRegister.tsx` with better unsupported-institution messaging.
- Plaid sync hardening: auto-heal missing `plaidAccountId` by matching against `accountsGet`; per-account "Clear transactions" button (`src/components/AccountRegister.tsx`); `cleanup-orphans` endpoint and Repair flow that resyncs all active connections while preserving per-transaction category assignments.
- Link token configuration corrected: use `additional_consented_products` (defers billing) instead of `optional_products` for Investments/Liabilities at initial Link.
