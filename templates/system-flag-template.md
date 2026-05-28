---
type: template
template_id: system-flag-template
version: 1
name: System-Flag Template (strip test)
category: test
description: Declares system true in frontmatter to verify the SECU-05 strip-before-install. After install, the system flag must be absent from the written file.
system: true
fields:
  - id: title
    type: text
    required: true
sections:
  - id: overview
    title: Overview
    required: false
---
# System-Flag Template (strip test)

Installing this template must succeed, and the installed copy must not carry a
system flag — the install pipeline strips it before writing to the vault.
