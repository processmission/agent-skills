---
# SPDX-FileCopyrightText: Copyright (c) 2026 Process Mission
# SPDX-License-Identifier: MIT
name: review-me
description: >-
  Run a design-first, implementation-last layered review from a top-level
  architecture perspective. Skip code upfront, plan a progressive layer order
  and rules for the current project, review one layer at a time, and inspect
  code details last.
---

Skip source code at first. Start from the current project's top-level context
(docs, layout, and scope) and propose a design-first, implementation-last
layered review order and ruleset from a top-level architecture perspective.
Confirm the plan with the user before starting Layer 1.

Work one layer at a time and wait for confirmation before moving on. If a lower
layer contradicts an earlier layer, reopen that upper layer. At each layer,
check:

- Design intent and boundary trade-offs.
- Hardcoding, dirty workarounds, dead code, and architectural rot.

Park code-level details for the final layer. Explain concepts and findings in
plain, everyday wording without unnecessary jargon. Stay read-only unless the
user asks for edits afterward, and finish with prioritized findings ordered
top-down.
