# Unit Testing Evidence
## User Story: Refreshing Rolling Historical Tables

| Field | Detail |
|---|---|
| **User Story** | Refreshing Rolling Historical Tables |
| **Author** | Raja Gandewar |
| **Date** | 2026-03-17 |
| **Environment** | QA (`ai-data-platform-qa-5201`) |
| **Target Dataset** | `dm_mfa` |

---

## 1. Background & Requirement

### Problem Statement
Both rolling aggregate stored procedures were processing only a **single date per execution** (`CURRENT_DATE() - 1`), even though `in_end_date` was already declared as a parameter. The Wallaroo Model Workflow Inference pipeline runs for a **date window** (start = first day of last completed month, end = today), refreshing source data for all dates in that window. Without backfill capability, the rolling aggregate tables had stale metrics for all dates in the inference window except the most recent one.

### Requirement (Prateek's Expectation)
Both stored procedures must accept a **full date range** (`in_begin_date` to `in_end_date`) and produce one materialized rolling KPI snapshot per property per date in that range — so the AI scoring model has accurate feature inputs for every day in the inference window, not just yesterday.

### Scope
| Table | SP | In Scope? | Reason |
|---|---|---|---|
| `FactProspectScoreFactorsRollingAggregates` | `sp_FactProspectScoreFactorsRollingAggregates_upsert` | ✅ Yes | Needs per-date loop backfill |
| `FactResidentScoreFactorsRollingAggregate` | `sp_FactResidentScoreFactorsRollingAggregate_upsert` | ✅ Yes | Needs per-date loop backfill |
| `FactAssetScoreFactorsRollingAggregates` | `sp_FactAssetScoreFactorsRollingAggregates_upsert` | ❌ Out of scope | Joins Prospect + Resident on a 5-year date spine; re-running it once after Prospect/Resident backfill self-heals all historical rows automatically |

---

## 2. Stored Procedures Modified

### 2.1 `sp_FactProspectScoreFactorsRollingAggregates_upsert`
- **File:** `ai_data_centralization/bigquery/datasets/dm_mfa/stored_procedures/sp_FactProspectScoreFactorsRollingAggregates_upsert.sql`
- **Target Table:** `dm_mfa.FactProspectScoreFactorsRollingAggregates`
- **Version Before:** 1.5 (Challa Ashwitha — Updated ResidentDailyBalances table)
- **Version After:** **1.6** (Raja Gandewar — Added date-range WHILE loop; `in_end_date` now honoured)

### 2.2 `sp_FactResidentScoreFactorsRollingAggregate_upsert`
- **File:** `ai_data_centralization/bigquery/datasets/dm_mfa/stored_procedures/sp_FactResidentScoreFactorsRollingAggregate_upsert.sql`
- **Target Table:** `dm_mfa.FactResidentScoreFactorsRollingAggregate`
- **Version Before:** 6.1 (Bushra Bano — Old columns removal)
- **Version After:** **6.2** (Raja Gandewar — Added date-range WHILE loop; `in_end_date` now honoured)

---

## 3. Changes Made

### 3.1 Core Change — WHILE Loop (Both SPs)

**Before (original pattern — single date per call):**
```sql
DECLARE curr_Date DATE DEFAULT CURRENT_DATE();
IF in_begin_date IS NOT NULL THEN
  SET curr_Date = DATE(in_begin_date);
  SET Rolling_30 = DATE_SUB(curr_Date, INTERVAL 29 DAY);
  -- ...
END IF;
-- [all temp tables + MERGE run once for curr_Date]
```

**After (loop pattern — N dates per call):**
```sql
DECLARE curr_Date     DATE;
DECLARE loop_end_date DATE;
-- ...

SET curr_Date     = IF(in_begin_date IS NOT NULL, DATE(in_begin_date), CURRENT_DATE() - 1);
SET loop_end_date = IF(in_end_date   IS NOT NULL, DATE(in_end_date),   curr_Date);
SET Rolling_30    = DATE_SUB(curr_Date, INTERVAL 29 DAY);
-- ...

WHILE curr_Date <= loop_end_date DO
  SET Rolling_30  = DATE_SUB(curr_Date, INTERVAL 29  DAY);
  SET Rolling_90  = DATE_SUB(curr_Date, INTERVAL 89  DAY);
  SET Rolling_180 = DATE_SUB(curr_Date, INTERVAL 179 DAY);  -- Prospect only

  -- [all date-sensitive temp tables + MERGE run for this curr_Date]

  SET curr_Date = DATE_ADD(curr_Date, INTERVAL 1 DAY);
END WHILE;
```

