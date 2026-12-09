# KoloVault Forensic Investigation: Weekly Logs, Data Caveats & Action Plan

## 1. Step-by-Step Forensic Workflow (Weeks 1–4)

### Week 1: Exploration, Anomaly Logging & Initial Prioritization
* **Data Familiarization:** Inspected the Data Pack guide, Fact Sheet, and KoloVault tables (`KOLOVAULT_AGENT`, `KOLOVAULT_MARKETING_SPEND`, `KOLOVAULT_REFERRAL_PAYOUT`, `KOLOVAULT_SAVING_PLAN`, `KOLOVAULT_SUPPORT_TICKETS`, `KOLOVAULT_TRANSACTIONS`, `KOLOVAULT_USERS`) along with partner bank settlement data.
* **Anomaly Log:** Screened timestamps/dates, duplicate or repeating values where uniqueness was expected, start/stop patterns, conflicting statuses, unusual amounts, and outlier figures.
* **Transition to Clean Data:** Moved to cleaned tables, counted affected rows per anomaly, and selected top anomalies for deeper testing.

### Week 2: Hypothesis Testing, Sizing & Case File Documentation
* **Test Design:** Defined what evidence would prove or disprove each anomaly before drawing conclusions.
* **Entity & Volume Sizing:** Counted affected records and identified specific users, agents, devices, channels, transaction types, and dates.
* **Naira Sizing & Case Files:** Quantified amounts lost, at risk, or owed, recorded confidence levels, and documented what would overturn each claim.

### Week 3: Reconciliation, Money vs. Data Errors & Consolidated Exposure
* **Settlement Matching:** Reconciled `9,486` clean September 2026 bank settlement lines (`9,456` matched on `Txn_id = merchant_reference`) against ledger transactions.
* **Error vs. Real Money Separation:** Tested unit ratios (`100×` and `10×` scaling, including kobo vs. naira conversion), sign flips (negative ledger rows vs. positive bank amounts), timing lags (`0–2` days, including `305` lines / `₦2,776,870` settling on `1–2 October`), and missing channel coverage (`1,925` agent-channel transactions totaling `₦18,455,240` absent from the September bank file).
* **Cross-Case Consolidation:** Reconciled exposure across cases without double counting (for example, keeping `31` stuck September debits / `₦232,790` inside the stuck-debit case rather than counting them twice).

### Week 4: Targeted Deep-Dives, Fix Plans & Master Ranking
* **Problem 1 — KoloVault Transactions With No Bank Match:** Verified matched-row scope (`9,456` rows), checked `0–2` day cut-off rules, and analyzed `2,510` missing IDs across `1,960` gaps (`KV-T0167196` to `KV-T0179161`, `71–96` missing IDs per day).
* **Problem 2 — Bank Rows With No KoloVault Record:** Isolated `30` unmatched bank lines totaling `₦617,200` (`₦20,573.33` average per row) and mapped a `30/60/90`-day classification and clearance plan.
* **Problem 3 — Amount Differences & Master Ranking:** Reviewed all `382` mismatched reconciliation rows (`₦285,294,250` absolute exposure; `₦284,470,090` net difference), ranked fixes by Naira exposure, and logged process and data-quality gaps.

---

## 2. Key Data Quality Caveats & Analytical Guardrails
* **Always Recompute & Separate Exposure From Confirmed Loss:** Rebuilt row-level differences (`Bank - Ledger`), checked `Bank / Ledger` ratios, and treated anomalies as exposure or investigation leads until verified against bank statements or source logs.
* **Unreconciled / Unverified Items:**
  * `61` rows in the `1,329` unreversed-debit subset had blank `amount_ngn` (`29` failed, `32` reversed), and `17` duplicate raw rows (`₦115,320`) were excluded during deduplication.
  * `46%` of all users had at least one transaction dated earlier than their sign-up date, and only `207` referred user IDs sat on the `35` flagged shared phones—requiring caution when interpreting account age and referral links.
  * `1,925` agent-channel transactions (`₦18,455,240`) were absent from the September bank settlement file and remain an open question pending confirmation of the agent settlement route.
  * `2,510` ID sequence gaps across `1,960` intervals were evenly distributed (`~18%–26%` of each day's ID span) and serve as a sequence lead rather than proof of missing money on their own.

---

## 3. Master Fix Plan & 30 / 60 / 90-Day Priorities (Ranked by September Exposure)
1. **100× Scale Mismatch (`310` cases | `₦281,365,920` baseline exposure)** — *Payments Engineering & Reconciliation Lead:* Standardize kobo/naira ingestion, validate `12–14 September` bank statements, and add an automated `100×` ratio check.
2. **Irregular Amount Mismatches (`3` cases | `₦2,820,790` baseline exposure)** — *Reconciliation Lead:* Trace each row to bank lines and customer receipts, classify keying vs. genuine differences, and add a second-person check on high-value entries.
3. **10× Scale Mismatches (`7` cases | `₦909,630` baseline exposure)** — *Payments Engineering:* Verify rows against bank statements, patch decimal/parser handling, and add a `10×` ratio alert.
4. **Bank Rows With No KoloVault Record (`30` rows | `₦617,200` baseline exposure)** — *Reconciliation Lead & Partner-Bank RM:* Request payer/narration details, book valid receipts or return wrong credits, and launch a daily exception queue with a `48`-hour clearance rule.
5. **Refund / Reversal Sign Issues (`9` rows | `₦174,360` baseline exposure)** — *Finance Ops & Partner-Bank RM:* Confirm debit/credit markers, recover any double-counted credits, and enforce a sign-convention check in reconciliation.
6. **Fixed Fee / Charge Differences (`53` rows | `₦23,550` baseline exposure)** — *Finance Ops:* Compare deductions (`₦50–₦1,000`) against the agreed partner tariff, claim excess charges, and automate monthly tariff checks.
7. **Unreversed Failed/Reversed Wallet Debits & Agent Bonus Controls** — *Payments Engineering, Support, Agent Ops & Product:* Run a daily check for failed debits older than `24` hours, refund retained fees and unreturned debits, alert on USSD failure spikes, and gate bonuses behind KYC Tier 1, first deposit, and device caps.
