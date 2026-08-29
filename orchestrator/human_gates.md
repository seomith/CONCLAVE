# HUMAN APPROVAL GATES

| Gate | Condition | Why human approval is required | Automatic actions allowed before gate | Prohibited actions |
| --- | --- | --- | --- | --- |
| HUMAN_GATE_1 | Modify frozen or locked canonical object | Changes an approved source of truth | Inspect, report, prepare a proposed diff | Mutate the object |
| HUMAN_GATE_2 | Create or retire an architecture | Material scope and system-direction decision | Analyze alternatives and request review | Adopt or remove the architecture |
| HUMAN_GATE_3 | Reopen a research layer | Reopens previously closed inquiry | Locate supporting evidence | Change research status |
| HUMAN_GATE_4 | Major system-version change | Changes the governing system baseline | Draft migration notes | Change the version |
| HUMAN_GATE_5 | Unresolved high-severity model disagreement | Requires accountable resolution | Record positions and request adjudication | Continue automatically |
| HUMAN_GATE_6 | Bulk deletion, move, or overwrite | May cause irreversible data loss | Inventory exact targets and prepare a plan | Execute the bulk operation |
| HUMAN_GATE_7 | Billing, subscription, or account changes | Financial and account-security impact | Report the required action | Purchase, subscribe, or alter account settings |
