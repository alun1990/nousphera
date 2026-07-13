---
category: programmatic
description: Formal authorisation of a project — boundaries, objectives, success criteria, budget, schedule, stakeholders, assumptions, risks, and gating. Revised through controlled versioning.
fields:
- description: Short identifier for citing this charter elsewhere (e.g. CHTR-2026-001).
  id: charter_id
  required: true
  type: text
- id: project
  required: true
  target_type: project
  type: link
- description: When this version of the charter was authorised.
  id: charter_date
  required: true
  type: date
- description: Who has authority to approve and re-baseline the charter.
  id: approval_authority
  required: true
  target_type: person
  type: link
- description: Project lead accountable for execution.
  id: lead
  target_type: person
  type: link
- description: Authorised budget envelope.
  id: budget
  min: 0.0
  type: number
- default: USD
  description: Currency or unit (e.g. USD, GBP, person-months).
  id: budget_units
  type: text
- description: Period of performance — start.
  id: pop_start
  type: date
- description: Period of performance — end.
  id: pop_end
  type: date
- description: Name of the next gate or milestone the charter commits to.
  id: next_gate
  type: text
- description: Committed date of the next gate.
  id: next_gate_date
  type: date
- default: draft
  id: status
  states:
  - draft
  - active
  - revised
  - closed
  - withdrawn
  transitions:
    active:
    - revised
    - closed
    - withdrawn
    closed: []
    draft:
    - active
    - withdrawn
    revised:
    - active
    - closed
    withdrawn: []
  type: workflow_state
- default: 1
  description: Charter revision counter. Increments on each re-baseline.
  id: version
  min: 1.0
  type: number
- description: The prior charter instance this version supersedes.
  id: supersedes
  type: link
- description: What the project is authorised to achieve.
  fields:
  - description: Short id referenced from success criteria (e.g. OBJ-1).
    id: objective_id
    required: true
    type: text
  - id: statement
    required: true
    type: text
  id: objectives
  type: repeating_group
- description: Concrete, measurable criteria for declaring the project successful. Reference an objective by id.
  fields:
  - description: id of the objective this criterion belongs to.
    id: objective_ref
    type: text
  - id: criterion
    required: true
    type: text
  - description: How success is measured.
    id: metric
    type: text
  - description: The value or condition that satisfies the criterion.
    id: threshold
    type: text
  id: success_criteria
  type: repeating_group
- description: Work explicitly in scope.
  fields:
  - id: description
    required: true
    type: text
  id: scope_in
  type: repeating_group
- description: Work explicitly out of scope. Pre-empts future scope-creep arguments.
  fields:
  - id: description
    required: true
    type: text
  id: scope_out
  type: repeating_group
- description: Concrete artefacts the project commits to producing.
  fields:
  - id: description
    required: true
    type: text
  - id: due_date
    type: date
  - default: planned
    id: status
    type: enum
    values:
    - planned
    - in_progress
    - delivered
    - dropped
  id: deliverables
  type: repeating_group
- description: People or groups with an interest in the project's outcome.
  fields:
  - id: person
    required: true
    target_type: person
    type: link
  - id: role
    type: text
  - default: neutral
    id: interest
    type: enum
    values:
    - sponsor
    - supportive
    - neutral
    - skeptical
    - opposed
  id: stakeholders
  type: repeating_group
- description: What the charter assumes to be true. Each assumption pairs with its if_invalid consequence.
  fields:
  - id: assumption
    required: true
    type: text
  - description: What happens to the project if this assumption proves false.
    id: if_invalid
    type: text
  id: assumptions
  type: repeating_group
- description: Hard constraints binding the project.
  fields:
  - id: description
    required: true
    type: text
  - default: other
    id: kind
    type: enum
    values:
    - budget
    - schedule
    - technical
    - regulatory
    - policy
    - resource
    - other
  id: constraints
  type: repeating_group
