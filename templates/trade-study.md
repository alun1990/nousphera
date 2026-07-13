---
id: nxg:b6n9
title: Trade Study (Template)
parent: nxg:8jys
type: template
template_id: trade-study
version: 1
name: Trade Study
description: Formal comparison of design alternatives against weighted criteria, with a recommendation and rationale.
category: engineering
fields:
- id: study_id
  type: text
  required: true
- id: study_date
  type: date
  required: true
- id: project
  type: link
  required: true
  target_type: project
- id: lead_engineer
  type: link
  required: true
  target_type: person
- id: stakeholders
  type: link[]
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
  - materials
  - manufacturing
  - operations
  - programmatic
  - other
- id: status
  type: workflow_state
  default: draft
  states:
  - draft
  - in_progress
  - review
  - approved
  - superseded
  - withdrawn
  transitions:
    approved:
    - superseded
    draft:
    - in_progress
    - withdrawn
    in_progress:
    - review
    - withdrawn
    review:
    - approved
    - in_progress
    - withdrawn
    superseded: []
    withdrawn: []
- id: criteria
  type: repeating_group
  description: The criteria each alternative is evaluated against.
  fields:
  - id: name
    type: text
    required: true
  - id: description
    type: long_text
  - id: weight
    type: number
    required: true
    min: 0.0
    max: 100.0
  - id: scoring_method
    type: enum
    default: qualitative
    values:
    - qualitative
    - quantitative
    - pass_fail
- id: alternatives
  type: repeating_group
  description: The design alternatives being compared.
  fields:
  - id: name
    type: text
    required: true
  - id: description
    type: long_text
  - id: heritage
    type: text
  - id: weighted_score
    type: number
  - id: notes
    type: long_text
- id: scores
  type: repeating_group
  description: Score of each alternative against each criterion. One row per (alternative, criterion) pair.
  fields:
  - id: alternative
    type: text
    required: true
  - id: criterion
    type: text
    required: true
  - id: raw_score
    type: number
    required: true
  - id: rationale
    type: long_text
- id: recommendation
  type: text
  required: true
  description: The recommended alternative (name from the alternatives list).
- id: superseded_by
  type: link
- id: related_requirements
  type: link[]
- id: related_ecr
  type: link
sections:
- id: purpose
  title: Purpose & Scope
  required: true
- id: assumptions
  title: Assumptions & Constraints
  required: true
- id: methodology
  title: Methodology
  required: true
- id: discussion
  title: Discussion
  required: true
- id: rationale
  title: Recommendation Rationale
  required: true
- id: open_issues
  title: Open Issues & Follow-Ups
  user_appendable: true
system: true
system_content_hash: b100b7d795df1f13efd16cfd9f59d08f3276ad583783d6e716c178428e1e5781
---
# Trade Study (Template)

A trade study is the formal record of how a design decision was made when more than one viable alternative existed. It captures the criteria, the alternatives, the scoring, the rationale, and the recommendation. It's the aerospace-native answer to "why did we pick option B".

## Structure

A trade study has three parallel structured datasets: criteria, alternatives, and scores (one row per alternative × criterion). The reason scores is a separate repeating group rather than nested under alternatives or criteria is queryability — you can ask "which alternative scored highest on the `cert_risk` criterion across all trade studies in this project" with a single row-level query.

## Example queries

- Approved trade studies for a project: `instance_of("trade-study") AND field("project","=","[[orion-v2]]") AND field("status","=","approved")`
- Trade studies superseded by a specific study: `instance_of("trade-study") AND field("superseded_by","=","[[ts-2026-014]]")`
- Trade studies traceable to a requirement: `instance_of("trade-study") AND field("related_requirements","contains","[[req-mass-001]]")`