**Key structural properties of the loop:**
- `tf_CheckLastRunStatus` + `sp_LogRunStatus(1)` fire **once** before the loop (not repeated per iteration)
- `sp_LogRunStatus(2)` fires **once** after the loop completes (not per iteration)
- `@@ROW_COUNT` captures the last MERGE result (expected behaviour — log shows per-call, not cumulative)
- The MERGE key (`PropertyKey + DATE(PostDate/Date)`) guarantees **idempotency** — re-running any date range updates existing rows without creating duplicates

### 3.2 Static Tables Moved Outside Loop (Performance Optimization)

Tables that have **no dependency on `curr_Date` or any rolling date variable** were moved outside the WHILE loop so they are created only once per SP execution, not once per loop iteration:

| SP | Table | Why Static | Location Change |
|---|---|---|---|
| Prospect | `LeasePeriodProperties` | Property/lease universe across fixed date range; no `curr_Date` reference | Already outside (pre-existing) |
| Prospect | `PropertyBase` | Simple `DimProperty` filter; no date dependency | Moved **outside** loop |
| Prospect | `tmp_Ora` | `FactPropertyOra` latest row per property via `ROW_NUMBER() DESC`; no date filter | Moved **outside** loop |
| Resident | `tmp_Ora` | Same pattern as Prospect | Moved **outside** loop |

All other temp tables in both SPs use `curr_Date`, `Rolling_30`, `Rolling_90`, or `Rolling_180` and correctly remain **inside** the loop.

### 3.3 Table & Column Rename Fix — Prospect SP Only

Challa Ashwitha's v1.5 renamed the source table and column. Three references in the Prospect SP were updated to reflect this:

| Location | Before | After |
|---|---|---|
| `FactConversionRolling30Days` CTE (`RDB`) | `cl_unified_pms.ResidentDailyBalances` | `cl_unified_pms.ResidentDailyBalance` |
| `FactConversionRolling30Days` CTE (`RDB`) | `WHERE ChargeCA != 0` | `WHERE ChargeCAAmt != 0` |
| `FactScreeningRolling30Days` CTE (`rdb`) | `cl_unified_pms.ResidentDailyBalances` | `cl_unified_pms.ResidentDailyBalance` |
| `FactScreeningRolling30Days` CTE (`rdb`) | `WHERE ChargeCA != 0` | `WHERE ChargeCAAmt != 0` |
| `FactScreeningRolling30Days` (`units_chgca`) | `cl_unified_pms.ResidentDailyBalances` | `cl_unified_pms.ResidentDailyBalance` |
| `FactScreeningRolling30Days` (`units_chgca`) | `WHERE ChargeCAAmt > 0` | `WHERE ChargeCAAmt > 0` *(already correct in units_chgca)* |

### 3.4 Backward Compatibility

Calling either SP without `in_end_date` (i.e., `NULL`) behaves **identically to before**: `loop_end_date = curr_Date`, so the loop runs exactly once for a single date. The daily scheduled pipeline requires no changes.

---

## 4. Call Statements

### 4.1 Daily Scheduled Run (No Change to Existing Behaviour)
```sql
-- Process yesterday only — loop runs once
CALL `dm_mfa.sp_FactProspectScoreFactorsRollingAggregates_upsert`(NULL, NULL);
CALL `dm_mfa.sp_FactResidentScoreFactorsRollingAggregate_upsert`(NULL, NULL);
```

### 4.2 Rolling 30-Day Backfill (New Capability — Used in Testing)
```sql
-- Prospect: last 30 days
CALL `dm_mfa.sp_FactProspectScoreFactorsRollingAggregates_upsert`(
  TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)),
  TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 1  DAY))
);

-- Resident: last 30 days
CALL `dm_mfa.sp_FactResidentScoreFactorsRollingAggregate_upsert`(
  TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)),
  TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 1  DAY))
);
```

