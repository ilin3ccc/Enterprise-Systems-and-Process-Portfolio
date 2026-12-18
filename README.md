# ICU Early Warning System (EWS) — Enterprise Systems & Process Portfolio

An end-to-end Business Systems Analysis portfolio redesigning an **ICU Early Warning System (EWS)** to eliminate manual vitals latency, uncontextualized alert fatigue, and sequential coordination delays[cite: 1, 4]. Across four phases, this repository traces the transformation from current-state bottleneck analysis through future-state architecture, requirements traceability, delivery preparation, and relational data/KPI measurement[cite: 1, 3, 5].

---

## Executive Summary: From As-Is to To-Be

* **The Problem:** Manual vitals recording introduces timing variability, undifferentiated alerts slow clinician triage, and sequential routing (`Clinician → Coordinator`) keeps the ICU coordinator blind until after a clinician intervenes[cite: 1].
* **The Solution:**
  * **Unified Vitals Ingestion:** Consolidates continuous automated monitoring device streams with timestamped manual nurse entries before scoring[cite: 1, 4].
  * **Alert Enrichment:** Appends severity categorization, vitals trends, and clinical context to threshold breaches prior to routing[cite: 1, 4].
  * **Parallel Routing:** Dispatches enriched alerts simultaneously to the **Clinician Dashboard** and **ICU Coordinator Dashboard**, enabling triage and operational escalation prep in parallel[cite: 1, 2, 4].
  * **Enforced Governance & Closure:** Restricts alert dismissal to clinical leadership and blocks workflow closure until clinician validation, intervention documentation, and escalation logs are complete[cite: 1, 4].

---

## Portfolio Index (Phases 1–4)

> **Note:** Update the relative `./folder/filename` paths below to match your exact GitHub repository directory and filenames.

### Phase 1: Understand the Business (Current State)
* [**Current-State Swimlane**](./phase-1-current-state/1.%20Current-State%20SWIMLANE.png) — Role-based handoffs showing manual entry bottlenecks and sequential routing delays[cite: 1].
* [**Current-State BPMN**](./phase-1-current-state/2.%20Current-State%20BPMN.png) — Formal process model of the As-Is ICU deterioration detection workflow.
* [**Bottleneck Analysis**](./phase-1-current-state/3.%20Current-State%20BOTTLENECK%20ANALYSIS.md) — Root-cause breakdown of latency, blind spots, and coordination gaps[cite: 1].

### Phase 2: Design the Solution (Future State)
* [**Future-State Swimlane**](./phase-2-future-state/1.%20Future-State%20SWIMLANE.png) — To-Be workflow illustrating dual-source ingestion and parallel alert routing[cite: 1, 4].
* [**Future-State BPMN**](./phase-2-future-state/2.%20Future-State%20BPMN.png) — Formal process model incorporating enrichment, validation, and closure gates[cite: 1, 4].
* [**Future-State Solution Architecture**](./phase-2-future-state/3.%20Future-State%20SOLUTION.md) — High-level component overview (Scoring Engine, Alerting Engine, Parallel Routing Layer, ICU Dashboard)[cite: 6].
* [**Business Requirements Document (BRD)**](./phase-2-future-state/4.%20BRD.txt) — Problem statement, scope boundaries, business rules, and MoSCoW requirements[cite: 1].
* [**Functional Specification Document (FSD)**](./phase-2-future-state/5.%20FSD.txt) — System components, integration flows, business rules, and role-based access permissions[cite: 4].

### Phase 3: Prepare Delivery
* [**Requirements Traceability Matrix (RTM)**](./phase-3-delivery/1.%20RTM.docx) — End-to-end mapping from `REQ-*` IDs to system behavior, test cases (`TC-*`), and acceptance criteria (`AC-*`)[cite: 5].
* [**Acceptance Criteria Catalogue**](./phase-3-delivery/2.%20Acceptance%20Criteria%20Catalogue.docx) — Testable pass/fail criteria across business rules, functional requirements, and NFRs[cite: 1].
* [**User Stories & UAT Scenarios**](./phase-3-delivery/3.%20User%20Stories%20%26%20UAT%20Scenarios.docx) — Role-based user stories paired with happy-path and exception-path UAT scenarios.
* [**Jira Integration Package**](./phase-3-delivery/jira/) — Backlog, Epics, Stories, sample UAT defects, and Scrum board snapshots.

### Phase 4: Measure Success
* [**Entity-Relationship Diagram (ERD)**](./phase-4-measurement/ERD.jpeg) — Relational schema covering core entities (`Patient`, `Vital Sign`, `Early Warning Score`, `Alert`, `Clinician Assessment`, `Intervention`, `Escalation Record`)[cite: 3].
* [**Data Flow Diagram (DFD)**](./phase-4-measurement/Data%20Flow%20Diagram.jpeg) — End-to-end data transformation from raw vitals capture to EMR workflow closure[cite: 1].
* [**KPI Definitions & Reference SQL Queries**](./phase-4-measurement/KPIs-and-SQL.md) — Six core KPIs (completeness, entry lag, alert latency, validation rate, false alarm rate, documentation completeness) with PostgreSQL queries[cite: 3].
* [**Dashboard Wireframe & Layout Spec**](./phase-4-measurement/Dashboard-Wireframe.md) — Role-specific layout spec contrasting the **Clinician Triage Console** and **ICU Coordinator View**[cite: 2].

---

## Core System & Governance Highlights

| Category | Key Standard / Guardrail |
| :--- | :--- |
| **Alert Delivery SLA** | `≤ 5 seconds` alert-to-dashboard delivery (`≥ 99%` SLA compliance)[cite: 3] |
| **Vitals Completeness** | `≥ 98%` valid, timestamped records prior to scoring (`≤ 15 min` avg manual entry lag)[cite: 3] |
| **Role-Based Access** | **Nurses** enter vitals; **Clinicians** validate & document interventions; **ICU Coordinators** track parallel alerts & log escalations; **Leadership** governs thresholds & dismissals[cite: 1, 2, 4] |
| **Closure Gate** | Alerts remain open until clinician validation, required intervention notes, and escalation logs are complete (`100%` governance compliance)[cite: 1, 3, 4] |

---

## Scope Boundaries

* **In Scope:** ICU EWS workflow, dual-source vital sign capture, scoring logic, enriched alert generation & parallel routing, clinician review/validation, and ICU coordination/escalation logging[cite: 1].
* **Out of Scope:** Non-ICU units (ED, General Ward, Surgical), underlying EMR platform rebuilds, medical device hardware replacement, hospital-wide enterprise alerting systems, and HR/staffing policy changes[cite: 1].

---

## Repository Structure

```text
├── README.md                          # Central portfolio landing page (this file)
├── phase-1-current-state/             # As-Is diagrams & bottleneck analysis
├── phase-2-future-state/              # To-Be diagrams, solution overview, BRD & FSD
├── phase-3-delivery/                  # RTM, AC catalogue, UAT scenarios & Jira snapshots
└── phase-4-measurement/               # ERD, DFD, KPI SQL queries & dashboard wireframe
