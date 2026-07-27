---
title: SafeProtect Presentation Script — Slides 7–11 (Ash)
created: 2026-07-22
tags: [mba, business-information-systems, presentation, script]
---

# Presentation script — slides 7–11 (original deck format)

> Your section: bottleneck analysis → BPMN model → IT architecture → automation → process engine. Roughly 8–9 minutes at normal pace. Spoken language, not slide text — never read the slide. Cues in [brackets]. One-breath defense lines at the end of each slide.

## Handover in (from whoever presents slides 1–6)

Suggested pickup line: "Thanks, [name]. So we know the process and its roles — now let's see where it actually hurts, and what we designed to fix it."

---

## Slide 7 — Where the process slows down (~1.5 min)

**Message: the document loop, not the assessment work, drives the delay.**

"Before designing anything, we wanted evidence — so we analyzed the provided event log: 1,200 claims, 8,421 events.

The headline finding: the process is not uniformly slow. The average cycle time is five days — but the median is only two and a half. Most claims are actually fast. A minority is very slow, and that minority has one thing in common: [point to stat] the missing-documents loop.

Thirty percent of all claims loop back to the customer at least once. When that happens, the claim waits on average eight days for the documents to return — and total cycle time jumps from two and a half days to almost eleven. That is a factor of four.

[point to summary] So the bottleneck is not our assessment or approval work — it's waiting for the customer. And because customers can't see their claim status, every one of these delays also generates service calls. The delay problem and the transparency problem are the same problem.

That finding shaped everything you're about to see."

*Defense line if asked "how reliable are these numbers?":* "Computed directly from the provided event log and cross-checked in two tools, Apromore and Power BI — same results."

---

## Slide 8 — The BPMN model (~2 min — your core slide, slow down)

**Message: a complete, data-validated model of the target process.**

"This is the process as a BPMN 2.0 collaboration model. Let me orient you. [point as you speak]

Three pools. In the middle, SafeProtect with four lanes — customer service, claims specialist, senior claims manager, finance. Above, the customer; below, the external assessor. Both are separate pools because they're independent parties — we can't control their internal processes, so we model them as black boxes and interact with them only through message flows — the dashed lines: the claim coming in, document requests going out, documents coming back, the rejection notice, and the assessor exchange.

The colors are deliberate: green tasks are automatable and run in the process engine; amber tasks need human judgment; blue tasks are communication with external parties.

Two details I want to highlight. First, the document loop: when documents are missing, we send a request and then the process *waits* — at this message event — until the customer responds. Then it loops back to the check, because someone has to verify the new documents. That models exactly the eight-day wait from the previous slide.

Second, this gateway: 'Senior review required?'. It has two triggers, and this came from the data. Every claim above roughly 2,500 euros escalated — one hundred percent, no exceptions. But fourteen percent of claims *below* the threshold escalated too, on the specialist's risk judgment. Our first model asked only about the amount — the log corrected us. With the two-trigger gateway, all 1,200 real cases can be replayed through this model."

*Defense lines:*
- Pool vs lane: "A lane is a role we control inside SafeProtect; a pool is an independent organization. Finance is ours — a lane. The customer isn't — a pool."
- Why message events: "The process is blocked until an external party responds; only an event can express waiting. Data objects carry information, never the token."
- Threshold value: "Inferred from the log, documented as an assumption — the case text deliberately leaves the value open."

---

## Slide 9 — Information systems architecture (~1.5 min)

**Message: seven systems, but the process is the organizing principle.**

"Executing this process digitally needs a system landscape. [gesture across cards]

The customer portal is the intake and status channel. The claims management system is the system of record through the whole lifecycle. The document management system stores and later archives the claim file. The ERP executes payments. The communication system sends notices. The assessor portal handles the external exchange. And reporting and analytics consume the data everything else produces.

The important idea is not the list — any insurer has these systems. The idea is the *process-driven approach*: the BPMN model you just saw is the organizing logic, and each process step calls the system it needs. The completeness check reads the claims system. Payment initiation calls the ERP. Archiving calls the DMS. The systems serve the process — not the other way around.

How they're coordinated is the next slide."

*Defense line if asked "why not one big system?":* "Specialized systems already exist in any real insurer; the value is orchestration, not replacement — that's exactly what the process engine provides."

---

## Slide 10 — What can be automated (~1.5 min)

**Message: automate the rules, keep humans for judgment.**

"We split every activity by one question: does it follow rules, or does it need judgment?

[left column] Rule-based work goes to the workflow engine: the completeness check against a document checklist; routing by threshold and risk rules; document reminders and SLA escalation timers; payment initiation once approval is recorded; and status updates pushed to the portal automatically — which removes those service calls at the root.

[right column] Judgment stays human: assessing ambiguous claims; the senior review decision — approve, reject, or request clarification; the assessor's investigation; final decisions where evidence conflicts; and communication that needs empathy — nobody wants a rejection from a robot.

Notice the connection to the bottleneck: the whole left column attacks the document loop and the transparency gap directly. Automation here isn't technology for its own sake — it's aimed at the eight-day wait."

*Defense line if asked "could AI do the human column too?":* "Possibly parts of it over time, but our concept assigns judgment and empathy to people deliberately — automation earns trust by doing the routine work reliably first."

---

## Slide 11 — Business rules, data, and the process engine (~1.5 min)

**Message: the engine executes the model and produces the data we monitor.**

"How does this run in practice? Three business rules make the process executable: the approval threshold — around 2,500 euros, configurable, not hard-coded; the risk and fraud criteria that trigger external assessment; and SLA timers on document requests.

[point to diagram] The process engine sits in the middle. It reads the BPMN model as executable logic: assigns tasks to the right role, evaluates the gateway rules, calls the surrounding systems — portal, claims system, DMS, ERP — and exchanges exactly this data: claim ID, amounts, document status, decisions, timestamps.

And here's the point that ties our whole project together: every transition the engine executes writes a timestamped event to the log. The event log we analyzed on slide 7 is not extra work — in the target architecture it's a *by-product of execution*. The process documents itself, which is what makes the KPI monitoring and process mining my colleague will show you next possible — continuously, not as a one-off analysis."

**Handover out:** "And what those numbers look like on a dashboard — [name], over to you."

*Defense line if asked "which engine concretely?":* "Any BPMN-native engine — Camunda is the typical example — the concept is vendor-neutral: the model is the executable artifact."

---

## Timing and delivery notes

- Total ≈ 8–9 min. If cut short, compress slide 9 (the list) — never slide 8 (the model is the graded heart).
- On slide 8, physically trace the flow with your hand — examiners follow your finger, not the laser dots.
- Numbers to know cold: 1,200 / 8,421 / 5.0 vs 2.53 / 30.5% / 7.9 days / 10.7 vs 2.5 / ≈2,500 / 100% vs 14% / 39.
- If a question comes mid-section: answer in one breath, offer the backup slide ("we have the full analysis in the appendix"), continue.
- Practice out loud three times minimum. The third run is when it stops sounding read.
