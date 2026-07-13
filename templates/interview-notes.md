---
id: nxg:eyqw
title: Interview Notes (Template)
parent: nxg:8jys
type: template
template_id: interview-notes
version: 1
name: Interview Notes
description: Structured notes from a user research interview or stakeholder conversation, including consent, themes, supporting quotes, and follow-ups.
category: research
fields:
- id: interviewee
  type: text
  required: true
- id: interviewee_role
  type: text
- id: interviewee_org
  type: text
- id: interview_date
  type: datetime
  required: true
- id: duration_minutes
  type: number
  min: 0.0
- id: interviewer
  type: link
  required: true
  target_type: person
- id: note_taker
  type: link
  target_type: person
- id: research_question
  type: long_text
- id: research_project
  type: link
- id: consent_recorded
  type: boolean
  default: false
- id: recording_available
  type: boolean
  default: false
- id: anonymise
  type: boolean
  default: false
- id: themes
  type: repeating_group
  fields:
  - id: theme
    type: text
    required: true
  - id: supporting_quotes
    type: long_text
  - id: strength
    type: enum
    default: moderate
    values:
    - weak
    - moderate
    - strong
- id: open_questions
  type: repeating_group
  fields:
  - id: question
    type: text
    required: true
  - id: follow_up_action
    type: text
sections:
- id: context
  title: Context
- id: notes
  title: Notes
  required: true
- id: takeaways
  title: Key Takeaways
  required: true
- id: follow_ups
  title: Follow-Ups
  user_appendable: true
system: true
system_content_hash: 5e17448b6e32cdeef45fc6d1ec53ec72fc8b3c5195b6344baaea4ee88f84b6c8
---
# Interview Notes (Template)

Structured capture of a single interview or stakeholder conversation. The structured fields make it possible to synthesise themes across many interviews without re-reading every note.

## When to use it

- User research interview.
- Stakeholder discovery conversation.
- Subject-matter-expert deep dive.
- Customer onboarding or support call where you want learning to be reusable.

## Example queries

- All interviews supporting a specific theme: `instance_of("interview-notes") AND row("themes", "theme", "contains", "onboarding friction")`
- Strong support for a theme: `row("themes", "theme", "=", "trust") AND row("themes", "strength", "=", "strong")`
- Interviews without consent recorded (compliance flag): `instance_of("interview-notes") AND field("consent_recorded","=",false)`
