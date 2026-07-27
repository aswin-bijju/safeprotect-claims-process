# SafeProtect Insurance — Claims Process Digitalization & Automation

End-to-end analysis and redesign of an insurance claims-handling process, combining **business process management (BPMN 2.0)**, **information-systems architecture**, a **process-automation concept**, **business-intelligence dashboarding (Power BI)**, and **process mining (Apromore)**.

> Academic consulting project — MBA International Business Consulting, Business Information Systems (Hochschule Offenburg, Summer 2026). The company and dataset are fictional; the analysis methods and tooling are real.

![Claims process — BPMN 2.0 model](01_process_model/SafeProtect_Claims_Process.png)

*Target-process model: three pools, message flows, and task-type colours (green = engine-executed, amber = human judgment, blue = external communication).*

---

## The problem

SafeProtect Insurance AG, a mid-sized European insurer, faced rising claim-processing times and no transparency into claim status. Customers repeatedly called to ask where their claims stood; managers could not see bottlenecks. The brief: analyze the process, design a digital target process, and lay a foundation for continuous monitoring.

## What this project delivers

| Area | Deliverable | Tool |
|---|---|---|
| Process model | BPMN 2.0 collaboration diagram — 3 pools, 4 lanes, message flows, data-validated gateways | bpmn.io |
| IT architecture | Process-driven system landscape orchestrated by a process engine | — |
| Automation | Service / send / user task split; configurable business rules | — |
| Monitoring | Interactive KPI dashboard | Power BI (DAX) |
| Process mining | Discovery, variant analysis, conformance checking on the event log | Apromore |

## Headline findings (from the event log — 1,200 claims, 8,421 events)

- **The bottleneck is waiting, not working.** 30.5% of claims loop back for missing documents; those cases take **10.7 days vs 2.5** without rework. Average cycle time 5.0 days, median just 2.53 — a slow minority drags the tail.
- **A hidden escalation rule, found in the data.** No claim above **≈ €2,500** was ever decided without senior review (100%), but **14%** of below-threshold claims escalated anyway — an undocumented risk-based trigger. The BPMN gateway was corrected to reflect both triggers.
- **Measurable service gap.** Only **59.9%** of claims close within a 3-day target (goal ≥ 70%) — the document loop is the single largest driver.
- **Approval rate 88.4%**, escalation rate 37.5%, 39 external assessments.

## Repository structure

```
01_process_model/     BPMN 2.0 model (open at bpmn.io)
02_presentation/      Consulting presentation deck
03_data/              Event log (fictional, synthetic)
04_bi_dashboard/      Power BI dashboard (.pbix) + screenshot
05_process_mining/    Apromore exports (maps, variants, KPIs)
docs/                 Analysis notes, viva/defense Q&A, presentation script
```

## How to explore

- **Process model:** open `01_process_model/SafeProtect_Claims_Process.bpmn` at [demo.bpmn.io](https://demo.bpmn.io) → Open file. Colors encode automation: green = engine-executed, amber = human judgment, blue = external communication.
- **Dashboard:** open `04_bi_dashboard/*.pbix` in Power BI Desktop; slice by claim type and channel.
- **Data:** `03_data/SafeProtect_Claims_EventLog.csv` — one row per event, 6–10 events per claim.

## Methods demonstrated

Process analysis · BPMN 2.0 modeling (pools/lanes, message flows, message events, exclusive gateways) · process-driven IT architecture · workflow-automation concept · KPI design · DAX measures · OLAP-style slicing · process mining (discovery, variants, conformance) · data-to-model validation.

## Team

Rutuja Gorule · Aswin Biju · Harsha Vardhan

Individual contribution (Aswin Biju): process analysis and BPMN modeling; event-log analysis and threshold/escalation findings; presentation section on process, architecture, automation, and the process engine.

## Note on data

The event log is **synthetic**, representing a fictional company for coursework. Figures such as the ≈ €2,500 threshold are *inferred from the data and documented as assumptions* — the case brief deliberately leaves them open. Nothing here reflects a real insurer.

## License

Documentation and analysis released under CC BY 4.0 (see `LICENSE`).