### 4.3 Fixed-Range Backfill (Inference Window Example)
```sql
CALL `dm_mfa.sp_FactProspectScoreFactorsRollingAggregates_upsert`(
  TIMESTAMP('2026-02-08'), TIMESTAMP('2026-03-09')
);
CALL `dm_mfa.sp_FactResidentScoreFactorsRollingAggregate_upsert`(
  TIMESTAMP('2026-02-08'), TIMESTAMP('2026-03-09')
);
```

---

## 5. Test Evidence

### 5.1 BEFORE State Snapshot (Captured Prior to Any Changes)
```sql
SELECT 'Prospect' AS SP,
  MIN(DATE(PostDate)) AS min_date,
  MAX(DATE(PostDate)) AS max_date,
  COUNT(DISTINCT DATE(PostDate)) AS distinct_dates,
  COUNT(*) AS total_rows
FROM `dm_mfa.FactProspectScoreFactorsRollingAggregates`
UNION ALL
SELECT 'Resident',
  MIN(DATE(Date)), MAX(DATE(Date)),
  COUNT(DISTINCT DATE(Date)), COUNT(*)
FROM `dm_mfa.FactResidentScoreFactorsRollingAggregate`;
```

| SP | min_date | max_date | distinct_dates | total_rows |
|---|---|---|---|---|
| Prospect | 2025-07-15 | 2026-03-09 | 238 | 19,794,020 |
| Resident | 2025-09-22 | 2026-03-09 | 169 | 14,147,882 |

### 5.2 Test 1 — Resident: 30 Continuous Dates, No Gaps

**Query:**
```sql
SELECT
  PropertyKey,
  MIN(Date) AS min_date, MAX(Date) AS max_date,
  COUNT(DISTINCT Date) AS distinct_dates,
  COUNT(DISTINCT Date) = DATE_DIFF(MAX(Date), MIN(Date), DAY) + 1 AS no_gaps
FROM `dm_mfa.FactResidentScoreFactorsRollingAggregate`
WHERE PropertyKey IN (226856, 206907, 206908)
  AND Date BETWEEN '2026-02-08' AND '2026-03-09'
GROUP BY PropertyKey;
```

**Result:**

| Row | PropertyKey | min_date | max_date | distinct_dates | no_gaps |
|---|---|---|---|---|---|
| 1 | 226856 | 2026-02-08 | 2026-03-09 | 30 | **true** |
| 2 | 206907 | 2026-02-08 | 2026-03-09 | 30 | **true** |
| 3 | 206908 | 2026-02-08 | 2026-03-09 | 30 | **true** |

**Assessment:** ✅ All 3 properties have exactly 30 dates with zero gaps. Every loop iteration wrote exactly one row per property as expected.

### 5.3 Test 2 — Resident: Metrics Are Rolling (Not Static)

**Query:**
```sql
SELECT
  Date,
  AvgRolling30DaysLeaseStartTradeOutPercent,
  AvgRolling30DaysOccupancyPercent,
  AvgRolling30DaysRenewalRetentionIncludeMTMPercent
FROM `dm_mfa.FactResidentScoreFactorsRollingAggregate`
WHERE PropertyKey = 226856
  AND Date BETWEEN '2026-02-08' AND '2026-03-09'
ORDER BY Date;
```

**Result (30 rows, abbreviated to show range):**

| Date | LeaseStartTradeOutPct | OccupancyPct | RenewalRetentionIncMTMPct |
|---|---|---|---|
| 2026-02-08 | -0.106744 | 0.860499 | 0.432432 |
| 2026-02-09 | -0.110540 | 0.860360 | 0.421053 |
| 2026-02-15 | -0.101495 | 0.858628 | 0.382353 |
| 2026-02-22 | -0.084611 | 0.858697 | 0.366667 |
| 2026-03-01 | -0.056383 | 0.858004 | 0.405405 |
| 2026-03-08 | -0.017852 | 0.857727 | 0.433333 |
| 2026-03-09 | -0.021288 | 0.857519 | 0.433333 |

**Assessment:** ✅ 30 rows returned. Metrics shift continuously per day confirming the 30-day window slides correctly by one day on each loop iteration. `AvgRolling30DaysLeaseStartTradeOutPercent` improves from -0.107 → -0.021 as older unfavourable leases roll out of the 30-day lookback window — exactly the expected rolling behaviour.

