# KPI Definitions & Business-Oriented SQL Queries — ICU Early Warning System (EWS)

**Phase:** 4 — Measure Success

**Purpose:** Define the core operational KPIs used to verify whether the Future-State ICU Early Warning System reduces ingestion delays, improves alert latency and triage accuracy, and enforces workflow governance—paired with illustrative reference SQL queries aligned to the updated Entity-Relationship Diagram (ERD).

## 1. KPI Definitions

| # | KPI Name | Category | Business Purpose | Formula / Calculation Logic | Target / Benchmark | Linked Rules & Entities |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Vitals Ingestion Completeness Rate** | Data / Ingestion | Confirms incoming vital sign records are complete and valid for scoring rather than blocked or flagged for missing or corrupted data. | `(COUNT(*) FILTER (WHERE validation_status = 'Valid') / NULLIF(COUNT(*), 0)) * 100` | High completeness (e.g., `>= 98%`) | `REQ-BR-002`, `REQ-MH-001–002` · `Vital Sign` |
| **2** | **Manual Entry Lag** | Data / Ingestion | Measures timing delay between bedside vital measurement and manual nurse recording before EWS scoring. | Average elapsed time between `measured_at` and `recorded_at` for `source_type = 'Manual'` | Low lag (e.g., `<= 15 min`) | `REQ-BR-001–002`, `REQ-MH-001` · `Vital Sign` |
| **3** | **Alert Dashboard Latency** | Alert Latency / Delivery | Measures speed from alert generation to dashboard delivery against the 5-second dashboard update target. | Average elapsed time from `triggered_at` to `dashboard_delivered_at`, plus `%` delivered within `<= 5 seconds` | `<= 5 seconds` dashboard update target | `REQ-NFR-001`, `REQ-BR-004–005` · `Alert` |
| **4** | **Clinician Validation Rate** | Alert Quality / Triage | Tracks whether triggered alerts receive formal clinician validation rather than stalling in triage. | `(COUNT(DISTINCT assessment_id) FILTER (WHERE validated_at IS NOT NULL) / NULLIF(COUNT(DISTINCT alert_id), 0)) * 100` | High validation coverage | `REQ-BR-006`, `REQ-MH-006` · `Alert`, `Clinician Assessment` |
| **5** | **False Alarm Rate** | Alert Quality / Triage | Measures how often assessed alerts are classified as false rather than true deterioration, indicating signal quality. | `(COUNT(DISTINCT assessment_id) FILTER (WHERE alert_validity = 'False') / NULLIF(COUNT(DISTINCT assessment_id), 0)) * 100` | Low false-alarm noise | `REQ-BR-003–004`, `REQ-MH-004` · `Clinician Assessment` |
| **6** | **Workflow Documentation Completeness** | Governance / Closure | Verifies that closed workflows have completed required validation, intervention, and escalation records prior to closure. | `(COUNT(*) FILTER (WHERE complete_trail = TRUE) / NULLIF(COUNT(*), 0)) * 100` across closed workflows | `100%` governance compliance | `REQ-BR-008–010`, `REQ-MH-007–010` · `Alert`, `Clinician Assessment`, `Intervention`, `Escalation Record` |

## 2. Reference SQL Queries

> **Note:** Queries below use illustrative PostgreSQL-style syntax mapped to the updated ERD columns as a technical reference for how each KPI can be queried.

### Query 1: Vitals Ingestion Completeness & Manual Entry Lag (KPIs #1 & #2)

```sql
SELECT
    source_type,
    COUNT(*) AS total_vitals,
    ROUND(
        100.0 * COUNT(*) FILTER (WHERE validation_status = 'Valid') / NULLIF(COUNT(*), 0),
        2
    ) AS ingestion_completeness_pct,
    ROUND(
        AVG(
            CASE
                WHEN source_type = 'Manual'
                 AND recorded_at IS NOT NULL
                 AND measured_at IS NOT NULL
                THEN EXTRACT(EPOCH FROM (recorded_at - measured_at)) / 60.0
            END
        )::numeric,
        2
    ) AS avg_manual_entry_lag_mins
FROM vital_sign
GROUP BY source_type
ORDER BY source_type;
```

