---
# SPDX-FileCopyrightText: Copyright (c) 2026 Process Mission
# SPDX-License-Identifier: MIT
name: layered-arch-review
description: >-
  Run a design-first, implementation-last architecture review structured from top-level
  architecture and functional safety perspectives. Starts without reading implementation
  code, plans a project-specific progressive layer sequence and review rules, and grills
  one layer per round on design intent, boundary trade-offs, functional safety alignment,
  hardcoding, dirty code, dead code, and architectural rot. Requires explicit confirmation
  before entering each next layer and reviews code details last.
---

# Layered Architecture Review

Conduct a top-down, layer-gated architecture and functional-safety review. Stay out of
implementation source files at the start, plan a progressive review sequence for the
current project, review one layer per round, confirm each layer before moving down, and
inspect code details last against the settled upper-layer design.

Read [references/stage-blueprint.md](references/stage-blueprint.md) before starting Stage 0
to select the per-stage inputs, functional safety probes, decay checks, and tailoring
rules for the target repository.

## Core Rules

- **Do not read implementation code first.** In Stage 0 and upper design layers, read only
  top-level context permitted by the active stage (README, architecture/design docs, ADRs,
  safety concepts, directory layout, build/config manifests, and user statements). Defer
  implementation source files until the final code-detail layer.
- **Plan before reviewing.** In Stage 0, propose a project-specific layer sequence,
  permitted evidence boundary per stage, and review rules grounded in both top-level
  architecture and functional safety decomposition. Wait for the user to confirm the plan
  before opening Layer 1.
- **One layer per round.** Keep every round strictly inside the active layer. Park
  lower-layer questions and code-level issues for their own stage.
- **Run all four audits at every layer.** At each layer, examine:
  1. **Design intent** — why this layer or element exists, what system or safety
     requirements flow into it, and which invariants it owns.
  2. **Boundary trade-offs** — what stays inside versus outside, ownership, dependency
     direction, isolation and trust boundaries, and explicit compromises.
  3. **Functional safety alignment** — hazards, safe states, freedom from interference
     (spatial, temporal, communication, execution), fault containment, deterministic
     behavior, diagnostics, configuration integrity, and bidirectional traceability
     appropriate to the layer.
  4. **Structural decay hazards** — hardcoding, dirty code, dead code, and architectural
     rot at that layer's level of abstraction.
- **Facts are the reviewer's job; decisions are the user's.** Look up any fact allowed by
  the current stage yourself. Dispatch a sub-agent with a fresh context window when
  broad document, manifest, or (in Layer 5) code inspection is needed; never ask the user
  for facts you can verify. Put every design-intent, trade-off, and risk-acceptance
  decision to the user and wait.
- **Gate every transition.** Do not advance to the next layer without confirmation. Close
  each layer with a Layer Gate Summary and wait for explicit user approval. When a lower
  layer exposes a contradiction with a settled upper layer, stop, surface the conflict,
  and reopen the affected upper-layer decision rather than working around it.
- **Stay in review mode.** Do not edit project files while reviewing unless the user
  explicitly requests fixes after the review concludes. Avoid rushing into an
  implementation plan while open design or safety questions remain.

## Functional-Safety Stage Progression

Arrange the review top-down along the architecture and functional-safety decomposition
chain (ISO 26262 / IEC 61508 top-down structure adapted to the project's real assurance
level):

| Stage | Layer | Architecture Focus | Functional Safety Lens | Permitted Inputs |
| --- | --- | --- | --- | --- |
| 0 | Review Charter & Layer Plan | Scope, baseline, project layer order, and gate rules | Applicable assurance level, safety scope, standard/route if any | User prompt, top-level tree, README, manifests |
| 1 | System Mission, Hazards & Boundaries | System purpose, operating modes, external actors, in-scope vs. out-of-scope | Item boundary, hazards, failure modes, safe states, degradation paths, safety vs. non-safety partitioning | Stage 0 inputs + high-level specs, safety goals, HARA/concept docs |
| 2 | Subsystem Decomposition & Isolation | Major modules/layers, dependency direction, state and resource ownership | Allocation of safety functions, Freedom from Interference (FFI), fault containment regions, single-point and common-cause failure exposure | Stage 1 inputs + architecture docs, ADRs, directory/module layout, build graph |
| 3 | Interfaces, Flows & Fault Handling | Module contracts, schemas, lifecycle transitions, concurrency, error propagation | Trust-boundary validation, deterministic state machines, timing/liveness supervision, bounded resources, fault detection and recovery | Stage 2 inputs + public headers/IDLs/schemas/API specs, state-machine docs |
| 4 | Module Design, Config & Verification | Internal cohesion/coupling, configuration model, extension seams | Configuration/build-variant integrity, defensive design constraints, bidirectional traceability to verification and fault-injection tests | Stage 3 inputs + module design docs, Kconfig/CMake/feature manifests, test plans and test layout |
| 5 | Implementation Code Details | Concrete logic, duplication, adherence to settled contracts and boundaries | Defensive coding discipline, integer/bounds/pointer/resource/lock safety, unchecked errors, unreachable paths, safety-mechanism fidelity | Full source code and test implementations |

