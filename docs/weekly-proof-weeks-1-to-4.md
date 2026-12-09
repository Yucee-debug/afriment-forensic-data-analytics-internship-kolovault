# Turning Project Into Proof: Weeks 1–4 (Problems, Actions & Results)

---

## Week 1: Data Familiarization, Anomaly Logging & Top Anomalies

### Problems
* Raw KoloVault tables and settlement sheets contained uninspected formatting, duplicate entries, mixed statuses, odd amounts, and potential anomalies across both **People tables** and **Money tables**[cite: 1, 2].
* Without an initial anomaly log and row counts on cleaned data, teams risked chasing noise instead of high-impact anomalies[cite: 1].

### Actions
* Reviewed the Data Pack guide and Fact Sheet and opened the KoloVault tables (`KOLOVAULT_AGENT`, `KOLOVAULT_MARKETING_SPEND`, `KOLOVAULT_REFERRAL_PAYOUT`, `KOLOVAULT_SAVING_PLAN`, `KOLOVAULT_SUPPORT_TICKETS`, `KOLOVAULT_TRANSACTIONS`, `KOLOVAULT_USERS`) and bank settlement data[cite: 1].
* Built the **Anomaly Log** across People and Money tables—checking timestamps, dates, repeating values where uniqueness was expected, start/stop patterns, contradictory statuses, unusual amounts, and "too good to be true" figures[cite: 1].
* Switched to cleaned data, attached row counts to each anomaly, and selected the top anomalies for Week 2 testing[cite: 1].

### Results
* Moved from **unstructured raw tables with uncounted anomalies** to **a quantified Anomaly Log on cleaned data with prioritized top anomalies** ready for hypothesis testing[cite: 1].

---

## Week 2: Hypothesis Testing, Sizing & Case Files

### Problems
* Needed to test whether top anomalies held up under evidence, quantify exact record counts and Naira exposure, and separate confirmed patterns from data noise[cite: 1, 2].
* Specifically, non-successful transactions (`failed` and `reversed`) where `wallet_debited = TRUE` pointed to potential failures in KoloVault's 24-hour automatic reversal process[cite: 2].

### Actions
* Framed each Week 1 idea around **what would prove it** and **what would disprove it**, then counted affected records and traced users, agents, channels, transaction types, and dates[cite: 1, 2].
* Quantified Naira values (`lost`, `at risk`, or `owed`), checked linked support tickets (`related_txn_id`), tested overnight batch timing (`00:00–04:59`), and documented Case Files (`TeamA_W2_Case_File_02.docx`) including confidence levels and disproof criteria[cite: 1, 2].

### Results
* Out of `6,361` clean failed/reversed transactions, identified **`1,329` deduplicated rows (`20.9%`) across `1,255` users** with `wallet_debited = TRUE` (reduced from `1,346` raw rows / `₦115,320` in `17` duplicate rows after cleaning)[cite: 2].
* Quantified **`₦9,349,780` in principal plus `₦29,892.60` in fees** (`₦9,379,672.60` combined, or `16.8%` of `₦55,772,200` total failed/reversed volume): **`614` failed rows (`₦4,177,440` + `₦29,892.60` fees)** with **`383 of 383` (`100%`) linked support tickets still OPEN**, and **`715` reversed rows (`₦5,172,340`)** with **`180` linked tickets resolved**[cite: 2].
* Pinpointed USSD concentration at **`53.6%` (`713` rows / `₦5,055,130`) vs. `32.2%` overall platform share**, and a **June 2026 spike from `73–91` rows/month (Mar–May 2026) to `246` rows (`₦1,752,140`, `81.3%` USSD)**—while ruling out an overnight-only bug (`23.3%` overnight vs. `24.3%` platform-wide) and flagging `61` blank-amount rows[cite: 2].

---

## Week 3: Cross-Table Reconciliation & Money vs. Data Errors

### Problems
* Needed to reconcile September 2026 partner bank settlement data against KoloVault ledger records without mislabeling unit scaling errors, sign flips, or timing lags as fraud or cash loss[cite: 3, 4].
* Needed to consolidate Naira at stake across cases without double counting and check weak spots like agent-channel settlement visibility and agent bonus payouts[cite: 3, 4].

### Actions
* Reconciled `9,486` clean September bank settlement lines (`₦93.7M`) against KoloVault transactions, verified `Bank - Ledger` differences and ratios, and separated **data errors**, **timing items**, and **real money**[cite: 3, 4].
* Cross-checked agent bonus/referral payouts (`AG-017`, `AG-063`, `AG-098`) against transaction activity and shared-phone counts, and audited non-bank-settled agent volume (`1,925` transactions / `₦18,455,240`)[cite: 3, 4].
* Documented findings in `TeamA_W3_Case_File_Person1.docx` and `TeamA_W3_Case_File_Person2.docx`[cite: 3, 4].