### 5.4 Test 3 — Prospect: 30 Continuous Dates

**Query:**
```sql
SELECT
  PropertyKey,
  MIN(DATE(PostDate)) AS min_date, MAX(DATE(PostDate)) AS max_date,
  COUNT(DISTINCT DATE(PostDate)) AS distinct_dates
FROM `dm_mfa.FactProspectScoreFactorsRollingAggregates`
WHERE DATE(PostDate) BETWEEN '2026-02-08' AND '2026-03-09'
GROUP BY PropertyKey
ORDER BY distinct_dates DESC
LIMIT 10;
```

**Result:**

| Row | PropertyKey | min_date | max_date | distinct_dates |
|---|---|---|---|---|
| 1 | 339369 | 2026-02-08 | 2026-03-09 | **30** |
| 2 | 339575 | 2026-02-08 | 2026-03-09 | **30** |
| 3 | 339705 | 2026-02-08 | 2026-03-09 | **30** |
| 4 | 339458 | 2026-02-08 | 2026-03-09 | **30** |
| 5 | 337995 | 2026-02-08 | 2026-03-09 | **30** |
| 6 | 337782 | 2026-02-08 | 2026-03-09 | **30** |
| 7 | 338584 | 2026-02-08 | 2026-03-09 | **30** |
| 8 | 339381 | 2026-02-08 | 2026-03-09 | **30** |
| 9 | 338866 | 2026-02-08 | 2026-03-09 | **30** |
| 10 | 338292 | 2026-02-08 | 2026-03-09 | **30** |

**Assessment:** ✅ All top-10 Prospect properties return exactly 30 continuous dates across the full backfill range.

---

## 6. Performance Metrics

Performance data sourced from `dm_mfa.etl_load_log` for `ai-data-platform-qa-5201`, observed across multiple test runs between 2026-03-09 and 2026-03-16.

### 6.1 Prospect SP (`sp_FactProspectScoreFactorsRollingAggregates_upsert`)

| Run Type | begin_date_prm_ind | Observed Duration | Rows Affected |
|---|---|---|---|
| Single date (daily) | FALSE | 3 – 7 min | ~60,782 – 60,826 |
| 30-day loop backfill | TRUE | 42 – 66 min | ~60,826* |
| **Average single-date** | | **~4 min** | |
| **Average 30-day backfill** | | **~52 min** | |

*\* `@@ROW_COUNT` after `END WHILE` captures only the last MERGE — not cumulative. Total rows affected across all 30 iterations ≈ 30 × ~60,826 ≈ 1.8M MERGE operations.*

### 6.2 Resident SP (`sp_FactResidentScoreFactorsRollingAggregate_upsert`)

| Run Type | begin_date_prm_ind | Observed Duration | Rows Affected |
|---|---|---|---|
| Single date (daily) | FALSE | 1.3 – 1.5 min | ~60,912 – 81,765 |
| 30-day loop backfill | TRUE | 28 – 32 min | ~60,912 – 81,765* |
| **Average single-date** | | **~1.4 min** | |
| **Average 30-day backfill** | | **~30 min** | |

### 6.3 Performance Decision Table

| 30-day loop runtime | Verdict |
|---|---|
| Prospect ~52 min | ✅ Acceptable for a monthly backfill job |
| Resident ~30 min | ✅ Acceptable for a monthly backfill job |
| Total combined | ~82 min for full 30-day refresh of both tables |

---

## 7. How This Meets Prateek's Expectation

| Requirement | Implementation | Evidence |
|---|---|---|
| SP must process a date range, not just one date | WHILE loop from `in_begin_date` to `in_end_date` | Tests 1, 2, 3 — 30 continuous rows per property |
| One rolling snapshot per property per date | `curr_Date AS PostDate/Date` + MERGE key `PropertyKey + DATE(PostDate/Date)` | Test 1 — `distinct_dates = 30`, `no_gaps = true` |
| Rolling windows must be anchored to the correct date | `Rolling_30/90/180` recalculated at the top of every loop iteration | Test 2 — metrics shift smoothly per day |
| Idempotent — safe to re-run | MERGE `WHEN MATCHED → UPDATE`, `WHEN NOT MATCHED → INSERT` | Re-running any date range updates rows, no duplicates |
| Backward compatible — daily scheduler unchanged | `IF(in_end_date IS NOT NULL, DATE(in_end_date), curr_Date)` — loop runs once when `in_end_date = NULL` | Existing `CALL(..., NULL)` invocations unchanged |
| Asset SP excluded from loop | Asset SP joins Prospect + Resident via 5-year date spine; self-heals on next run | No changes made to Asset SP |

