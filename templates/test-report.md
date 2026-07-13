---
id: nxg:554y
title: Test Report (Template)
parent: nxg:8jys
type: template
template_id: test-report
version: 1
name: Test Report
description: Verification & validation record — what was tested, against what requirement, by what procedure, with what result, on what unit, witnessed by whom.
category: engineering
fields:
- id: report_id
  type: text
  required: true
- id: test_date_start
  type: datetime
  required: true
- id: test_date_end
  type: datetime
- id: project
  type: link
  required: true
  target_type: project
- id: test_article
  type: link
  required: true
- id: serial_number
  type: text
  required: true
- id: configuration
  type: text
- id: test_type
  type: enum
  required: true
  values:
  - development
  - qualification
  - acceptance
  - system
  - integration
  - environmental
  - life
  - regression
  - demonstration
  - characterisation
- id: test_environment
  type: enum
  values:
  - ambient
  - thermal_vacuum
  - thermal_cycling
  - vibration
  - shock
  - acoustic
  - emi_emc
  - humidity
  - altitude
  - salt_fog
  - combined
  - flight
  - other
- id: requirements_verified
  type: link[]
  target_type: requirement
- id: test_procedure
  type: link
- id: procedure_revision
  type: text
- id: test_lead
  type: link
  required: true
  target_type: person
- id: test_engineer
  type: link
  target_type: person
- id: witnesses
  type: repeating_group
  fields:
  - id: name
    type: link
    required: true
    target_type: person
  - id: role
    type: enum
    required: true
    values:
    - customer
    - quality
    - certification_authority
    - supplier
    - engineering
    - programmatic
    - other
  - id: signature_date
    type: date
- id: result
  type: enum
  required: true
  values:
  - pass
  - pass_with_deviation
  - fail
  - incomplete
  - aborted
  - invalid
- id: deviations
  type: repeating_group
  fields:
  - id: description
    type: text
    required: true
  - id: severity
    type: enum
    required: true
    values:
    - minor
    - major
    - critical
  - id: disposition
    type: enum
    required: true
    values:
    - accept
    - retest
    - raise_ncr
    - raise_anomaly
    - raise_ecr
  - id: notes
    type: long_text
- id: status
  type: workflow_state
  default: draft
  states:
  - draft
  - in_test
  - executed
  - in_review
  - approved
  - rejected
  - superseded
  transitions:
    approved:
    - superseded
    draft:
    - in_test
    - rejected
    executed:
    - in_review
    - rejected
    in_review:
    - approved
    - rejected
    in_test:
    - executed
    - rejected
    rejected: []
    superseded: []
- id: related_anomalies
  type: link[]
- id: related_ncrs
  type: link[]
- id: data_package_location
  type: text
sections:
- id: objective
  title: Objective
  required: true
- id: setup
  title: Setup & Configuration
  required: true
- id: execution
  title: Execution Summary
  required: true
- id: results
  title: Results
  required: true
- id: discussion
  title: Discussion
  required: true
- id: conclusions
  title: Conclusions & Recommendations
  required: true
- id: notes
  title: Additional Notes
  user_appendable: true
system: true
system_content_hash: ad7c54acac2e328501b53a08ed9449fcbbd3c6593a75a32d7c704e4c18b39fd6
---
# Test Report (Template)

A Test Report is the V&V record for a single test execution. It captures what was tested, against what requirement, by what procedure, with what result, on what unit, with whom present. Test Reports are the primary evidence package for verification closure.

## Example queries

- All qualification test reports for a project: `instance_of("test-report") AND field("project","=","[[orion-v2]]") AND field("test_type","=","qualification")`
- Tests that produced anomalies: `instance_of("test-report") AND count_rows("related_anomalies") > 0`
- Tests verifying a specific requirement: `instance_of("test-report") AND field("requirements_verified","contains","[[req-thermal-014]]")`
- Tests witnessed by customer in the last quarter: `instance_of("test-report") AND row("witnesses", "role", "=", "customer") AND field("test_date_start",">=","2026-01-01")`

## V&V coverage

The combination of `test-report` and `requirements-record` enables a powerful coverage query: for any project, the set of requirements with no linked test report (via `requirements_verified`) is the V&V backlog. Adding the test-type filter separates qualification coverage from acceptance coverage on the same requirement.
