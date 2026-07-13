---
id: nxg:ux83
title: Requirements Record (Template)
parent: nxg:8jys
type: template
template_id: requirements-record
version: 1
name: Requirements Record
description: A single requirement with type, priority, status, rationale, source, acceptance criteria, and traceability.
category: engineering
fields:
- id: requirement_id
  type: text
  required: true
- id: requirement_type
  type: enum
  required: true
  values:
  - functional
  - non_functional
  - constraint
  - business
  - regulatory
- id: priority
  type: enum
  description: MoSCoW priority — Must, Should, Could, Won't (this release).
  default: should
  values:
  - must
  - should
  - could
  - wont
- id: status
  type: workflow_state
  default: draft
  states:
  - draft
  - proposed
  - approved
  - implemented
  - verified
  - deprecated
  transitions:
    approved:
    - implemented
    - deprecated
    deprecated: []
    draft:
    - proposed
    implemented:
    - verified
    - deprecated
    proposed:
    - approved
    - deprecated
    verified:
    - deprecated
- id: source
  type: text
  description: Stakeholder, document, regulation, or other origin.
- id: owner
  type: link
  target_type: person
- id: target_release
  type: text
- id: tags
  type: multi_select
  values:
  - security
  - performance
  - accessibility
  - ux
  - infrastructure
  - data
  - compliance
- id: traceability
  type: repeating_group
  description: Links to related items (parents, children, test cases, design docs, ADRs).
  fields:
  - id: relation
    type: enum
    required: true
    values:
    - parent
    - child
    - derived_from
    - derives
    - verifies
    - verified_by
    - references
    - conflicts_with
  - id: target
    type: link
    required: true
  - id: note
    type: text
sections:
- id: description
  title: Description
  required: true
- id: rationale
  title: Rationale
  required: true
- id: acceptance_criteria
  title: Acceptance Criteria
  required: true
- id: notes
  title: Notes
  user_appendable: true
system: true
system_content_hash: 275ca75c6570e717c37d887d0958ea0f912e8bbc8b3a8929e6a0166af214d134
---
# Requirements Record (Template)

Each requirement is its own note. This is intentional: requirements need stable identifiers, traceability links to many other artefacts, individual workflow states, and version history independently of any aggregated "requirements doc".

## Example queries

- All "must" requirements still in draft: `instance_of("requirements-record") AND field("priority","=","must") AND field("status","=","draft")`
- Security requirements implemented but not verified: `instance_of("requirements-record") AND field("tags","contains","security") AND field("status","=","implemented")`
- Requirements traced to a specific test case: `instance_of("requirements-record") AND row("traceability", "target", "=", "[[test-auth-014]]")`
- Orphaned requirements: `instance_of("requirements-record") AND count_rows("traceability") = 0`
