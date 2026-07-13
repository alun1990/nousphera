---
id: nxg:bi9z
title: Non-Conformance Report (NCR) — Template
parent: nxg:8jys
type: template
template_id: non-conformance-report
version: 1
name: Non-Conformance Report (NCR)
description: A part, assembly, or process deviates from drawing or specification — capturing the discrepancy, MRB disposition, and root cause.
category: engineering
fields:
- id: ncr_number
  type: text
  required: true
- id: raised_date
  type: date
  required: true
- id: raised_by
  type: link
  required: true
  target_type: person
- id: project
  type: link
  required: true
  target_type: project
- id: part_number
  type: text
  required: true
- id: revision
  type: text
- id: serial_numbers
  type: text
- id: quantity_affected
  type: number
  min: 1.0
- id: supplier
  type: link
  target_type: supplier
- id: discovered_during
  type: enum
  required: true
  values:
  - receiving_inspection
  - in_process_inspection
  - final_inspection
  - assembly
  - integration
  - test
  - operation
  - audit
  - other
- id: severity
  type: enum
  required: true
  values:
  - critical
  - major
  - minor
- id: status
  type: workflow_state
  default: open
  states:
  - open
  - under_review
  - mrb_pending
  - dispositioned
  - rework_in_progress
  - closed
  - rejected
  transitions:
    closed: []
    dispositioned:
    - rework_in_progress
    - closed
    mrb_pending:
    - dispositioned
    - rejected
    open:
    - under_review
    - rejected
    rejected: []
    rework_in_progress:
    - closed
    under_review:
    - mrb_pending
    - rejected
- id: disposition
  type: enum
  values:
  - use_as_is
  - rework
  - repair
  - scrap
  - return_to_supplier
  - regrade
  - hold_pending_investigation
- id: disposition_date
  type: date
- id: mrb_members
  type: repeating_group
  fields:
  - id: name
    type: link
    required: true
    target_type: person
  - id: discipline
    type: enum
    required: true
    values:
    - quality
    - engineering
    - manufacturing
    - customer
    - supplier
    - other
  - id: decision
    type: enum
    default: pending
    values:
    - pending
    - concur
    - non_concur
    - abstain
  - id: decision_date
    type: date
  - id: comment
    type: long_text
- id: cost_to_close
  type: number
- id: schedule_impact_days
  type: number
- id: related_fmea
  type: link
- id: related_anomaly
  type: link
- id: related_ecr
  type: link
- id: rework_actions
  type: repeating_group
  fields:
  - id: step
    type: text
    required: true
  - id: owner
    type: link
    target_type: person
  - id: completion_date
    type: date
  - id: verified_by
    type: link
    target_type: person
sections:
- id: discrepancy
  title: Description of Non-Conformance
  required: true
- id: root_cause
  title: Root Cause
  required: true
- id: disposition_rationale
  title: Disposition Rationale
  required: true
- id: corrective_action
  title: Corrective & Preventive Action
  required: true
- id: notes
  title: Additional Notes
  user_appendable: true
system: true
system_content_hash: 1a1262bf329e606fccbe5013b03a2ad640ec75ec284fa4785530bc1cdc29f0b1
---
# Non-Conformance Report (NCR) — Template

An NCR documents that a part, assembly, or process does not meet the requirements of the drawing or specification. NCRs are the quality system's primary record of "something didn't go right" and feed directly into the corrective-action loop.

Where FMEA captures *what could go wrong*, NCR captures *what did*. Where Anomaly Report captures behavioural surprises during test or operation, NCR captures dimensional or specification deviations during inspection or build.

## Example queries

- Open critical-severity NCRs on a project: `instance_of("non-conformance-report") AND field("project","=","[[orion-v2]]") AND field("severity","=","critical") AND field("status","!=","closed")`
- NCRs awaiting MRB decision: `instance_of("non-conformance-report") AND field("status","=","mrb_pending")`
- NCRs dispositioned as use-as-is (high-attention category): `instance_of("non-conformance-report") AND field("disposition","=","use_as_is")`
- NCRs not traceable to any FMEA: `instance_of("non-conformance-report") AND field("related_fmea","!=","exists")` — these are blind spots in the FMEA.
