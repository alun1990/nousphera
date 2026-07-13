---
id: nxg:9xwc
title: Meeting Notes (Template)
parent: nxg:8jys
type: template
template_id: meeting
version: 1
name: Meeting Notes
description: Notes from a meeting — attendees, agenda, discussion, decisions, and action items.
category: collaboration
fields:
- id: meeting_date
  type: datetime
  required: true
  description: When the meeting took place.
- id: meeting_type
  type: enum
  default: ad_hoc
  values:
  - standup
  - planning
  - review
  - retrospective
  - one_on_one
  - kickoff
  - ad_hoc
- id: attendees
  type: link[]
  description: People who attended.
  target_type: person
- id: project
  type: link
  description: Primary project or workstream.
  target_type: project
- id: duration_minutes
  type: number
  min: 0.0
- id: action_items
  type: repeating_group
  description: Concrete actions agreed during the meeting.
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
    - done
    - dropped
sections:
- id: agenda
  title: Agenda
  prefill: (list of agenda items)
- id: discussion
  title: Discussion
  required: true
- id: decisions
  title: Decisions
- id: notes
  title: Additional Notes
  user_appendable: true
system: true
system_content_hash: 80e0ce288450710251a965febe45eb83903034d2874849ecd9ba0818d4114040
---
# Meeting Notes (Template)

Use this template for any meeting where you want a durable record: standups, planning sessions, project reviews, one-on-ones, kickoffs.

## When to use it

- The meeting produces decisions or action items you'll want to find later.
- More than one person needs the same record afterwards.
- You'll want to query "what did we decide about X" or "what's open from last week's reviews".

## Example queries

- All open action items assigned to you: `row("action_items", "owner", "=", "[[alun]]") AND row("action_items", "status", "=", "open")`
- Standups from the last week: `instance_of("meeting") AND field("meeting_type","=","standup")`
- Decisions involving a specific project: `instance_of("meeting") AND field("project","=","[[knowledgeforge]]")`
