# KoloVault Forensic Data Analytics Investigation (Weeks 1–4)

## Case Study Overview
During my Afriment data analytics internship on **Team A Forensics**, I investigated KoloVault's operational, ledger, referral, support, and partner bank settlement datasets across a structured four-week forensic cycle (covering both People-side and Money-side investigation workflows). Rather than treating every variance as fraud or cash loss, my approach separated **true financial exposure / real money** from **data hygiene, unit scaling (kobo vs. naira / 100×–10× mismatches), sign flips, and month-end settlement timing**.

---

## Forensic Methodology & Investigation Process (Weeks 1–4)

### Week 1: Data Familiarization, Anomaly Logging & Top Anomalies
* **Inspect & Understand:** Reviewed the Data Pack guide, Fact Sheet, and raw/cleaned tables (`KOLOVAULT_AGENT`, `KOLOVAULT_MARKETING_SPEND`, `KOLOVAULT_REFERRAL_PAYOUT`, `KOLOVAULT_SAVING_PLAN`, `KOLOVAULT_SUPPORT_TICKETS`, `KOLOVAULT_TRANSACTIONS`, `KOLOVAULT_USERS`, and partner bank settlement files).
* **Anomaly Log:** Checked timestamps/dates, values repeating where uniqueness was expected, series that started and stopped, contradictory statuses, odd amounts, and "too good to be true" patterns.
* **Quantify & Prioritize:** Moved to cleaned data, counted affected rows per anomaly, and narrowed down top anomalies for deep testing.

### Week 2: Hypothesis Testing, Sizing & Case Files
* **Prove vs. Disprove Framing:** Defined clear criteria that would support or disprove each anomaly before running deep checks.
* **Record & Entity Tracing:** Counted affected records and traced specific accounts, agents, devices, channels, products, and dates.
* **Naira Valuation & Case Files:** Calculated Naira lost, at risk, or owed, documented evidence and confidence levels, and noted data limitations (such as missing `amount_ngn` values, duplicate raw rows, and pre-signup transaction dates).

### Week 3: Cross-Table Reconciliation & Money vs. Data Error Separation
* **Ledger-to-Bank Matching:** Reconciled September 2026 settlement records (`9,486` clean bank lines / `9,456` matched to `Txn_id` = `merchant_reference`) against KoloVault ledger records.
* **Separate Real Money from Data Errors:** Tested ratios (e.g., `100×` and `10×` kobo/naira scaling), sign inversions (negative ledger entries vs. positive bank credits), settlement lag (`0–2` days, including `1–2 October` settlements for late September transactions), and missing channel visibility (e.g., `1,925` agent-channel transactions totaling `₦18,455,240` absent from the September bank file).
* **Consolidated Exposure:** Mapped total Naira at stake across cases while avoiding double counting.

### Week 4: Problem Deep-Dives, Fix Plans & Master Ranking
* **Problem 1 (Ledger Transactions With No Bank Match / ID Sequence Gaps):** Audited matched vs. unmatched ledger scope, settlement cut-off timing, and `2,510` missing IDs across `1,960` sequence gaps (`KV-T0167196` to `KV-T0179161`).
* **Problem 2 (Bank Rows With No KoloVault Record):** Isolated `30` unmatched bank lines totaling `₦617,200` (`₦20,573.33` average per row) and built a `30/60/90`-day clearance workflow.
* **Problem 3 (Amount Differences & Master Fix Ranking):** Classified all `382` mismatched reconciliation rows (`₦285,294,250` absolute exposure; `₦284,470,090` net bank-minus-ledger difference), ranked fixes by Naira exposure, and documented `30/60/90`-day milestones and process/data-quality gaps.

---

## Key Problems, Findings & Actions Taken