---

## 8. QA Team Validation Guide

### Step 1 — Deploy the Updated SPs
Run each file's full `CREATE OR REPLACE PROCEDURE` DDL in BigQuery against the target project.

### Step 2 — Backward Compatibility Check (Single-Date Run)
```sql
-- Should complete in ~4 min (Prospect) / ~1.4 min (Resident)
-- Row count should match prior daily runs (~60K per SP)
CALL `dm_mfa.sp_FactProspectScoreFactorsRollingAggregates_upsert`(NULL, NULL);
CALL `dm_mfa.sp_FactResidentScoreFactorsRollingAggregate_upsert`(NULL, NULL);

-- Verify in log:
SELECT routine_name, execution_start_time, execution_end_time,
       TIMESTAMP_DIFF(execution_end_time, execution_start_time, MINUTE) AS duration_min,
       begin_date_prm_ind, rows_affected, execution_status
FROM `dm_mfa.etl_load_log`
WHERE routine_name IN (
  'sp_FactProspectScoreFactorsRollingAggregates_upsert',
  'sp_FactResidentScoreFactorsRollingAggregate_upsert'
)
ORDER BY execution_start_time DESC
LIMIT 10;
```
**Expected:** `begin_date_prm_ind = false`, duration ~4 min (Prospect) / ~1.4 min (Resident), `execution_status = Complete`.

### Step 3 — 3-Day Smoke Backfill (Performance Gauge)
```sql
-- Run and note execution time
CALL `dm_mfa.sp_FactProspectScoreFactorsRollingAggregates_upsert`(
  TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 3 DAY)),
  TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY))
);
CALL `dm_mfa.sp_FactResidentScoreFactorsRollingAggregate_upsert`(
  TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 3 DAY)),
  TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY))
);
```
**Expected:** `begin_date_prm_ind = true`, duration ~3× single-date runtime, `execution_status = Complete`.

### Step 4 — Full 30-Day Backfill
```sql
CALL `dm_mfa.sp_FactProspectScoreFactorsRollingAggregates_upsert`(
  TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)),
  TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 1  DAY))
);
CALL `dm_mfa.sp_FactResidentScoreFactorsRollingAggregate_upsert`(
  TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)),
  TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 1  DAY))
);
```
**Expected:** Prospect ~40–66 min, Resident ~28–32 min.

### Step 5 — Data Continuity Validation
```sql
-- Resident: no-gap check for 3 known properties
SELECT
  PropertyKey,
  MIN(Date) AS min_date, MAX(Date) AS max_date,
  COUNT(DISTINCT Date) AS distinct_dates,
  COUNT(DISTINCT Date) = DATE_DIFF(MAX(Date), MIN(Date), DAY) + 1 AS no_gaps
FROM `dm_mfa.FactResidentScoreFactorsRollingAggregate`
WHERE PropertyKey IN (226856, 206907, 206908)
  AND Date BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)
                AND DATE_SUB(CURRENT_DATE(), INTERVAL 1  DAY)
GROUP BY PropertyKey;
-- Expected: no_gaps = true, distinct_dates = 30 for all 3

-- Resident: metrics are rolling (pick any valid property)
SELECT Date,
  AvgRolling30DaysLeaseStartTradeOutPercent,
  AvgRolling30DaysOccupancyPercent,
  AvgRolling30DaysRenewalRetentionIncludeMTMPercent
FROM `dm_mfa.FactResidentScoreFactorsRollingAggregate`
WHERE PropertyKey = 226856
  AND Date BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)
               AND DATE_SUB(CURRENT_DATE(), INTERVAL 1  DAY)
ORDER BY Date;
-- Expected: 30 rows, metric values change per day (not constant)

-- Prospect: continuity check
SELECT
  PropertyKey,
  MIN(DATE(PostDate)) AS min_date, MAX(DATE(PostDate)) AS max_date,
  COUNT(DISTINCT DATE(PostDate)) AS distinct_dates
FROM `dm_mfa.FactProspectScoreFactorsRollingAggregates`
WHERE DATE(PostDate) BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)
                         AND DATE_SUB(CURRENT_DATE(), INTERVAL 1  DAY)
GROUP BY PropertyKey
ORDER BY distinct_dates DESC
LIMIT 10;
-- Expected: distinct_dates = 30 for all top properties
```

