---
id: nxg:veuz
title: FMEA — Failure Mode & Effects Analysis (Template)
parent: nxg:8jys
type: template
template_id: fmea
version: 1
name: FMEA (Failure Mode & Effects Analysis)
description: Systematic analysis of potential failure modes, their effects, severity, occurrence, detection, and mitigation.
category: engineering
fields:
- id: component
  type: link
  required: true
  target_type: component
- id: revision
  type: text
- id: prepared_by
  type: link
  required: true
  target_type: person
- id: prepared_date
  type: date
  required: true
- id: review_date
  type: date
- id: team
  type: link[]
  target_type: person
- id: failure_modes
  type: repeating_group
  fields:
  - id: mode
    type: text
    required: true
  - id: effect
    type: long_text
  - id: severity
    type: number
    required: true
    min: 1.0
    max: 10.0
  - id: cause
    type: long_text
  - id: occurrence
    type: number
    required: true
    min: 1.0
    max: 10.0
  - id: control
    type: long_text
  - id: detection
    type: number
    required: true
    min: 1.0
    max: 10.0
  - id: rpn
    type: computed
    expression: severity * occurrence * detection
  - id: recommended_action
    type: long_text
  - id: owner
    type: link
    target_type: person
  - id: target_date
    type: date
  - id: status
    type: workflow_state
    default: open
    states:
    - open
    - in_progress
    - mitigated
    - accepted
    - rejected
    transitions:
      accepted: []
      in_progress:
      - mitigated
      - accepted
      - rejected
      mitigated:
      - accepted
      open:
      - in_progress
      - accepted
      - rejected
      rejected: []
sections:
- id: scope
  title: Scope & Assumptions
  required: true
- id: methodology
  title: Methodology
- id: summary
  title: Summary & Conclusions
  user_appendable: true
system: true
system_content_hash: 01756f93d011d26bcc783122081183152fe192f48723c26a0cb13c6c14f54e5e
---
# FMEA — Failure Mode & Effects Analysis (Template)

FMEA is a systematic walk through "what could go wrong" with a component, system, or process. Each potential failure mode gets scored on three dimensions (severity, occurrence, detection) and the product (RPN) prioritises which modes deserve mitigation effort.

## Scoring scales

All three scales are 1–10:

- **Severity** — 1 (trivial) up to 10 (catastrophic).
- **Occurrence** — 1 (remote) up to 10 (nearly certain).
- **Detection** — 1 (certain detection) up to 10 (no detection).

RPN = Severity × Occurrence × Detection. Range: 1 to 1000.

## Example queries

- All open failure modes with RPN > 200: `instance_of("fmea") AND row("failure_modes", "rpn", ">", 200) AND row("failure_modes", "status", "=", "open")`
- FMEAs for a specific component: `instance_of("fmea") AND field("component","=","[[pump-assembly]]")`
- Modes accepted as risks (no mitigation taken): `instance_of("fmea") AND row("failure_modes", "status", "=", "accepted")`