- description: Headline risks tracked at the charter level.
  fields:
  - id: description
    required: true
    type: text
  - default: possible
    id: likelihood
    type: enum
    values:
    - unlikely
    - possible
    - likely
    - near_certain
  - default: moderate
    id: impact
    type: enum
    values:
    - minor
    - moderate
    - severe
    - catastrophic
  - id: mitigation
    type: text
  id: top_risks
  type: repeating_group
- description: Boundary interfaces with other projects, teams, or external entities.
  fields:
  - id: counterparty
    required: true
    type: text
  - id: description
    type: text
  id: interfaces
  type: repeating_group
- id: related_requirements
  target_type: requirement
  type: link[]
id: nxg:nrzk
name: Project Charter
parent: nxg:8jys
sections:
- id: purpose
  prefill: Why this project exists and the context that motivates it.
  required: true
  title: Purpose & Background
- description: Why the project is being authorised now, and what alternatives were considered.
  id: rationale
  title: Authorisation Rationale
- description: Triggers and decisions behind each re-baseline. Append a dated entry on every status transition to "revised".
  id: change_control
  title: Change Control
- id: notes
  title: Additional Notes
  user_appendable: true
summary: A project charter formally authorizes a project with defined boundaries, objectives, and constraints, serving as a living reference for scope, risks, and success criteria, revised through controlled versioning and enriched by explicit out-of-scope and assumption-impact fields.
summary_hash: 0dbec739238e1270
system: false
template_id: project-charter
title: Project Charter (Template)
type: template
version: 1
---
# Project Charter (Template)

A project charter is the formal authorisation artifact: the document that says what the project is allowed to do, who is accountable for it, against what success criteria, within what budget and schedule envelope, until what gate. Unlike a retrospective or trade study, a charter is read and re-read throughout the project's life — at every milestone the question "are we still doing what the charter said?" gets asked against this document.

## Structure

A charter has two layers. The **envelope** is a small set of scalar fields that describe the authorisation boundaries — budget, period of performance, next gate, approval authority. The **substance** is a set of parallel structured lists — objectives, success criteria, scope in, scope out, deliverables, stakeholders, assumptions, constraints, top risks, interfaces — each queryable independently.

Following the trade-study convention, `objectives` and `success_criteria` are separate repeating groups rather than nested, so success criteria can be queried across projects ("which projects have a sub-1kg mass success criterion?") without descending into nested structures. The cost is that the linkage between an objective and its criteria is by id reference rather than structural containment — acceptable for the queryability gain.

## Revision discipline

Charters get revised. The `version`, `supersedes`, `status` (with a `revised` state), and the `change_control` section together support this: when the charter changes, a new instance is created with `supersedes` pointing at the previous one and the previous one's status set to `revised`. The `change_control` section records what triggered the re-baseline. Charters whose `revised` count grows fast across a program are a programmatic signal worth surfacing — either the front-end planning was thin, or the operating environment is more volatile than the program assumed.

## The under-used fields

Two fields earn their keep more often than people expect:

- **`scope_out`** — the explicit out-of-scope list. Most scope-creep arguments later in a project are arguments about whether something was *implicitly* excluded. Writing it down at charter time turns those arguments into citation lookups.
- **`assumptions.if_invalid`** — what happens to the project if the assumption proves false. An assumption register without this field is documentation; with it, it's a working risk-watch list.

## Example queries

- Active charters across the organisation: `instance_of("project-charter") AND field("status","=","active")`
- Charters approaching their committed next gate in 90 days: `instance_of("project-charter") AND field("status","=","active") AND field("next_gate_date","<",today+90d)`
- Charters carrying severe top risks: `instance_of("project-charter") AND row("top_risks","impact","=","severe")`
- Charters whose assumptions touch a specific external dependency: `instance_of("project-charter") AND row("assumptions","assumption","contains","GLM-OCR")`
- Charters revised more than twice: `instance_of("project-charter") AND field("version",">",2)`
- Charters whose deliverables are slipping: `instance_of("project-charter") AND row("deliverables","status","=","in_progress") AND row("deliverables","due_date","<",today)`
- Stakeholders flagged as opposed across all active projects: `instance_of("project-charter") AND field("status","=","active") AND row("stakeholders","interest","=","opposed")`
