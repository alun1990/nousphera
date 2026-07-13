---
id: nxg:nv6y
title: Anomaly Report (Template)
parent: nxg:8jys
type: template
template_id: anomaly-report
version: 1
name: Anomaly Report
description: An observation that deviates from expected behaviour during test, integration, or operation — investigated to root cause, dispositioned, and closed with corrective and preventive actions.
category: engineering
fields:
- id: discrepancy_id
  type: text
  required: true
- id: observed_date
  type: datetime
  required: true
- id: observed_by
  type: link
  required: true
  target_type: person
- id: project
  type: link
  required: true
  target_type: project
- id: artefact
  type: link
- id: serial_number
  type: text
- id: observed_during
  type: enum
  required: true
  values:
  - analysis
  - design_review
  - manufacturing
  - receiving_inspection
  - integration
  - qualification_test
  - acceptance_test
  - system_test
  - flight_operation
  - ground_operation
  - post_mission
  - other
- id: severity
  type: enum
  required: true
  values:
  - catastrophic
  - critical
  - major
  - minor
  - negligible
- id: classification
  type: enum
  values:
  - hardware
  - software
  - procedure
  - documentation
  - environment
  - human_factors
  - unknown
- id: status
  type: workflow_state
  default: reported
  states:
  - reported
  - under_investigation
  - root_cause_identified
  - awaiting_disposition
  - dispositioned
  - corrective_action_open
  - closed
  - deferred
  transitions:
    awaiting_disposition:
    - dispositioned
    - deferred
    closed: []
    corrective_action_open:
    - closed
    - deferred
    deferred:
    - under_investigation
    - awaiting_disposition
    - corrective_action_open
    dispositioned:
    - corrective_action_open
    - closed
    reported:
    - under_investigation
    - deferred
    root_cause_identified:
    - awaiting_disposition
    - deferred
    under_investigation:
    - root_cause_identified
    - deferred
- id: disposition
  type: enum
  values:
  - use_as_is
  - rework
  - repair
  - scrap
  - return_to_supplier
  - design_change
  - procedural_change
  - no_action_required
- id: investigation_lead
  type: link
  target_type: person
- id: related_fmea
  type: link[]
- id: related_ncr
  type: link
- id: related_ecr
  type: link
- id: investigation_steps
  type: repeating_group
  fields:
  - id: step_date
    type: datetime
    required: true
  - id: investigator
    type: link
    target_type: person
  - id: action
    type: long_text
    required: true
  - id: finding
    type: long_text
- id: corrective_actions
  type: repeating_group
  fields:
  - id: description
    type: text
    required: true
  - id: owner
    type: link
    target_type: person
  - id: due_date
    type: date
  - id: status
    type: enum
    default: open
    values:
    - open
    - in_progress
    - complete
    - dropped
- id: preventive_actions
  type: repeating_group
  fields:
  - id: description
    type: text
    required: true
  - id: owner
    type: link
    target_type: person
  - id: due_date
    type: date
  - id: status
    type: enum
    default: open
    values:
    - open
    - in_progress
    - complete
    - dropped
sections:
- id: observation
  title: Observation
  required: true
- id: expected_behaviour
  title: Expected Behaviour
  required: true
- id: investigation
  title: Investigation Summary
  required: true
- id: root_cause
  title: Root Cause
  required: true
- id: contributing_factors
  title: Contributing Factors
- id: disposition_rationale
  title: Disposition Rationale
  required: true
- id: lessons_learned
  title: Lessons Learned
  user_appendable: true
system: true
system_content_hash: bb1297c60f61f45594b46d5f0cf00f7d225f1179edb2de6139bde81e82f39562
---
# Anomaly Report (Template)

An anomaly is any observation that deviates from expected behaviour during analysis, manufacturing, integration, test, or operation. The Anomaly Report is the structured investigation record from initial observation through root-cause identification and disposition.

The framing is non-blameful but rigorous: every action item must aim at the artefact, the design, the procedure, or the documentation. The point is recurrence prevention, not fault attribution.

## Distinguishing from NCR

- NCR captures a deviation from drawing or spec discovered during inspection or build.
- Anomaly Report captures a behavioural surprise during analysis, test, or operation.
- Both link to ECRs and to each other when the same root cause connects them.

## Example queries

- Open anomalies on a specific artefact: `instance_of("anomaly-report") AND field("artefact","=","[[propellant-valve-assy]]") AND field("status","!=","closed")`
- Anomalies observed in flight operations that escaped qualification: `instance_of("anomaly-report") AND field("observed_during","=","flight_operation")`
- Anomalies with no traced FMEA — FMEA blind spots: `instance_of("anomaly-report") AND count_rows("related_fmea") = 0`
- Open preventive actions assigned to you: `instance_of("anomaly-report") AND row("preventive_actions", "owner", "=", "[[alun]]") AND row("preventive_actions", "status", "=", "open")`
