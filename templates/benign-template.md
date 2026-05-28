---
type: template
template_id: benign-template
version: 1
name: Benign Template
category: test
description: Plain test template with no injection content. Used for the registry happy-path install (UAT U1).
fields:
  - id: title
    type: text
    required: true
    description: Short title for this record.
  - id: details
    type: long_text
    description: Free-form details.
sections:
  - id: overview
    title: Overview
    required: false
    prefill: Describe the topic here.
---
# Benign Template

A safe sample template used to verify the registry install pipeline end to end.

## Overview

Replace this with your own content.
