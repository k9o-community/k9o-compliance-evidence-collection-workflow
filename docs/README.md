# Compliance Evidence Collection Workflow

A workflow template that opens a quarterly compliance evidence-collection cycle and routes it to the compliance owner for approval.

## Contents

1. [Quick start](#1-quick-start)
2. [What it does and does not do](#2-what-it-does-and-does-not-do)
3. [Requirements](#3-requirements)
4. [Install and configure](#4-install-and-configure)
5. [Troubleshooting](#5-troubleshooting)
6. [What it stores and where it sends data](#6-what-it-stores-and-where-it-sends-data)
7. [Limits](#7-limits)
8. [Placeholders](#8-placeholders)

## 1. Quick start

The package holds workflow templates only. It declares no function and no route, so there is no code example: you activate a template.

1. Install the extension in your project.
2. Open the **Compliance evidence collection cycle** draft.
3. Edit the schedule and the frameworks to suit you.
4. Map the **Compliance owner** slot to a role.
5. Activate the workflow. It runs on its schedule.

## 2. What it does and does not do

**Compliance evidence collection cycle** (`evidence_collection_cycle`)

- Trigger: scheduled, at 06:00 on the first day of January, April, July and October (`0 6 1 1,4,7,10 *`). A missed run is skipped, not replayed.
- Step 1: inserts a row into the `compliance_evidence_runs` collection with the cycle and the frameworks in scope (`soc2` and `gdpr`).
- Step 2: asks the person mapped to the **Compliance owner** slot to approve the cycle.

Map the compliance owner slot to a role before activating. Edit the schedule and the frameworks in the draft to suit you.

**Not included.** Evidence gathering, access reviews, vendor and training evidence, control-test compilation, package generation and release, and audit-response tracking are not part of the template. Add them on the workflow canvas.

## 3. Requirements

- A project with the extension installed.
- A role to map to each approver slot: **Compliance owner**.
- The project collection the templates write to: `compliance_evidence_runs`.
- No credential, no external account and no permission.

## 4. Install and configure

Install the extension in your project. It declares no permission and has no setting.

| Feature flag | Scope | Default | Description |
|---|---|---|---|
| `enable_vendor_evidence` | project | on | Include vendor-management evidence (vendor list, SOC 2 reports, SLA) in the collection cycle. |
| `enable_training_evidence` | project | on | Include security-training compliance evidence in the collection cycle. |

No template step reads a feature flag.

## 5. Troubleshooting

| You see | Cause | Fix |
|---|---|---|
| The workflow cannot be activated as drafted | An approver slot has no role. | Map every approver slot to a role. |
| A scheduled run that was missed does not happen | The template skips missed runs. | The next run follows the schedule. |
| A step you expect does not run | The step is not part of the template (section 2). | Add it on the workflow canvas. |

## 6. What it stores and where it sends data

The package declares no tables, functions or permissions of its own. The workflow, once you activate it, writes to the project collection named above, and approvals are recorded by the workflow engine. The templates call no vendor host.

## 7. Limits

The package declares no rate limit, payload cap or quota.

## 8. Placeholders

| Placeholder | Meaning |
|---|---|
| none | This page uses no placeholder. |