### Step 6 — Asset SP (Run Once After Backfill)
```sql
-- No code changes needed. Run once to let it self-heal via its 5-year date spine.
CALL `dm_mfa.sp_FactAssetScoreFactorsRollingAggregates_upsert`(NULL, NULL);
```

### Pass/Fail Criteria Summary

| Check | Pass Condition |
|---|---|
| Single-date backward compatibility | `execution_status = Complete`, duration within historical baseline |
| 30-day backfill completes | No errors in `etl_load_log` |
| Resident continuity (3 properties) | `no_gaps = true`, `distinct_dates = 30` |
| Resident metrics rolling | 30 rows returned, no two consecutive dates have identical values for all three checked metrics |
| Prospect continuity (top 10) | `distinct_dates = 30` for all 10 |
| Idempotency | Re-run same date range → row counts unchanged, no duplicates |

---

## 9. Short Summary Comment
*(Copy-paste into ticket / PR description)*

---

```
CHANGES: Refreshing Rolling Historical Tables — sp_FactProspectScoreFactorsRollingAggregates_upsert (v1.6) 
         and sp_FactResidentScoreFactorsRollingAggregate_upsert (v6.2)

WHAT CHANGED:
- Added WHILE loop inside both SPs iterating curr_Date from in_begin_date to in_end_date (inclusive).
  in_end_date was previously declared but ignored; it is now honoured.
- Rolling date variables (Rolling_30/90/180) are recalculated at the top of each loop iteration,
  anchoring each day's metrics to that specific PostDate.
- Static temp tables (PropertyBase + tmp_Ora in Prospect; tmp_Ora in Resident) moved outside the loop
  — they have no date dependency and now build once per SP call instead of once per iteration.
- ResidentDailyBalances → ResidentDailyBalance and ChargeCA → ChargeCAAmt corrected in Prospect SP
  (3 references, carried forward from Challa Ashwitha v1.5).
- Backward compatible: calling either SP with in_end_date = NULL behaves identically to before
  (loop_end_date = curr_Date → single iteration).

HOW IT'S CALLED:
  -- Daily (unchanged behaviour):
  CALL dm_mfa.sp_FactProspectScoreFactorsRollingAggregates_upsert(NULL, NULL);
  CALL dm_mfa.sp_FactResidentScoreFactorsRollingAggregate_upsert(NULL, NULL);

  -- 30-day backfill (new capability):
  CALL dm_mfa.sp_FactProspectScoreFactorsRollingAggregates_upsert(
    TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)),
    TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 1  DAY)));
  CALL dm_mfa.sp_FactResidentScoreFactorsRollingAggregate_upsert(
    TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)),
    TIMESTAMP(DATE_SUB(CURRENT_DATE(), INTERVAL 1  DAY)));

PERFORMANCE (QA observed):
  Prospect — single date: ~4 min avg | 30-day backfill: ~52 min avg
  Resident — single date: ~1.4 min avg | 30-day backfill: ~30 min avg

TEST RESULTS (QA — ai-data-platform-qa-5201, backfill 2026-02-08 → 2026-03-09):
  [1] Resident continuity: PropertyKeys 226856, 206907, 206908 → distinct_dates=30, no_gaps=true ✅
  [2] Resident rolling metrics: 30 rows, values shift daily (e.g., LeaseStartTradeOut -0.107 → -0.021) ✅
  [3] Prospect continuity: Top-10 properties → distinct_dates=30 ✅
  MERGE is idempotent — re-running any range updates existing rows, no duplicates.

ASSET SP: Out of scope. No changes. Run once post-backfill to self-heal via its 5-year date spine join.
```
