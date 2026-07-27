# Event log — data profile

`SafeProtect_Claims_EventLog.csv` — synthetic claims event log for process mining and BI.

## Shape
- 1,200 claims (cases), 8,421 events — 6–10 events per claim, average 7.0.
- Every case runs the full lifecycle to archive; no abandoned or open cases.

## Columns
| Column | Meaning |
|---|---|
| CaseID | Claim identifier (CLM-00001 … CLM-01200) |
| Activity | Process step performed |
| Timestamp | When the step completed |
| ResourceRole | Who / what performed it |
| System | Source system that logged the event |
| ClaimType | Travel, Car, Health, Home, Liability |
| ClaimAmountEUR | Claim value |
| Channel | Online Portal, Email, Postal Mail |
| Outcome | Approved / Rejected |

## Key figures (recompute to verify)
- Cycle time: avg 5.00 days, median 2.53, max ~30.7.
- Within 3-day SLA: 59.9%.
- Outcome: 88.4% approved, 11.6% rejected.
- Escalation (Senior Manager Review): 450 cases (37.5%).
- Missing-documents rework: 366 cases (30.5%).
- External assessment: 39 cases.
- Inferred approval threshold: ≈ €2,500 (highest non-escalated claim €2,489).

## Grain note
Events reveal *paths* (process mining); collapse to one row per CaseID for *durations and outcomes* (BI). Confusing the two — e.g. reporting "8,421 claims" — is the classic event-log error.
