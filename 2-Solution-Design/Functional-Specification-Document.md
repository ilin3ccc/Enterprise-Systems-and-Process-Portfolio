# Functional Specification Document (FSD)

## 1. Purpose

This Functional Specification Document (FSD) defines how the future-state ICU Early Warning System (EWS) solution operates to support patient deterioration detection, alert generation, clinical triage, intervention coordination, and workflow documentation. The document describes the functional behavior of the solution, including key components, workflow logic, data flow, integrations, and user interactions.

This document complements the Business Requirements Document (BRD). While the BRD defines the business problems, objectives, and requirements for the ICU Early Warning System, the FSD describes how the future-state solution fulfills those requirements through system capabilities and process design.

---

## 2. Solution Overview

The future-state ICU Early Warning System (EWS) is designed to improve deterioration detection, clinical responsiveness, and intervention coordination through a combination of automated data ingestion, enriched alerting, and parallel information sharing. The solution reduces delays associated with manual processes and provides care teams with more timely and actionable information.

Patient vital signs are captured through automated monitoring devices and manual nurse entries, then consolidated into a unified input stream for evaluation by the Early Warning Scoring Engine. When predefined deterioration thresholds are exceeded, the system generates an enriched alert containing severity categorization and relevant clinical context to support rapid triage and decision-making.

Unlike the current-state workflow, alerts are routed simultaneously to both the clinician and ICU coordinator. This provides shared visibility into potential interventions, allowing clinical assessment and operational preparation to occur in parallel. Together, these capabilities improve data reliability, reduce response latency, and support more coordinated patient care.

---

## 3. Solution Components

### 3.1 Vitals Ingestion Service

**Purpose:** Consolidates manually recorded nurse observations and automated monitoring device data into a unified vitals stream for downstream processing. This reduces data entry dependency and improves data consistency prior to scoring.

**Inputs**
- Automated monitoring device vitals
- Manual nurse-entered vitals

**Outputs**
- Consolidated vitals dataset
- Time-stamped patient vitals record

---

### 3.2 Early Warning Scoring Engine

**Purpose:** Evaluates incoming vitals against established deterioration thresholds and continuously calculates Early Warning Scores to identify patients requiring attention.

**Inputs**
- Consolidated vitals data
- Deterioration scoring thresholds

**Outputs**
- Early Warning Score (EWS)
- Threshold breach determination

---

### 3.3 Alert Enrichment (Severity Categorization + Clinical Context)

**Purpose:** Transforms threshold breaches into actionable alerts by adding severity categorization and relevant clinical context. This supports faster clinician triage and reduces manual investigation effort.

**Inputs**
- Early Warning Score
- Patient vitals trends
- Clinical context data

**Outputs**
- Enriched alert
- Severity classification

---

### 3.4 Parallel Routing & Coordination Layer

**Purpose:** Distributes enriched alerts simultaneously to clinicians and ICU coordinators. Parallel routing improves shared situational awareness and enables earlier intervention preparation.

**Inputs**
- Enriched alert
- Alert severity information

**Outputs**
- Clinician notification
- ICU coordinator notification
- Alert routing status

---

### 3.5 ICU Dashboard

**Purpose:** Provides a centralized view of patient deterioration activity, alert status, vitals trends, and escalation progress. The dashboard serves as the primary monitoring and coordination interface for clinical teams.

**Inputs**
- Active alerts
- Patient vitals trends
- Escalation updates
- Intervention status

**Outputs**
- Alert visibility
- Escalation tracking
- Clinical workflow status

---

## 4. Functional Workflow

The future-state ICU Early Warning System workflow begins when patient vitals are received through the Vitals Ingestion Service. The solution consolidates manual nurse-entered observations and automated monitoring device data into a unified input stream. Once validated, the data is processed by the Early Warning Scoring Engine to evaluate patient deterioration risk.

| Step | Functional Workflow |
|--------|--------|
| 1 | Capture and consolidate manual and automated patient vitals. |
| 2 | Validate data completeness and timestamp integrity. |
| 3 | Calculate the Early Warning Score (EWS) using current patient vitals. |
| 4 | Evaluate the calculated score against established deterioration thresholds. |
| 5 | Generate an alert when the threshold criteria are exceeded. |
| 6 | Enrich the alert with severity categorization and relevant clinical context. |
| 7 | Route the enriched alert simultaneously to the clinician and ICU coordinator. |
| 8 | Present alert details, vitals trends, and supporting context through the ICU Dashboard. |
| 9 | Enable clinician validation, assessment, and intervention decision-making. |
| 10 | Provide the ICU coordinator with real-time visibility into alert status and escalation readiness activities. |
| 11 | Capture intervention details, escalation records, and workflow documentation. |
| 12 | Close the workflow after required validation, documentation, and logging activities are completed. |

The workflow is designed to reduce delays caused by manual data handling, improve clinician triage through enriched alerts, and increase coordination readiness through parallel alert routing. By combining automated vitals ingestion, severity-based alerting, and shared visibility across clinical roles, the solution supports earlier detection and more coordinated intervention activities.

---

## 5. Key Business Rules

The following business rules govern the behavior of the future-state ICU Early Warning System and define the conditions under which core solution capabilities operate.

