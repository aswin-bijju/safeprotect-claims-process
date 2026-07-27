# BPMN 2.0 process model

`SafeProtect_Claims_Process.bpmn` — open at https://demo.bpmn.io (Open file).

3 pools (Customer, SafeProtect, External Assessor), 4 lanes inside SafeProtect, message flows for all external communication, message events for wait states (documents, assessor report), and exclusive gateways.

**Task-type colors:** green = service task (engine-executed), amber = user task (human judgment), blue = send task (external communication), red = gateway.

The "Senior review required?" gateway carries two data-validated triggers: amount above ≈ €2,500 (100% of such claims escalate) or a specialist risk flag (14% of smaller claims).
