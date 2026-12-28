<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Process Mission
SPDX-License-Identifier: MIT
-->

# Stage Blueprint and Functional Safety Reference

Use this blueprint to plan Stage 0 and drive Layers 1–5 of `layered-arch-review`. Each
stage pairs top-level architecture review with functional safety decomposition (modeled on
ISO 26262 and IEC 61508 top-down rigor) and tracks how hardcoding, dirty code, dead code,
and architectural rot appear at that layer before any implementation code is read.

## Stage 0: Review Charter and Layer Plan

**Objective.** Lock review scope, repository baseline, assurance level, layer order,
permitted evidence boundaries, and exit rules before reviewing any layer.

- **Permitted inputs:** User prompt, top-level directory listing, `README`, `MAINTAINERS`,
  top-level build or package manifests (`CMakeLists.txt`, `Cargo.toml`, `package.json`,
  `pyproject.toml`, `Kconfig`, `west.yml`), and top-level doc index.
- **Forbidden inputs:** Implementation source files, test implementation files, detailed
  diffs, or internal helper modules.
- **Architecture probes:**
  - What is the exact review target (whole repository, subsystem, redesign, release
    candidate, or feature branch) and Git baseline?
  - Which layers exist in this project, and what is the proposed top-down order?
  - Which constraints are fixed (external APIs, hardware target, ABI, protocol, legacy
    compat) versus open for change?
- **Functional safety probes:**
  - Does this project operate under a formal safety standard (ISO 26262 ASIL, IEC 61508
    SIL/SC, DO-178C, IEC 62304) or high-assurance engineering without formal certification?
  - If formal safety applies, what is the safety scope boundary (item, platform, or
    component), target integrity level, and lifecycle route?
  - Which safety properties are non-negotiable even for non-certified systems (fault
    containment, fail-safe defaults, bounded resource usage, deterministic recovery)?
- **Exit gate:** User approves the tailored layer sequence, assurance level, and review
  rules.

---

## Layer 1: System Mission, Hazards, and Trust Boundaries

**Objective.** Verify why the system exists, what failure modes can cause harm or
unacceptable loss, what safe states exist, and where system boundaries sit.

- **Permitted inputs:** Stage 0 inputs plus top-level product specs, architecture overview,
  item definition, HARA, safety goals, threat/hazard models, and operational manuals.
- **Forbidden inputs:** Internal subsystem design files, API headers, and source code.
- **Architecture probes:**
  - What core problem and invariants justify the system's existence?
  - What are the operational modes (init, normal, degraded, recovery, shutdown, update)?
  - Which external actors, hardware peripherals, or upstream services interact with the
    system, and what is explicitly out of scope?
- **Functional safety probes:**
  - What primary hazards or critical failure modes exist across operational modes?
  - What is the defined safe state (or degraded operating mode) for each critical failure,
    and what is the maximum fault-tolerant time interval (FTTI) or recovery deadline?
  - Where is the boundary between safety-related functions and non-safety (QM) functions?
  - Are safety assumptions about external systems, operators, or hardware explicitly
    documented and owned?
- **Layer 1 decay hazards:**
  - *Hardcoding:* Target hardware, single-customer workflow, deployment topology, or magic
    timing limits baked into the system concept instead of parameterized requirements.
  - *Dirty design:* Contradictory goals patched together without priority order; implicit
    assumptions that external inputs or hardware are always valid.
  - *Dead scope:* Legacy operational modes, retired product promises, or abandoned
    requirements still shaping the architecture without an active owner.
  - *Architectural rot:* Mission creep that silently expanded the system past its original
    safety or trust boundaries.
- **Exit gate:** System mission, operational modes, hazards, safe states, and top-level
  in-scope/out-of-scope boundaries are settled.

---

## Layer 2: Subsystem Decomposition, Isolation, and Architecture Boundaries

**Objective.** Verify how the system splits into subsystems or layers, whether dependency
directions hold, and how faults are contained so non-safety or faulty components cannot
corrupt critical functions.