### Results
* Matched **`9,456` of `9,486` bank lines** to KoloVault `Txn_id`s (`30` bank lines unmatched), with **`9,074` exact zero-difference rows** (`9,384` agreeing once `310` kobo-converted lines and `305` `1–2 October` timing lines worth `₦2,776,870` are accounted for)[cite: 3, 4].
* Separated **`₦3,077,510` in real-money settlement differences** across **`264` items** (`30` unknown bank lines = `₦617,200`; `178` ledger transactions missing at bank = `₦1,914,560`; `1` `10×` over-settled deposit `KV-T0172032` = `₦521,100` difference; `55` short-settlements = `₦24,650`) from data errors (`6` `10×` ledger rows = `₦388,530`; `10` sign-flipped rows = `₦89,850` each way; plus `2` missed kobo lines `KV-T0172579` and `KV-T0172735`)[cite: 3].
* Consolidated **`₦13,139,993` total at stake** across three cases (`₦5,580,000` Case 1 across `3,720` payouts: `1,860` agent commissions = `₦3,720,000` + `1,860` welcome bonuses = `₦1,860,000`; `₦4,482,483` Case 2 across `612` failed debits: `₦4,452,640` + `₦29,843` fees; `₦3,077,510` Case 3 across `264` items)—split into **`₦4,912,860` at risk**, **`₦3,774,493` recoverable**, and **`₦4,452,640` owed to customers**, while isolating `1,925` agent-channel transactions (`₦18,455,240`) as unconfirmed[cite: 4].
* Refined Case 1 nuance: flagged accounts showed `32.3%` 30-day transaction activity (vs. `33.4%` peers) and `21.4%` deposit rate (vs. `22.2%` peers), with `207` referred user IDs on the `35` flagged phones[cite: 3, 4].

---

## Week 4: Problem Deep-Dives, Fix Plans & Master Ranking

### Problems
* Each core problem needed a structured breakdown of facts, sequence/timing mechanics, root causes, owners, `30/60/90`-day milestones, and monthly exposure ranked by Naira impact.

### Actions
* **Problem 1 (`Week4_Problem1_No_Bank_Match.xlsx`):** Audited matched-row scope (`9,456` rows), `0–2` day settlement cut-off lag (`30 Sep` settling up to `2 Oct`), and `Txn_id` sequence continuity (`KV-T0167196` to `KV-T0179161`).
* **Problem 2 (`Week4_Person2_Bank_Rows_and_Master_Ranking.xlsx`):** Quantified the `30` bank-only rows (`₦617,200` total; `₦20,573.33` average), drafted the `30/60/90`-day fix plan, built the **Master Fix Ranking**, and logged process and data-quality gaps.
* **Problem 3 (`Week4_Person1_Amount_Differences_Fix_Plan.xlsx`):** Analyzed all `382` mismatched reconciliation rows (`₦285,294,250` absolute exposure; `₦284,470,090` net difference) and built the `30/60/90`-day fix plan by Naira exposure.

### Results
* **Problem 1 ID Audit:** Found **`2,510` missing IDs across `1,960` gaps** (average `1.3` IDs per gap, max `7`), evenly spread at **`71–96` missing IDs/day** (`~18%–26%` of daily ID spans) with no single-day spike, and confirmed `0–2` day settlement timing.
* **Problem 3 Breakdown (`382` rows / `₦285,294,250` absolute exposure; `9,074` exact matches out of `9,456`):**
  1. `100×` scale mismatch (`310` rows): **`₦281,365,920`** baseline exposure (`12–14 Sep` cluster)
  2. Irregular amount mismatch (`3` rows): **`₦2,820,790`** baseline exposure
  3. `10×` scale mismatch (`7` rows): **`₦909,630`** baseline exposure
  4. Refund / reversal sign (`9` rows): **`₦174,360`** baseline exposure
  5. Fixed fee / charge difference (`53` rows): **`₦23,550`** baseline exposure
* **Master Ranking & Controls:** Ranked fixes from highest Naira exposure (`₦281,365,920` `100×` unit check down to `₦23,550` tariff fee check, plus `₦617,200` for `30` unmatched bank lines) with assigned owners (`Payments Engineering`, `Reconciliation Lead`, `Finance Ops`, `Partner-bank RM`) and `30/60/90`-day milestones.
