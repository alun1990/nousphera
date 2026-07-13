---
id: nxg:morm
title: Lessons Learned (Template)
parent: nxg:8jys
type: template
template_id: lessons-learned
version: 1
name: Lessons Learned
description: Project-level reflection captured at milestone gates or post-mission, structured for organisational learning rather than weekly cadence.
category: collaboration
fields:
- id: capture_id
  type: text
  required: true
- id: capture_date
  type: date
  required: true
- id: project
  type: link
  required: true
  target_type: project
- id: milestone
  type: enum
  values:
  - srr
  - pdr
  - cdr
  - trr
  - frr
  - launch
  - mission_complete
  - eom
  - post_anomaly
  - post_project
  - other
- id: phase
  type: enum
  values:
  - concept
  - design
  - manufacturing
  - integration
  - qualification
  - operations
  - retirement
- id: facilitator
  type: link
  target_type: person
- id: participants
  type: link[]
  target_type: person
- id: lessons
  type: repeating_group
  fields:
  - id: lesson
    type: text
    required: true
  - id: narrative
    type: long_text
  - id: category
    type: enum
    required: true
    values:
    - technical
    - process
    - supplier
    - programmatic
    - organisational
    - safety
    - regulatory
    - customer
    - schedule
    - cost
  - id: kind
    type: enum
    required: true
    values:
    - positive
    - negative
    - neutral
  - id: impact
    type: enum
    default: moderate
    values:
    - minor
    - moderate
    - significant
    - severe
  - id: recommended_action
    type: long_text
  - id: target_audience
    type: multi_select
    values:
    - all_projects
    - this_program
    - this_discipline
    - suppliers
    - customers
    - leadership
  - id: status
    type: enum
    default: captured
    values:
    - captured
    - validated
    - disseminated
    - actioned
    - closed
- id: action_items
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
- id: related_anomalies
  type: link[]
- id: related_trade_studies
  type: link[]
- id: prior_lessons_referenced
  type: link[]
sections:
- id: context
  title: Context
  required: true
- id: themes
  title: Themes
- id: notes
  title: Additional Notes
  user_appendable: true
system: true
system_content_hash: d9051db8c907f22a5337d75d6b2867d490509ce29971ebb6a70cf4f6fa22af4d
---
# Lessons Learned (Template)

Lessons Learned is the aerospace project equivalent of a retrospective, but captured at milestone gates and after significant events rather than on a sprint cadence. The output is meant for organisational memory: lessons that should outlive the project and inform future programs.

## Dissemination tracking

The `status` field on each lesson (`captured → validated → disseminated → actioned → closed`) tracks the lesson's journey through the organisation. Lessons stuck at `captured` for more than a quarter are a flag: capture without dissemination is the most common failure mode of corporate lessons-learned systems.

## Example queries

- Lessons at PDR across all projects: `instance_of("lessons-learned") AND field("milestone","=","pdr")`
- Lessons not yet disseminated: `instance_of("lessons-learned") AND row("lessons", "status", "=", "captured")`
- Lessons traceable to anomalies: `instance_of("lessons-learned") AND count_rows("related_anomalies") > 0`
- Significant-or-severe-impact lessons: `instance_of("lessons-learned") AND (row("lessons", "impact", "=", "significant") OR row("lessons", "impact", "=", "severe"))`
- Lessons being re-learned (referenced by later captures): query `prior_lessons_referenced` aggregations.
