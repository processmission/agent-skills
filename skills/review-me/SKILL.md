---
# SPDX-FileCopyrightText: Copyright (c) 2026 Process Mission
# SPDX-License-Identifier: MIT
name: review-me
description: >-
  Run a design-first, implementation-last layered review structured from top-level
  architecture and functional safety perspectives. Applies to software, systems,
  and other engineering work governed by explicit constraints—not routine
  single-PR diff reviews. Skips concrete implementation details upfront, plans a
  layered review order and permitted inputs per layer, audits one layer at a time
  for design intent, boundary trade-offs, safety or risk invariants, hardcoding,
  dirty workarounds, dead elements, and architectural rot, confirms each layer
  before advancing, and inspects concrete details last.
---

Review the project or design top-down, design first and implementation last. Skip concrete implementation details upfront (source code, line-level artifacts, or execution specifics).

Start from top-level context only (overview docs, structure, manifests, and the user's scope) to propose a progressive, layer-by-layer review order, permitted inputs per layer, and ruleset for this subject. Arrange the stages from both a **top-level architecture** perspective and a **functional safety** perspective—moving from mission, hazards, and safe states down through partitioning, isolation, interfaces, and configuration to concrete implementation—so each layer constrains the one below it. Confirm the scope, baseline, and layer plan with the user before starting Layer 1.

Work **one layer at a time**; park lower-layer questions and implementation details for their own stage. At each layer, examine:

- **Design intent and boundary trade-offs** — why the layer exists, what invariants it owns, what stays inside versus outside, and any deliberate compromises.
- **Functional safety and risk discipline** — hazards, safe states, freedom from interference (spatial, temporal, communication, execution), fault containment, determinism, configuration integrity, and traceability, scaled to the project's assurance level (or general failure modes and risk containment when no safety standard applies).
- **Structural decay** — hardcoding, dirty code or ad-hoc workarounds, dead code or obsolete elements, and architectural rot as they show up at that layer.

Verify facts permitted by the active layer yourself (use a fresh-context sub-agent when available for broad lookups rather than asking the user), keep concrete implementation details closed until the final layer, and separate verified facts from assumptions or missing evidence. Treat missing evidence as a gap, never as proof of safety, and never equate review findings with formal ASIL/SIL certification. Design intent, trade-offs, and risk acceptance are the user's decisions.

Before leaving a layer, summarize settled decisions, accepted trade-offs, safety or risk gaps, and findings, then wait for explicit confirmation to advance. If a lower layer contradicts a settled upper layer, stop and reopen the affected upper layer instead of working around it. Inspect concrete implementation details only in the final layer against the confirmed upper-layer design, stay read-only unless the user asks for edits afterward, and finish with prioritized findings ordered top-down.
