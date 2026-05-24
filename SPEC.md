# Agent Coordination Readout Specification

**Version:** 0.1.0  
**Status:** Normative  
**Depends on:** [Agent Coordination Substrate](https://github.com/instagrim-dev/agent-coordination-substrate) (advisory Level 1 minimum)

This document specifies the behavioral contract for read-model surfaces and explicit actuation over the Agent Coordination Substrate. A conforming implementation exposes pressure, recommendations, outcomes, calibration, and causal threads — without hidden mutation, without implicit execution, and with bounded evidence payloads.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

---

## 1. Non-Negotiable Invariants

1. Read surfaces MUST NOT mutate delivery state.
2. Recommendation packets MUST NOT authorize hidden mutation.
3. Every recommendation that suggests mutation MUST expose a separate `next_explicit_command` or equivalent machine-readable command hint.
4. Mutation commands MUST remain explicit and auditable.
5. Evidence references MUST be bounded references or summaries, not unbounded raw source payloads.
6. Causal threads MUST be derived read models. They MUST NOT create a new project-management authority layer.

---

## 2. Signal Zone Readout

A signal-zone readout provides the primary observation surface over substrate state.

### 2.1 Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `zone` | string | Zone being observed |
| `pressure` | object | Current pressure state (§2.2) |
| `trend` | object | Temporal trend (§2.3) |

### 2.2 Recommended Fields

| Field | Type | Description |
|-------|------|-------------|
| `spec_zone_glob` | string | Glob pattern that matched this zone |
| `deposit_count` | integer | Active (non-expired) signal count |
| `session_count` | integer | Distinct sessions that deposited |
| `independent_lineages` | integer | Distinct actors that deposited independently |
| `recommendation` | object | Recommendation packet (§3) |
| `recommendation_outcome` | object | Most recent outcome (§5) |
| `contributing_signals` | array | Bounded list of active signals |
| `evidence_truncated` | boolean | Whether the signal list was capped |

### 2.3 Pressure States

| State | Meaning |
|-------|---------|
| `quiet` | No significant signal activity |
| `active` | Signals present, below concern thresholds |
| `warming` | Accumulating toward a threshold |
| `convergent` | Multiple independent actors depositing same classification |
| `saturated` | Threshold reached — induction candidate |
| `contested` | Conflicting signals from different actors |
| `avoidable` | Active avoidance signals (negative coordination) |
| `boundary_sensitive` | Near a governance boundary, elevated attention warranted |

Implementations MUST preserve the meaning of these values when emitting them. Implementations MAY add additional states prefixed with `x_` (extension states).

### 2.4 Trend States

| State | Meaning |
|-------|---------|
| `current` | Activity within the short window |
| `recent` | Activity within the medium window but not the short window |
| `cooling` | Activity declining from prior peak |
| `surging` | Activity increasing rapidly |
| `stale` | No recent activity; signals aging toward expiry |

Trend states MUST NOT trigger mutation. Trend is advisory temporal context only.

A trend object SHOULD include:

| Field | Type | Description |
|-------|------|-------------|
| `state` | string | One of the trend states above |
| `current_deposit_count` | integer | Deposits in the short window |
| `recent_deposit_count` | integer | Deposits in the medium window |
| `short_window_seconds` | integer | Short window duration |
| `medium_window_seconds` | integer | Medium window duration |
| `newest_signal_created_at_unix` | integer | Most recent deposit time |
| `oldest_signal_created_at_unix` | integer | Oldest active deposit time |

---

## 3. Recommendation Packet

A recommendation packet is an evidence-bound next-step suggestion with an explicit command hint.

### 3.1 Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `action` | string | Recommended action identifier |
| `confidence` | number | Confidence score (0.0–1.0) |
| `reasons` | array[string] | Human-readable rationale |
| `evidence` | array | Bounded evidence references |
| `next_explicit_command` | string | Machine-readable command to execute this recommendation |
| `mutation_boundary` | string | Statement that this recommendation is read-only |

### 3.2 Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `calibration` | object | Empirical trust metadata (§6) |
| `blocking_evidence` | array | Evidence that contradicts or complicates the recommendation |
| `alternative_actions` | array | Other candidate actions considered |

### 3.3 Mutation Boundary

The `mutation_boundary` field MUST state that the recommendation is read-only and that mutation requires executing `next_explicit_command` as a separate action. Implementations MUST NOT execute the recommended command as a side effect of reading the recommendation.

Pending manifest recommendations SHOULD point first to a read-only review surface. Accepting or dismissing a proposal MUST be a later explicit command.

---

## 4. Recommendation Outcome Ledger

The outcome ledger correlates prior recommendations with later explicit commands to derive empirical performance data.

### 4.1 Ledger Components

| Component | Description |
|-----------|-------------|
| Recommendation snapshot | Captured state of a recommendation at emission time |
| Command event | Record of an explicit actuation command |

### 4.2 Snapshot Fields

| Field | Type | Description |
|-------|------|-------------|
| `snapshot_id` | string | Unique identifier |
| `zone` | string | Zone the recommendation targeted |
| `action` | string | Recommended action |
| `confidence` | number | Confidence at emission time |
| `pressure_state` | string | Pressure state at emission time |
| `trend_state` | string | Trend state at emission time |
| `evidence_refs` | array | Bounded evidence references |
| `emitted_at_unix` | integer | When the snapshot was captured |

### 4.3 Command Event Fields

| Field | Type | Description |
|-------|------|-------------|
| `event_id` | string | Unique identifier |
| `zone` | string | Zone the command targeted |
| `action` | string | Executed command action |
| `actor_kind` | string | Who executed (`agent`, `operator`, `system`) |
| `manifest_ref` | string | Related manifest ID (if applicable) |
| `signal_refs` | array | Related signal IDs |
| `created_at_unix` | integer | When the command was executed |

### 4.4 Ledger Invariants

- Read surfaces MUST NOT append snapshots merely because they were read.
- Recommendation snapshot capture MUST be an explicit audit-write action.
- Normal review or decision commands MAY record command events, but MUST NOT append recommendation snapshots as an implicit side effect.
- A conforming implementation MAY expose an operator-controlled flag that records the current recommendation snapshot before or beside a review command.

---

## 5. Recommendation Outcome

An outcome correlates a prior recommendation snapshot with subsequent command events.

### 5.1 Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `snapshot_id` | string | The recommendation snapshot being evaluated |
| `snapshot_emitted_at_unix` | integer | When the snapshot was captured |
| `original_action` | string | What was recommended |
| `original_pressure_state` | string | Pressure when recommended |
| `original_trend_state` | string | Trend when recommended |
| `command_followed` | boolean | Whether a matching command was executed |

### 5.2 Conditional Fields (when command_followed is true)

| Field | Type | Description |
|-------|------|-------------|
| `followed_command_action` | string | The command that was executed |
| `followed_at_unix` | integer | When it was executed |
| `pressure_outcome` | string | What happened to pressure after the command |
| `canary_outcome` | string | Result of any observation period |

### 5.3 Pressure Outcome Values

| Value | Meaning |
|-------|---------|
| `improved` | Pressure decreased after the command |
| `stayed_hot` | Pressure remained elevated |
| `worsened` | Pressure increased after the command |
| `stale` | Insufficient data to determine outcome |
| `unchanged` | No measurable pressure change |

---

## 6. Calibration

Calibration is empirical trust metadata derived from outcome history. It informs confidence without suppressing, executing, or rewriting recommendations.

### 6.1 Fields

| Field | Type | Description |
|-------|------|-------------|
| `family_key` | string | Grouping key for related recommendations |
| `window_seconds` | integer | Evaluation window |
| `sample_count` | integer | Number of outcomes in the window |
| `follow_rate` | number | Fraction of recommendations that were followed |
| `improvement_rate` | number | Fraction of followed recommendations that improved pressure |
| `stale_or_worsened_rate` | number | Fraction with stale or worsened outcomes |
| `confidence_adjustment` | number | Suggested adjustment to raw confidence |
| `adjusted_confidence` | number | Confidence after applying adjustment |
| `low_calibration` | boolean | Whether sample size is too small for reliable adjustment |
| `flags` | array[string] | Advisory flags (e.g., `low_sample_size`, `high_worsened_rate`) |

### 6.2 Calibration Invariants

- Calibration MUST NOT suppress recommendations.
- Calibration MUST NOT automatically execute commands.
- Low sample size and weak outcomes MUST be visible as flags, never silently change actuation behavior.
- Calibration metadata MUST be read-only. It is derived from the outcome ledger, not independently configurable.

---

## 7. Causal Threads

A causal thread joins related zones through bounded shared evidence.

### 7.1 Relationship Kinds

Zones may be connected through shared:

- Session
- Workflow
- Workstream
- Output reference
- Step
- Changed path
- Manifest
- Rule
- Signal
- Hierarchy proximity

### 7.2 Thread Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Thread identifier |
| `root_zone` | string | Primary zone |
| `summary` | object | Thread summary (§7.3) |
| `members` | array | Member zones |
| `relationship_kinds` | array[string] | Evidence types connecting members |
| `confidence` | number | Thread derivation confidence (0.0–1.0) |
| `evidence` | array | Bounded shared evidence |
| `truncated` | boolean | Whether evidence was capped |

### 7.3 Thread Summary

| Field | Type | Description |
|-------|------|-------------|
| `related_zone_count` | integer | Number of connected zones |
| `latest_recommendation` | object | Most recent recommendation in thread |
| `active_command_history` | array | Recent explicit commands |
| `open_risks` | array | Unresolved pressure or contested state |
| `last_touched_paths` | array | Filesystem paths referenced by evidence |
| `freshness_state` | string | `fresh`, `aging`, `stale` |
| `newest_evidence_at_unix` | integer | Most recent evidence timestamp |
| `stale_thread` | boolean | Advisory continuity flag |
| `orphan_thread` | boolean | Command evidence without pressure improvement |
| `mutation_boundary` | string | Statement that thread is read-only |

### 7.4 Thread Invariants

- Causal threads are derived read models. They MUST NOT trigger automatic mutation.
- Stale and orphan flags are advisory continuity signals. They MUST NOT trigger automatic action.
- Thread membership MUST be bounded. Implementations MUST indicate truncation.

---

## 8. Operator Cognition Readout

The operator cognition readout is a read-only JSON surface summarizing recommendation follow-through from the outcome ledger.

### 8.1 Contract

- The readout MUST derive exclusively from the outcome ledger (§4).
- The readout MUST NOT infer operator psychology from conversational content.
- The readout MUST NOT grade operators.
- The readout schema is defined in `schemas/operator-cognition.schema.json`.

### 8.2 Content

The readout summarizes: pattern-level follow rates, outcome distributions, calibration health, and advisory flags — scoped to a time window and optionally filtered by zone or action family.

---

## 9. Actuation Boundary

The following actions are explicit actuation surfaces and MUST NOT occur as a side effect of readout:

| Action | Description |
|--------|-------------|
| `accept` | Promote a pending proposal |
| `dismiss` | Reject a pending proposal |
| `promote` | Advance a proposal's lifecycle state |
| `pause` | Suspend active processing |
| `retire` | Decommission an active item |
| `prune` | Remove expired or abandoned items |
| `kill` | Immediately expire a signal |
| `reinforce` | Extend a signal's TTL |

Implementations SHOULD record explicit command events for all auditable actuation when the outcome ledger is enabled.

---

## 10. Read Surface Requirements

### 10.1 Mandatory Surfaces

A conforming implementation MUST provide at least ONE of:

- HTTP REST API
- Agent tool (callable within an agent loop)
- CLI command

### 10.2 Surface Parity

All surfaces MUST expose the same read model. A pressure readout via HTTP MUST return the same state as a pressure readout via agent tool or CLI. Parity applies to:

- Zone pressure and trend
- Recommendation packets
- Outcome data
- Causal thread membership

### 10.3 Readout Invariants

- Read operations MUST NOT mutate state
- Read operations MUST NOT trigger actuation as a side effect
- Read operations MUST include actor identity for all signals returned
- Read operations MUST indicate when output is truncated

---

## 11. Conformance Levels

### Level 1: Read Model

The implementation exposes signal-zone pressure, trend, recommendation packets, and bounded evidence references.

**Requirements:**
- Signal-zone readout with pressure and trend states (§2)
- Recommendation packets with mutation boundary (§3)
- Bounded evidence references
- Read-purity (no mutation from read paths)

### Level 2: Outcome-Aware

The implementation persists recommendation snapshots and command events, then exposes recommendation outcomes without writing from read paths.

**Additional requirements beyond Level 1:**
- Recommendation snapshot capture (§4)
- Command event recording (§4.3)
- Outcome correlation (§5)
- Read surfaces MUST NOT append to the outcome ledger

### Level 3: Thread-Aware

The implementation exposes bounded causal threads connecting related zones.

**Additional requirements beyond Level 2:**
- Causal thread derivation from shared evidence (§7)
- Thread summary with freshness, stale/orphan flags (§7.3)
- Thread membership tracking across zones
- Truncation indicators

### Level 4: Calibration-Aware

The implementation exposes empirical calibration metadata derived from outcome history.

**Additional requirements beyond Level 2:**
- Calibration computation from outcome ledger (§6)
- Visibility of low-sample and weak-outcome flags
- Confidence adjustment as metadata only (never auto-applied to actuation)

---

## 12. Non-Goals

This specification does NOT:

- Define signal deposit, reinforcement, or kill behavior (see the [advisory spec](https://github.com/instagrim-dev/agent-coordination-substrate/blob/main/advisory/SPEC.md))
- Define claim acquisition or enforcement (see the [enforcement spec](https://github.com/instagrim-dev/agent-coordination-substrate/blob/main/enforcement/SPEC.md))
- Define saturation detection or manifest generation (see the [induction spec](https://github.com/instagrim-dev/agent-coordination-substrate/blob/main/induction/SPEC.md))
- Provide direct agent-to-agent messaging
- Schedule, assign, or route work
- Replace persistence layers

---

## Appendix A: Naming Conventions

| Normative term | NOT used in this spec |
|----------------|----------------------|
| readout | sniff, observe |
| recommendation | suggestion, hint |
| outcome | result, feedback |
| calibration | scoring, grading |
| causal thread | trail, chain |
| actuation | mutation, side effect |
| pressure | intensity, heat |

Biology-metaphor terms are acknowledged in intellectual lineage documentation but MUST NOT appear in normative specification text.