### 1. Unreversed Wallet Debits on Failed & Reversed Transactions (Week 2 & Week 3)
* **Problem:** Non-successful transactions (`failed` and `reversed`) where `wallet_debited = TRUE` indicated potential breakdowns in KoloVault's 24-hour automatic reversal mechanism.
* **Findings:**
  * Out of `6,361` clean failed/reversed transactions, `1,329` unique deduplicated transactions (`20.9%`, across `1,255` users) showed `wallet_debited = TRUE` (`614` failed = `₦4,177,440` principal + `₦29,892.60` fees; `715` reversed = `₦5,172,340` principal; `61` rows had blank `amount_ngn`).
  * USSD accounted for `53.6%` (`713` rows / `₦5,055,130`) of affected volume despite representing `32.2%` of overall platform transactions, with a sharp spike in June 2026 (`246` rows / `₦1,752,140`, `81.3%` on USSD).
  * `100%` (`383` of `383`) of support tickets linked to failed + debited transactions remained **OPEN**, whereas tickets linked to reversed rows were resolved—highlighting both unreturned customer funds/fees and potential ambiguity in whether `wallet_debited` is an initiation flag or live balance state.
* **Actions & Recommendations:** Audit actual wallet credit logs and partner bank settlement records, refund retained fees and unreturned failed debits (including customers without open tickets), automate a daily reversal job for failed debits older than 24 hours, and set USSD failure alerts.

### 2. Agent Bonus & Referral Payout Risk (Weeks 2–3 Cross-Check)
* **Problem:** High-volume agent/referral payouts (`1,860` agent commissions = `₦3,720,000` across `AG-017`, `AG-063`, and `AG-098`, plus `1,860` welcome bonuses = `₦1,860,000`, totaling `₦5,580,000`) tied to accounts sharing devices (`1,817` accounts across `35` shared phones) with unverified/Tier 0 KYC.
* **Findings:** Cross-checking transaction activity showed flagged accounts transacted at rates similar to peer agent accounts (`32.3%` within 30 days vs. `33.4%` peers; `21.4%` deposit rate vs. `22.2%` peers), and only `207` referred user IDs sat on the flagged phones—weakening the "purely dormant fake account" hypothesis while confirming weak KYC/device/payout controls.
* **Actions & Recommendations:** Enforce KYC Tier 1 + first successful deposit rules before bonus payout, cap accounts per device, hold `00:00–04:59` sign-up payouts for review, and verify eligibility before clawbacks or agent pauses.

### 3. September 2026 Bank Settlement Reconciliation & Mismatches (Weeks 3–4)
* **Problem:** Reconciling `9,486` partner bank settlement lines (`₦93.7M`) against KoloVault ledger records exposed both system scaling/sign errors and genuine reconciliation exceptions.
* **Findings:**
  * `9,456` bank lines matched `Txn_id = merchant_reference`, with `9,074` exact zero-difference matches (`9,384` agreeing once kobo conversions and `1–2 October` timing settlements of `305` rows / `₦2,776,870` are accounted for).
  * Across `382` mismatched rows (`₦285,294,250` absolute exposure; `₦284,470,090` net difference), `310` rows (`₦281,365,920`) were exact `100×` scale mismatches (kobo vs. naira), `7` rows (`₦909,630`) were `10×` scale mismatches, `3` rows (`₦2,820,790`) were irregular mismatches, `9` rows (`₦174,360`) were refund/reversal sign issues, and `53` rows (`₦23,550`) were fixed fee/charge differences.
  * `30` bank lines (`₦617,200`) had no KoloVault ledger match, and `1,925` agent-channel transactions (`₦18,455,240`) did not appear in the September bank file (requiring confirmation of whether agents settle via a separate route).
  * In the `Txn_id` sequence (`KV-T0167196` to `KV-T0179161`), `2,510` IDs were absent across `1,960` small gaps (`71–96` missing per day), indicating routine sequence gaps rather than a single-day file drop.
* **Actions & Recommendations:** Add automated ingestion checks for `100×`/`10×` unit ratios and sign conventions, enforce a written month-end cut-off rule, run a daily unmatched-bank exception queue with a 48-hour clearance target, validate fee deductions against partner tariffs, and confirm the agent settlement channel.

---

## Repository Structure
* `README.md` — Executive case study, Week 1–4 forensic workflow, findings, and recommendations.
* `docs/methodology-and-weekly-logs.md` — Detailed weekly breakdown, data caveats, and 30/60/90-day fix plans.
* `datasets/` — KoloVault raw & cleaned tables and partner bank settlement files.
* `reconciliation/` — Week 3 reconciliation workbook and case classification summaries.