| Rule | Description |
|--------|--------|
| Vitals Consolidation | Manual nurse-entered vitals and automated device-generated vitals must be consolidated before Early Warning Score (EWS) calculation occurs. |
| Timestamp Integrity | All vitals data must be timestamped and validated for completeness prior to scoring. |
| Threshold Escalation | Any EWS that exceeds the defined clinical threshold must generate a severity-categorized alert. |
| Alert Enrichment | All high-severity alerts must include severity categorization and sufficient clinical context to support clinician triage. |
| Parallel Notification | High-severity alerts must be routed simultaneously to both the clinician and ICU coordinator. |
| Workflow Completion | An alert workflow may only be closed after clinician validation, required documentation, and escalation logging activities have been completed. |

---

## 6. Data Model

The future-state ICU Early Warning System relies on a set of core business entities that support patient monitoring, deterioration detection, alert generation, intervention management, and workflow coordination.

| Entity | Description | Related To |
|--------|--------|--------|
| Patient | Individual receiving care and monitoring within the ICU. | Vital Sign |
| Vital Sign | Clinical measurements captured through automated device ingestion and manual nurse entry. | Patient, Early Warning Score |
| Early Warning Score (EWS) | Calculated deterioration assessment derived from patient vital signs and evaluated against predefined escalation thresholds. | Vital Sign, Alert |
| Alert | Escalation event generated when an Early Warning Score exceeds defined thresholds. | Early Warning Score, Clinician Assessment |
| Clinician Assessment | Validation and triage activity performed following alert review to determine whether intervention is required. | Alert, Intervention |
| Intervention | Clinical action performed in response to a validated deterioration event. | Clinician Assessment, Escalation Record |
| Escalation Record | Coordination, escalation tracking, audit, ownership, and workflow completion information associated with an intervention. | Intervention |

---

### 6.1 Entity Relationship Summary

The following relationship model illustrates the logical flow of information through the ICU Early Warning System:

```text
Patient
   │
   ▼
Vital Sign
   │
   ▼
Early Warning Score (EWS)
   │
   ▼
Alert
   │
   ▼
Clinician Assessment
   │
   ▼
Intervention
   │
   ▼
Escalation Record
```

Patient vital signs serve as the primary input to the Early Warning Score calculation process. The resulting score is evaluated against configured deterioration thresholds to determine whether an alert should be generated. Once generated, alerts are reviewed through clinician assessment, which may result in intervention activities and associated escalation tracking.

Together, these entities provide a complete information chain supporting detection, triage, intervention, coordination, and workflow closure.

---

## 7. Integrations & Data Flow

The future-state ICU Early Warning System relies on a set of integrated components that support continuous data capture, deterioration detection, alert distribution, clinical response, and workflow documentation.

| Source | Target | Purpose |
|--------|--------|--------|
| Vitals Monitoring Devices | EMR | Capture and store automated patient vitals. |
| Nurse Input | EMR | Capture manually recorded vitals and clinical observations. |
| EMR | Early Warning Scoring Engine | Provide consolidated and validated vitals for deterioration evaluation. |
| Early Warning Scoring Engine | Clinician Dashboard | Deliver enriched alerts for clinician review and triage. |
| Early Warning Scoring Engine | ICU Coordinator Dashboard | Provide parallel alert visibility to support intervention readiness. |
| Clinician Dashboard | EMR | Record validation outcomes, interventions, and supporting documentation. |

### Data Flow Summary

Patient vitals are captured through automated monitoring devices and manual nurse entry before being consolidated within the EMR. The Early Warning Scoring Engine evaluates the consolidated data against deterioration thresholds and generates enriched alerts when escalation criteria are met.

Alerts are distributed simultaneously to clinicians and ICU coordinators, enabling parallel response and preparation activities. Following assessment and intervention, documentation is recorded in the EMR to support workflow completion, reporting, and auditability.

---

## 8. Security & Access

Access to the future-state ICU Early Warning System is governed by role-based permissions aligned with operational responsibilities.

| Role | Access Permissions |
|--------|--------|
| Nurse | Enter and update patient vitals and observations. View patient information required for direct care activities. |
| Clinician | Review alerts, validate deterioration events, document assessments, and record intervention actions. |
| ICU Coordinator | View alert activity, escalation status, clinician assignment, and intervention readiness information. Record coordination and escalation tracking activities. |

### Access Principles

- Clinician validation is required before workflow closure.
- ICU coordinators may monitor and track escalations but cannot override clinical decisions.
- Users may access only the information necessary to perform their assigned responsibilities.
- All workflow activities and documentation updates are recorded for traceability and audit purposes.

---

## 9. Success Metrics

The success of the future-state ICU Early Warning System will be evaluated based on operational improvements in data quality, alert responsiveness, clinical decision-making, and intervention readiness.

| Success Metric | Expected Outcome |
|--------|--------|
| Alert Latency | Reduced time between patient deterioration and alert generation. |
| Data Quality | Improved completeness, consistency, and timeliness of vitals data. |
| Clinical Triage Efficiency | Faster clinician assessment through enriched alerts and contextual information. |
| Coordinator Visibility | Earlier awareness of potential intervention activity through parallel alert routing. |
| Intervention Readiness | Improved coordination and preparation for patient interventions. |
| Workflow Traceability | Greater visibility into alert status, escalation history, and intervention outcomes. |

The future-state solution is designed to improve information flow, reduce operational delays, and strengthen coordination across ICU roles. Success is demonstrated when deterioration events are identified sooner, alerts are assessed more efficiently, and intervention activities are coordinated with greater consistency and visibility.
