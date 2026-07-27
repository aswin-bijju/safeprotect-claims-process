# BI dashboard (Power BI)

`SafeProtectBIAnalyze.pbix` — open in Power BI Desktop (free).

Built from the event log: a Cases table (one row per claim, via Power Query Group By) linked to the events table on CaseID, with DAX measures for each KPI.

**KPIs:** approval rate 88.4%, rejection 11.6%, escalation 37.5%, external assessments 39, avg cycle 5.0 days, within-3-day SLA 59.9%. Slicers for claim type and channel (slice / dice).

_To add:_ a PNG screenshot of the dashboard page (`dashboard.png`) so the repo is viewable without opening Power BI.