### Query 2: Alert Dashboard Latency vs. 5-Second Target (KPI #3)

```sql
SELECT
    severity_level,
    COUNT(*) AS total_alerts,
    ROUND(
        AVG(EXTRACT(EPOCH FROM (dashboard_delivered_at - triggered_at)))::numeric,
        2
    ) AS avg_delivery_latency_sec,
    ROUND(
        100.0 * COUNT(*) FILTER (
            WHERE (dashboard_delivered_at - triggered_at) <= INTERVAL '5 seconds'
        ) / NULLIF(COUNT(*), 0),
        2
    ) AS pct_within_5s_target
FROM alert
WHERE triggered_at IS NOT NULL
  AND dashboard_delivered_at IS NOT NULL
GROUP BY severity_level
ORDER BY severity_level;
```

### Query 3: Clinician Validation Rate & False Alarm Rate (KPIs #4 & #5)

```sql
SELECT
    a.severity_level,
    COUNT(DISTINCT a.alert_id) AS total_alerts,
    ROUND(
        100.0 * COUNT(DISTINCT ca.assessment_id) FILTER (WHERE ca.validated_at IS NOT NULL)
        / NULLIF(COUNT(DISTINCT a.alert_id), 0),
        2
    ) AS clinician_validation_rate_pct,
    ROUND(
        100.0 * COUNT(DISTINCT ca.assessment_id) FILTER (WHERE ca.alert_validity = 'False')
        / NULLIF(COUNT(DISTINCT ca.assessment_id), 0),
        2
    ) AS false_alarm_rate_pct
FROM alert a
LEFT JOIN clinician_assessment ca
    ON a.alert_id = ca.alert_id
GROUP BY a.severity_level
ORDER BY a.severity_level;
```

### Query 4: Workflow Documentation Completeness on Closed Workflows (KPI #6)

```sql
WITH closed_workflow_audit AS (
    SELECT
        a.alert_id,
        ca.alert_validity,
        CASE
            WHEN ca.validated_at IS NOT NULL
             AND er.escalation_logged_at IS NOT NULL
             AND er.closed_at IS NOT NULL
             AND (
                 ca.alert_validity = 'False'
                 OR (
                     i.intervention_id IS NOT NULL
                     AND i.documentation_completed_at IS NOT NULL
                 )
             )
            THEN TRUE
            ELSE FALSE
        END AS is_documentation_complete
    FROM alert a
    LEFT JOIN clinician_assessment ca
        ON a.alert_id = ca.alert_id
    LEFT JOIN intervention i
        ON ca.assessment_id = i.assessment_id
    LEFT JOIN escalation_record er
        ON i.intervention_id = er.intervention_id
    WHERE er.workflow_closed = TRUE
)
SELECT
    COUNT(*) AS closed_workflows,
    COUNT(*) FILTER (WHERE is_documentation_complete = TRUE) AS complete_workflows,
    ROUND(
        100.0 * COUNT(*) FILTER (WHERE is_documentation_complete = TRUE) / NULLIF(COUNT(*), 0),
        2
    ) AS documentation_completeness_pct
FROM closed_workflow_audit;
```

## 3. Schema & Business Logic Assumptions

* **Status & Validity Values:** Assumes `validation_status = 'Valid'` denotes vitals cleared for EWS scoring, `alert_validity = 'False'` denotes an alert determined not to represent true clinical deterioration, and `workflow_closed = TRUE` identifies formally closed workflows.
* **False Alert vs. Intervention Trail:** Query 4 treats an alert assessed as `'False'` as not requiring an `Intervention` record before closure, while requiring validation, escalation logging, and closure timestamps across all closed workflows.
* **Null & Division Guardrails:** Uses `NULLIF(..., 0)` to prevent division-by-zero errors and filters out missing delivery timestamps when calculating latency so incomplete test or edge records do not skew averages.