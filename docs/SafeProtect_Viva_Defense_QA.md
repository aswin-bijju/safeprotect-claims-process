---
title: SafeProtect Viva Defense Q&A
aliases: [SafeProtect Defense Questions]
created: 2026-07-20
tags: [mba, business-information-systems, viva, presentation-prep]
---

# SafeProtect Viva Defense Q&A

> Defense prep for the Business Information Systems use case presentation and oral exam. One-breath answers first, detail beneath. Data claims verified against SafeProtect_Claims_EventLog.csv (1,200 cases, 8,421 events).

## BPMN model

**Why is the customer a pool and not a lane?**
A lane is a role inside our organization whose work we control; a pool is an independent organization whose internal process we cannot prescribe. The customer and external assessor are outside SafeProtect, so they are black-box pools connected by message flows.

**Why are there message events instead of normal sequence flows at the document request and assessor steps?**
The process must wait for an external party. A send task dispatches the request; a message catch event holds the token until the reply arrives. Sequence flows cannot cross pool boundaries — communication between organizations is always a message flow.

**What is the difference between sequence flow, message flow, and data association?**
Sequence flow (solid): carries the token inside one pool. Message flow (dashed): communication between pools. Data association (dotted): links data objects/stores to activities — carries information, never the token.

**Why is "Archive claim" in the model?**
It formally closes the claim — required by the process description, legally required for retention and audit in insurance (6–10 year retention, GDPR), and it defines the end state that makes KPIs and the event log measurable (cycle time = claim received → archive).

**Why does archiving happen after communication, not before?**
The description sequences it that way: closure only after the customer knows the outcome. Archiving earlier could close a case that still needs changes if communication fails.

**Why one start event per pool?**
Multiple start events make the trigger ambiguous. The customer's world triggers ours: their submission arrives as a message into our message start event "Claim received".

**Path of a EUR 50,000 suspected-fraud claim (narration test):**
Customer submits → message start → completeness check (loop with customer if documents missing) → initial assessment → senior review required (above threshold) → senior review → external assessment needed (fraud) → assign assessor → wait for report → final decision → rejection notice or payment → archive.

## Threshold and escalation (data-backed)

**What is the approval threshold?**
The log implies ~EUR 2,500: no claim above EUR 2,489 was ever decided without senior review, consistently across all five claim types. We documented it as an inferred assumption — the process description deliberately leaves the value open.

**How would the business actually set the threshold?**
Cost-risk trade-off: marginal cost of senior review vs expected claim leakage avoided. Informed by historical fraud/leakage statistics, senior-review capacity (escalation-rate KPI), authority-limit policy (Vollmachtgrenzen), and audit requirements. In the to-be architecture it is a configurable business rule in the process engine, recalibrated via the dashboard — the BPM improvement cycle in one example.

**Why did below-threshold claims still reach the senior manager?**
874 below-threshold cases, 124 (14.2%) escalated anyway. No observable attribute explains them (amounts, types, channels, rejection rates all similar) — the trigger is the specialist's risk judgment, not recorded as a data column. Supporting evidence: all 8 below-threshold external assessments occurred inside this escalated group. Therefore the gateway is modeled as "Senior review required?" = amount above threshold OR risk flag.

**If the threshold rose to EUR 5,000, what happens?**
Escalation rate falls (fewer forced escalations), average processing time falls (fewer 4x-slower senior paths), risk exposure rises (larger claims decided alone). Visible in: escalation rate KPI, avg processing time KPI, and later approval/rejection consistency.

## Process analysis and bottlenecks

**Main bottleneck?**
The missing-documents loop: 30.5% of cases, ~7.9-day average customer response wait, cycle time 10.7 vs 2.5 days with/without rework. The loop, not the assessment steps, drives most delay — and every delay generates status calls, compounding service workload.

**Difference between a decision point and an exception?**
A decision point is a planned branch in the normal flow (gateway with defined conditions). An exception is a deviation from the happy path (missing documents, fraud suspicion) — modeled here as alternative paths and loops.

## Architecture and automation

**Role of the process engine?**
Orchestrates the process: assigns tasks to roles, evaluates gateway rules (threshold, risk flags), calls systems (DMS, ERP), runs SLA timers, and writes a timestamped event at every transition — which is what produces the event log for monitoring and mining.

**Which activities can be automated, which not?**
Automatable: rule-based completeness check, threshold routing, reminders/SLA timers, payment initiation, status updates, archiving. Human: ambiguous assessments, senior approve/reject/clarify decisions, external investigation, empathetic communication.

## BI, dashboard, and OLAP

**Explain your monitoring setup in course terms.**
Event log = operational data; Power Query = ETL (extract CSV, transform types, aggregate to case level); two-table model = mini data warehouse (events = fact table, cases = case-grain analytical table); DAX measures = OLAP-style aggregations; slicers = slice (one dimension fixed) and dice (two-plus dimensions); dashboard = BI presentation layer.

**Why can't you compute cycle time on the raw event table?**
Wrong grain: duration is a case-level property, events are step-level records. Restructuring operational data to the right granularity is exactly why analytical systems exist (OLTP vs analytical distinction).

**KPIs per country — possible?**
Not with this log: no country attribute exists. Honest limitation — would require adding a country field to the case data in the claims management system.

**Key KPI values (memorize):**
1,200 cases · 8,421 events · approval 88.4% / rejection 11.6% · escalation 37.5% · 39 external assessments · avg 5.00 days vs median 2.53 (outliers to ~31 days) · 59.9% within 3-day SLA (target 70%) · rework 30.5%.

## Process mining

**Which event data is generated, and what makes a minimal event log?**
Case ID, activity, timestamp — the minimum for discovery. Ours adds resource/role, system, and case attributes (type, amount, channel, outcome).

**How does process mining support continuous improvement?**
Discovery shows the real process (12 variants); bottleneck analysis quantifies where time is lost; conformance checking compares reality against targets/models — e.g. it surfaced the undocumented risk-based escalation rule and the SLA gap (59.9% vs 70% target). Re-run quarterly, it closes the BPM cycle: model → execute → monitor → adjust.

**Case data vs event data?**
Case data describes who/what someone is at a point in time (the insurance.csv regression dataset). Event data describes what happened over time (the claims log). Data mining works on the first, process mining on the second.

## Meta / accuracy

- Data source phrasing: "computed from the provided event log (1,200 cases, 8,421 events)" — never imply real client data; SafeProtect is fictional.
- Threshold phrasing: "the data implies ~EUR 2,500" — inferred, not given.
- Team attribution: process analysis and BPMN personally led; Apromore analysis and deck design team-produced.