- **Permitted inputs:** Layer 1 inputs plus architecture diagrams, ADRs, technical safety
  concepts, subsystem READMEs, directory tree (module layout), and build dependency graphs.
- **Forbidden inputs:** Detailed function bodies and internal implementation code.
- **Architecture probes:**
  - What are the major subsystems, what single responsibility does each own, and who owns
    shared mutable state?
  - Is the dependency graph strictly directed and acyclic (control plane vs. data plane,
    mechanism vs. policy, platform-independent core vs. hardware/OS adaptation)?
  - Where are the deliberate boundary trade-offs (performance vs. isolation, monolith vs.
    service, compile-time vs. runtime binding)?
- **Functional safety probes:**
  - How are safety functions allocated across subsystems, and how is mixed-criticality
    separation enforced?
  - How is **Freedom from Interference (FFI)** achieved across all four dimensions:
    1. *Spatial* (MMU/MPU isolation, address spaces, privilege rings, memory ownership)
    2. *Temporal* (scheduling budgets, priority ceilings, execution time limits, watchdog
       independence)
    3. *Communication* (validated IPC/message channels, backpressure, no unchecked shared
       buffers)
    4. *Execution* (control-flow integrity, exception/trap containment, restart isolation)
  - Where are the **Fault Containment Regions (FCRs)**, single points of failure (SPOF),
    and common-cause failure (CCF) paths (shared clocks, power, allocators, locks, bus,
    or runtime)?
  - If monitoring or redundancy exists, is the monitor genuinely independent from the
    monitored component?
- **Layer 2 decay hazards:**
  - *Hardcoding:* Board, SoC, OS, or deployment specifics hardcoded inside core/domain
    subsystems instead of behind a clean adaptation boundary.
  - *Dirty architecture:* Layer-skipping shortcuts, upward callbacks that invert
    dependencies, shared mutable globals bridging isolated domains, or unowned glue
    modules.
  - *Dead architecture:* Vestigial subsystems, empty abstraction wrappers, or deprecated
    migration layers kept alive with no remaining callers.
  - *Architectural rot:* Gradual erosion of isolation boundaries, circular dependencies,
    or QM utilities pulled into the safety-critical dependency closure.
- **Exit gate:** Subsystem responsibilities, dependency direction, FFI mechanisms, and fault
  containment boundaries are settled.

---

## Layer 3: Interfaces, Contracts, Data/Control Flows, and Fault Handling

**Objective.** Verify boundary contracts between subsystems: data ownership, state
transitions, timing and resource bounds, error propagation, and fault-handling paths.

- **Permitted inputs:** Layer 2 inputs plus public headers, interface/trait definitions,
  IDL/Protobuf/OpenAPI schemas, IPC protocol specs, state-machine docs, and error-code
  catalogs.
- **Forbidden inputs:** Private module internals and line-by-line function implementations.
- **Architecture probes:**
  - Are interface contracts explicit on inputs, outputs, preconditions, postconditions,
    ownership/lifetime, concurrency/reentrancy, and ordering?
  - Are data flows and control flows traceable end-to-end without hidden side channels?
  - How do errors cross boundaries — explicit typed statuses, propagation rules, or
    ambiguous sentinels?
- **Functional safety probes:**
  - Where do untrusted or lower-integrity inputs enter a higher-integrity boundary, and
    what range, type, sequence, and plausibility checks guard that boundary?
  - Are state machines complete and deterministic — every state, legal transition,
    invalid event, timeout, and transition to safe/degraded state explicitly defined?
  - Are resources strictly bounded at the contract level (buffer sizes, queue depths,
    retry limits, timeouts, dynamic allocation policy)?
  - How are faults detected, reported, latched, and cleared (diagnostic coverage,
    watchdogs, heartbeats, CRC/sequence counters, safe default outputs)?
- **Layer 3 decay hazards:**
  - *Hardcoding:* Magic timeouts, buffer sizes, retry counts, or protocol offsets duplicated
    across callers instead of owned by a single contract definition.
  - *Dirty contracts:* Boolean trap parameters, overloaded return codes, silent error
    swallowing, "temporary" compatibility shims, or implicit call-order requirements.
  - *Dead contracts:* Unused API parameters, obsolete enum variants, dead callbacks,
    unreferenced RPC/IPC messages, or deprecated protocol fields nobody removes.
  - *Architectural rot:* Leaky abstractions exposing internal data layouts across
    boundaries, or divergent duplicate struct/schema definitions across subsystems.
