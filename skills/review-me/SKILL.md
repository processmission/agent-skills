---
# SPDX-FileCopyrightText: Copyright (c) 2026 Process Mission
# SPDX-License-Identifier: MIT
name: review-me
description: >-
  Run a design-first, code-last architecture review structured from top-level
  architecture and functional safety perspectives. Starts without reading
  implementation code, plans a project-specific layered review sequence and rules,
  reviews one layer at a time for design intent, boundary trade-offs, safety
  invariants, hardcoding, dirty code, dead code, and architectural rot, confirms
  each layer before advancing, and inspects code details last.
---

Review the project top-down, design first and code last. Do not read implementation source files upfront.

Start from top-level context only (directory layout, README, architecture docs, build manifests, and the user's scope) to propose a progressive, layer-by-layer review order and ruleset for this repository. Arrange the stages from both a **top-level architecture** perspective and a **functional safety** perspective—moving from system mission, hazards, and safe states down through partitioning, isolation, interfaces, and configuration to implementation—so each layer constrains the one below it. Confirm the scope, baseline, and layer plan with the user before starting Layer 1.

Work **one layer at a time**; park lower-layer questions and code-level details for their own stage. At each layer, examine:

- **Design intent and boundary trade-offs** — why the layer exists, what invariants it owns, what stays inside versus outside, and any deliberate compromises.
- **Functional safety** — hazards, safe states, freedom from interference (spatial, temporal, communication, execution), fault containment, determinism, configuration integrity, and traceability scaled to the project's assurance level.
- **Structural decay** — hardcoding, dirty code, dead code, and architectural rot as they show up at that layer.

Verify facts permitted by the active layer yourself (use a fresh-context sub-agent for broad lookups rather than asking the user), keep implementation files closed until the final layer, and separate verified facts from assumptions or missing evidence. Treat missing evidence as a gap, never as proof of safety, and never equate review findings with formal ASIL/SIL certification. Design intent, trade-offs, and risk acceptance are the user's decisions.

Before leaving a layer, summarize settled decisions, accepted trade-offs, safety gaps, and findings, then wait for explicit confirmation to advance. If a lower layer contradicts a settled upper layer, stop and reopen the affected upper layer instead of working around it. Inspect implementation code only in the final layer against the confirmed upper-layer design, stay read-only unless the user asks for edits afterward, and finish with prioritized findings ordered top-down.
