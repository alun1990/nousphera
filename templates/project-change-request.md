---
id: nxg:1yr2
title: Project Change Request (ECR) — Template
parent: nxg:8jys
type: template
template_id: project-change-request
version: 1
name: Project Change Request (ECR)
description: An Engineering Change Request — proposed change to a project's design, schedule, scope, or cost, reviewed for cross-system impact and dispositioned by the Change Control Board.
category: engineering
fields:
- id: ecr_number
  type: text
  required: true
- id: requester
  type: link
  required: true
  target_type: person
- id: requested_date
  type: date
  required: true
- id: project
  type: link
  required: true
  target_type: project
- id: change_class
  type: enum
  description: Class 1 = affects form/fit/function, certification, or interfaces. Class 2 = no impact to form/fit/function. Minor = documentation only.
  default: class_2
  values:
  - class_1
  - class_2
  - minor
- id: affected_systems
  type: link[]
  target_type: system
- id: affected_documents
  type: link[]
- id: priority
  type: enum
  default: routine
  values:
  - routine
  - priority
  - urgent
  - emergency
- id: status
  type: workflow_state
  default: draft
  states:
  - draft
  - submitted
  - in_review
  - ccb_pending
  - approved
  - rejected
  - implemented
  - verified
  - cancelled
  transitions:
    approved:
    - implemented
    - cancelled
    cancelled: []
    ccb_pending:
    - approved
    - rejected
    draft:
    - submitted
    - cancelled
    implemented:
    - verified
    - cancelled
    in_review:
    - ccb_pending
    - rejected
    - cancelled
    rejected: []
    submitted:
    - in_review
    - cancelled
    verified: []
- id: mass_impact_kg
  type: number
- id: cost_impact
  type: number
- id: schedule_impact_days
  type: number
- id: cert_impact
  type: enum
  default: none
  values:
  - none
  - documentation_only
  - requalification
  - recertification
- id: safety_impact
  type: enum
  default: none
  values:
  - none
  - low
  - medium
  - high
- id: ccb_decision_date
  type: date
- id: implementation_target_date
  type: date
- id: verification_target_date
  type: date
- id: ccb_members
  type: repeating_group
  description: Change Control Board reviewers and their decisions.
  fields:
  - id: name
    type: link
    required: true
    target_type: person
  - id: discipline
    type: enum
    values:
    - systems
    - structures
    - propulsion
    - avionics
    - thermal
    - software
    - quality
    - certification
    - programmatic
    - other
  - id: decision
    type: enum
    default: pending
    values:
    - pending
    - approve
    - approve_with_action
    - reject
    - abstain
  - id: action_required
    type: text
  - id: decision_date
    type: date
  - id: comment
    type: long_text
- id: related_ncrs
  type: link[]
- id: related_anomalies
  type: link[]
sections:
- id: description
  title: Description of Change
  required: true
- id: justification
  title: Justification
  required: true
- id: impact_assessment
  title: Impact Assessment
  required: true
- id: implementation_plan
  title: Implementation Plan
  required: true
- id: verification_plan
  title: Verification Plan
  required: true
- id: rollback_plan
  title: Rollback / Recovery
- id: notes
  title: Additional Notes
  user_appendable: true
system: true
system_content_hash: ac423c06475eaf77a397d16cb23726e5ee2e024aad0a0f09246fed1b3242f36f
---
# Project Change Request (ECR) — Template

A Project Change Request — also called an Engineering Change Request (ECR) or Engineering Change Notice (ECN) — captures any proposed change to a project's baselined design, configuration, scope, schedule, or cost. The structured fields make a project's ECR portfolio queryable: open Class 1 changes, ECRs with non-zero mass impact, pending CCB reviewers, recently verified changes by discipline.

## Example queries

- All open Class 1 ECRs for a project: `instance_of("project-change-request") AND field("project","=","[[orion-v2]]") AND field("change_class","=","class_1") AND field("status","!=","verified")`
- ECRs awaiting your CCB decision: `instance_of("project-change-request") AND row("ccb_members", "name", "=", "[[alun]]") AND row("ccb_members", "decision", "=", "pending")`
- ECRs that triggered recertification activity: `instance_of("project-change-request") AND field("cert_impact","=","recertification")`
