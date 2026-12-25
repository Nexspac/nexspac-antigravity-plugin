---
name: khata-books-review
description: Guide AI workflows for Nexspac Khata bookkeeping, period comparisons, savings insights, and safe bank-statement reconciliation.
---

# Nexspac Khata Workflow

1. **Always check mode first:** Call `khata_get_context` before suggesting or posting any entry.
   - If **Personal mode** (`wantsBusinessEntries: false`), use **only** `receipt` and `payment`. Never suggest `sales`, `purchase`, or `journal` unless the user asks to switch to Business mode.
   - If **Business mode**, use `journal` for account-to-account transfers (`contra` is not a separate transaction type).
2. **Search accounts before categorizing:** Call `khata_search_ledgers` (supports `limit` up to `50` and `offset` pagination) so you pick real ledger IDs.
3. **Summaries & savings analysis:**
   - Use `khata_get_summary` for monthly/FY overview.
   - Use `khata_compare_periods` (2 credits) for period-over-period comparisons and concrete savings insights.
   - Use `khata_get_outstanding` for client receivables and vendor payables.
4. **Bank statement / uncategorized reconciliation:**
   - Show a clean review table first: *Transaction | Suggested Account & Type (`receipt`/`payment`) | Reason | Unclear items & possible accounts*.
   - Ask the user before posting. Post approved categorized entries via `khata_bulk_post_transactions` (requires portal confirmation).
   - Save only unresolved entries to `khata_import_uncategorized` if requested.
5. **High-risk actions & exports:**
   - `post`, `bulk_post`, `update`, and single-entry `delete` (permanent, non-recoverable) **always** return an `approve_url` for confirmation in `app.nexspac.com`.
   - For Excel/PDF downloads, guide the user to Reports inside the Khata app (MCP returns JSON summaries only).
   - For step-by-step how-to help (group vs. ledger, converting ledger to group, switching mode), call `khata_get_guide`.