- **Exit gate:** Critical interfaces, boundary validation rules, state transitions, and
  fault-handling contracts are settled.

---

## Layer 4: Module Design, Configuration Integrity, and Verification Strategy

**Objective.** Verify internal module boundaries, build/runtime configuration integrity,
defensive design constraints, and verification traceability before reading full code.

- **Permitted inputs:** Layer 3 inputs plus module design docs, file layout inside
  subsystems, build/config files (`Kconfig`, `CMakeLists.txt`, feature flags, linker
  scripts, CI/test matrix), and test plans/test file inventory.
- **Forbidden inputs:** Line-by-line review of all source code bodies (targeted lookup of
  config/build wiring is allowed to verify facts).
- **Architecture probes:**
  - Does each module have crisp cohesion and clean seams for replacement or testing?
  - What is configured at build time versus boot/runtime, and is there a single source of
    truth for defaults and limits?
  - Are cross-cutting concerns (logging, telemetry, retries, memory allocation, locking)
    consistently owned rather than ad hoc per module?
- **Functional safety probes:**
  - Can safety requirements and safety mechanisms be traced bidirectionally to specific
    modules, configuration options, and verification tests?
  - Can build flags, feature toggles, or runtime config silently disable safety checks,
    bounds validation, watchdogs, or isolation?
  - Does module design uphold defensive constraints (bounded loops, deterministic memory
    lifetime, explicit initialization, lock ordering, interrupt/reentrancy discipline)?
  - Does the verification strategy cover normal paths, boundary conditions, invalid
    inputs, fault injection, and structural coverage appropriate to the assurance level?
- **Layer 4 decay hazards:**
  - *Hardcoding:* Platform `#ifdef` tangles, environment-specific constants, or hardcoded
    credentials/paths/IDs bypassing the configuration model.
  - *Dirty design:* God modules, copy-pasted variants drifting apart, or brittle local
    workarounds compensating for upstream contract defects.
  - *Dead configuration:* Unreferenced Kconfig/feature flags, stale build targets,
    obsolete test suites testing removed behavior, or disabled tests left behind.
  - *Architectural rot:* Unbounded growth of build combinations, untracked safety-relevant
    config defaults, or test suites coupled to private implementation trivia instead of
    contracts and safety invariants.
- **Exit gate:** Module responsibilities, configuration integrity, defensive design rules,
  and verification traceability gaps are settled. Layer 5 code inspection opens next.

---

## Layer 5: Implementation Code Details

**Objective.** Inspect concrete implementation and test source files against every
settled upper-layer decision, boundary contract, safety invariant, and decay criterion.

- **Permitted inputs:** Full source tree, headers, scripts, build/linker files, and test
  implementations.
- **Architecture and code-hygiene probes:**
  - Does the code actually uphold the design intent, dependency direction, and boundary
    contracts confirmed in Layers 1–4, or has it drifted?
  - Where are **hardcoded** values (magic numbers, paths, addresses, sizes, timeouts,
    target assumptions) that should come from contracts or configuration?
  - Where is **dirty code** (deep nesting, tangled control flow, duplicated logic, hidden
    side effects, swallowed errors, ad-hoc patches, inconsistent conventions)?
  - Where is **dead code** (unreachable branches, always-true/false guards, unused
    functions/variables/imports/flags, commented-out blocks, vestigial compatibility paths)?
  - Where is **architectural rot** visible in code (imports crossing forbidden layers,
    direct reaches into private state, duplicated invariants, doc/spec drift)?
