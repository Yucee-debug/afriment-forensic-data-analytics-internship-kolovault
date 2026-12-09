# KoloVault Forensic Methodology & Investigation Logs

## Forensic Role & Approach
Working on **Team A Forensics** during my Afriment internship, I investigated KoloVault's user, agent, transaction, referral payout, savings plan, support ticket, and partner bank settlement datasets across **Weeks 1–4** (collaborating across People-side and Money-side forensic workflows)[cite: 1, 2, 3, 4]. My core rule was to **separate confirmed financial exposure/real money from data hygiene, currency unit errors (`100×` / `10×` kobo vs. naira), sign inversions, and month-end settlement timing**[cite: 3, 4].

## How I Reviewed Every Dataset & Reconciliation File
1. **Inventory & Scope:** Listed sheets, row counts, and column meanings before filtering or aggregating—and explicitly noted what a file cannot answer (for example, `WEEK_3_RECONCILIATION_COMPLETED.xlsx` holds `9,456` matched rows, so unmatched ledger items must be pulled from the full ledger vs. bank comparison).
2. **Data Health Checks:** Checked for blanks, duplicate keys/rows, impossible/negative values, ID sequence gaps, and date ranges (`18 Jan 2025 – 6 Nov 2026` on transactions; `1–30 Sep 2026` transactions and `1 Sep – 2 Oct 2026` bank settlements).
3. **Independent Recalculation:** Recomputed `Bank - Ledger` differences and `Bank / Ledger` ratios row by row rather than trusting pre-calculated totals.
4. **Time & Volume Pattern Checks:** Grouped anomalies by date, time of day, channel, and transaction type to separate isolated spikes (like the `12–14 Sep` `100×` cluster or `June 2026` USSD spike) from steady/recurring items.
5. **Value Over Count & Evidence Boundaries:** Ranked fixes by Naira exposure rather than row count alone, recorded what would prove each claim wrong, and kept unverified items separate from confirmed figures.

## Key Data Limitations Logged
* **Missing & Duplicate Records:** `61` rows in the `1,329` unreversed-debit subset had blank `amount_ngn` (`29` failed, `32` reversed), and `17` duplicate raw rows (`₦115,320`) were removed during cleaning[cite: 2].
* **Account & Referral Caveats:** `46%` of all users showed a transaction dated before their sign-up date, and only `207` referred user IDs matched the `35` flagged shared phones, requiring caution when tying payouts strictly to flagged devices[cite: 3, 4].
* **Unconfirmed Settlement Channels & Gaps:** `1,925` agent-channel transactions (`₦18,455,240`) were absent from the September bank file (pending confirmation of whether agents use a separate settlement route), and `2,510` IDs were missing across `1,960` sequence gaps (`KV-T0167196` to `KV-T0179161`, `71–96` missing IDs per day) without a single-day spike.