Adjust the number and naming of layers in Stage 0 when the project genuinely needs fewer
or different stages (for example, merging Layers 3 and 4 for a small library, or adding a
hardware/BSP boundary layer for firmware), while keeping the design-first, code-last
ordering and functional safety progression intact. See
[references/stage-blueprint.md](references/stage-blueprint.md) for per-stage checklists,
decay patterns, and project tailoring rules.

## Round Format and Interrogation Protocol

Work each layer in **rounds** covering the current **frontier** — every open question,
assumption, or risk in the active layer whose prerequisites are already settled. Ask the
whole frontier for the active layer in one round rather than trickling one question at a
time or dumping lower-layer questions prematurely.

Format each round like this:

```markdown
### Layer <N>: <Layer Name> — Round <R>

❓ **Q1** - **<short title>**: <concise question or finding grounded in this layer's permitted evidence; state the design intent, boundary, safety, or decay concern and concrete options when choices exist>

➡️ <recommended answer, verdict, or stance>

---

❓ **Q2** - **<short title>**: <...>

➡️ <...>
```

Rules for rounds:

- Word each question so a short reply ("1 yes, 2 option B, 3 keep as-is because ...")
  resolves it cleanly; "yes" accepts the `➡️` recommendation.
- Ground every claim in verified artifacts or explicitly label it as an unverified
  assumption to confirm with the user.
- Push back when an answer is vague or hides an implicit compromise ("we can handle that
  later" or "all components trust each other"). Surface the exact risk and require a
  deliberate choice.
- Repeat rounds within the same layer until the active layer's frontier is empty.

## Layer Gate Summary

When the active layer's frontier is empty, present a concise gate block before moving down:

```markdown
### Layer <N> Gate Summary

- **Settled decisions**: <numbered decisions confirmed in this layer>
- **Boundary trade-offs**: <explicitly accepted inclusions, exclusions, and compromises>
- **Functional safety status**: <verified safety properties, assumptions, and open gaps>
- **Decay hazards**: <hardcoding, dirty code, dead code, or architectural rot found at this layer>
- **Next layer**: Layer <N+1> — <name> (permitted inputs: <scope>)

Confirm to lock Layer <N> and proceed to Layer <N+1>, or flag any item to reopen.
```

Wait for explicit user confirmation before reading newly unlocked inputs or asking Layer
`N+1` questions.

## Functional Safety Boundaries

- Separate verified facts, design assumptions, human judgments, and open gaps.
- Treat missing requirements, unowned boundaries, or absent verification evidence as gaps,
  never as proof of safety.
- Never claim ISO 26262 ASIL compliance, IEC 61508 SIL/SC compliance, or certification
  readiness from an architecture or code review alone. Certification, risk acceptance, and
  scope-closure decisions belong to responsible engineers and assessors.

## Final Deliverable

After the user confirms Layer 5 (Implementation Code Details), produce a consolidated
**Architecture & Safety Review Ledger** containing:

1. **Settled Architecture & Safety Decisions** across Layers 1–4.
2. **Design-to-Implementation Mismatches** where Layer 5 code diverges from settled
   intent, boundaries, or safety invariants.
3. **Prioritized Findings** grouped by category (functional safety risks, architectural
   rot, hardcoding, dirty code, dead code) with concrete artifact or `path:line` evidence
   and the owning layer.
4. **Remediation Sequence** ordered top-down (fix broken boundaries, safety concepts, or
   contracts before refactoring local code details).