- **Functional safety probes:**
  - *Data and arithmetic safety:* integer overflow/underflow, truncation, signed/unsigned
    mismatch, division by zero, floating-point determinism, uninitialized variables.
  - *Memory and resource safety:* out-of-bounds access, null/invalid pointer or reference
    dereference, use-after-free, lifetime/ownership leaks, unbounded dynamic allocation or
    recursion.
  - *Concurrency and timing safety:* race conditions, lock-order inversions, missing
    volatility/atomicity/barriers, blocking calls in critical/ISR paths, unbounded loops.
  - *Control-flow and error-path safety:* unchecked return values, missing `default`
    handling in state switches, partial failure leaving inconsistent state, assertions or
    diagnostics causing unintended side effects or stripped in release builds.
  - *Safety-mechanism fidelity:* does the code genuinely execute the detection, isolation,
    and safe-state transitions claimed in Layers 1–3, and do tests actually exercise them?
- **Reopening rule:** If Layer 5 reveals a defect caused by an upstream boundary or safety
  flaw, record the code evidence AND reopen the owning upper layer rather than treating it
  as a local code nitpick.
- **Exit gate:** All code-detail findings are confirmed, mapped to their owning layers,
  and consolidated into the final Architecture & Safety Review Ledger.

---

## Project Tailoring Guide

Use this table in Stage 0 to adapt the layer blueprint to the current repository without
dropping the design-first or functional-safety ordering:

| Project Type | Tailoring Guidance |
| --- | --- |
| OS kernel / RTOS / hypervisor / firmware | Keep all 5 layers; focus Layer 2 on hardware/MMU/MPU/privilege boundaries, Layer 3 on ISR/syscall/ABI contracts, and Layer 4 on Kconfig/devicetree/linker/toolchain config integrity. |
| Safety-critical embedded (ISO 26262 / IEC 61508) | Keep all 5 layers; bind Layer 1 to item definition/HARA/safety goals, Layer 2 to technical safety concept and FFI/FCR, Layer 3 to safety mechanisms and FTTI/diagnostics, Layer 4 to bidirectional traceability and MC/DC/fault-injection coverage, and explicitly separate review findings from formal certification claims. |
| Systems runtime / middleware / CLI / SDK | Keep all 5 layers or merge Layers 3–4 if the project has a small single-crate/package structure; focus on failure containment, resource limits, schema/API compatibility, and config safety. |
| Backend service / distributed application | Keep all 5 layers; map functional safety lenses to blast-radius containment, tenant/privilege isolation (FFI), idempotency and failure-mode state machines, backpressure/timeouts, feature-flag safety, and graceful degradation. |

---

## Architecture and Safety Review Ledger Template

Deliver this consolidated ledger after Layer 5 is confirmed:

```markdown
# Architecture & Safety Review Ledger

- **Project & Baseline**: <repo, branch, commit SHA>
- **Assurance Context**: <formal standard/route if applicable, or high-assurance engineering; note that this review is not formal certification>
- **Reviewed Layers**: Stage 0 + Layers 1–<N>

## 1. Settled Decisions by Layer

| Layer | Settled Design Intent | Accepted Boundary Trade-offs | Safety Invariants |
| --- | --- | --- | --- |
| Layer 1 | ... | ... | ... |
| Layer 2 | ... | ... | ... |
| Layer 3 | ... | ... | ... |
| Layer 4 | ... | ... | ... |

## 2. Design-to-Implementation Mismatches

- **[Mismatch ID]** (Owning Layer: L<N>, Evidence: `path:line`): <settled upper-layer decision vs. observed implementation behavior>

## 3. Prioritized Findings

| ID | Severity | Category | Owning Layer | Evidence | Risk & Recommended Fix |
| --- | --- | --- | --- | --- | --- |
| F1 | Critical/High/Medium/Low | Functional Safety / Architectural Rot / Hardcoding / Dirty Code / Dead Code | L1–L5 | `path:line` or doc ref | ... |

## 4. Open Safety & Verification Gaps

- <unverified assumption, missing owner, missing fault-injection or boundary test>

## 5. Top-Down Remediation Order

1. <Layer 1–2 architectural or safety-boundary fixes first>
2. <Layer 3–4 contract, state-machine, and config fixes>
3. <Layer 5 local code hygiene and dead-code cleanup>
```
