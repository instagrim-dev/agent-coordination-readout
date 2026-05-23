# Stigmergic Delivery Read Model and Explicit Actuation Contract

Status: Draft v0.1

## 1. Purpose

This specification defines a read-first contract for stigmergic delivery:
agents and operators deposit bounded evidence, read pressure and continuity
state, and choose explicit commands when mutation is warranted.

The contract is designed for agent-native coordination without hidden
self-mutation. A conforming implementation can recommend an action, but reading
that recommendation MUST NOT execute it.

## 2. Terms

- **Signal**: a typed, mortal evidence deposit associated with a zone.
- **Zone**: a path-like or glob-like delivery area.
- **Pressure**: a read-only summary of current signal intensity and risk shape.
- **Trend**: a read-only short/medium window comparison for a zone.
- **Recommendation packet**: an evidence-bound next-step suggestion with an
  explicit command string.
- **Recommendation outcome**: derived audit metadata correlating a prior
  recommendation snapshot with later explicit command events.
- **Calibration**: empirical trust metadata over prior recommendation outcomes.
- **Causal thread**: a bounded packet joining related zones by shared evidence.
- **Actuation**: mutation through an explicit command or tool.

## 3. Non-Negotiable Invariants

1. Read surfaces MUST NOT mutate delivery state.
2. Recommendation packets MUST NOT authorize hidden mutation.
3. Every recommendation that suggests mutation MUST expose a separate
   `next_explicit_command` or equivalent machine-readable command hint.
4. Mutation commands MUST remain explicit and auditable.
5. Evidence references MUST be bounded references or summaries, not unbounded
   raw source payloads.
6. Causal threads MUST be derived read models. They MUST NOT create a new
   project-management authority layer.

## 4. Signal Zone Readout

A signal-zone readout SHOULD expose:

- `zone`
- `spec_zone_glob`
- `deposit_count`
- `session_count`
- `independent_lineages`
- `pressure`
- `trend`
- `recommendation`
- optional `recommendation_outcome`
- bounded `contributing_signals`
- truncation flags

### 4.1 Pressure States

The pressure state vocabulary is:

- `quiet`
- `active`
- `warming`
- `convergent`
- `saturated`
- `contested`
- `avoidable`
- `boundary_sensitive`

Implementations MAY add vendor-specific pressure states, but MUST preserve the
meaning of these values when emitted.

### 4.2 Trend States

The trend state vocabulary is:

- `current`
- `recent`
- `cooling`
- `surging`
- `stale`

Trend is advisory time context. It MUST NOT itself trigger mutation.

## 5. Recommendation Packet

A recommendation packet SHOULD include:

- `action`
- `confidence`
- optional `calibration`
- `reasons`
- `evidence`
- `blocking_evidence`
- `next_explicit_command`
- `mutation_boundary`

The `mutation_boundary` SHOULD state that the recommendation is read-only and
that mutation requires a separate explicit command.

Pending manifest recommendations SHOULD point first to a read-only review
surface. Accepting or dismissing a proposal MUST be a later explicit command.

## 6. Recommendation Outcome Ledger

Implementations MAY persist recommendation snapshots and explicit command
events to derive outcomes and calibration.

The ledger SHOULD distinguish:

- recommendation snapshots: emitted action, zone, confidence, evidence refs,
  pressure/trend state, emitted time
- command events: explicit command action, zone, manifest/rule/signal refs,
  actor kind, created time

Read surfaces MAY consume ledger state. Read surfaces MUST NOT append
snapshots merely because they were read.

Recommendation snapshot capture MUST be an explicit audit-write action. Normal
review or decision commands MAY record command events, but they MUST NOT append
recommendation snapshots as an implicit side effect. A conforming
implementation MAY expose an operator-controlled flag or command that records
the current recommendation snapshot before or beside a review/decision command.

## 7. Recommendation Outcome

Recommendation outcome SHOULD report:

- `snapshot_id`
- `snapshot_emitted_at_unix`
- `original_action`
- `original_pressure_state`
- `original_trend_state`
- `followed_command_action`
- `followed_at_unix`
- `command_followed`
- `pressure_outcome`
- `canary_outcome`

Pressure outcome values SHOULD include:

- `improved`
- `stayed_hot`
- `worsened`
- `stale`
- `unchanged`

## 8. Calibration

Calibration is read-only trust metadata. It SHOULD NOT suppress, execute, or
rewrite a recommendation.

Calibration SHOULD expose:

- `family_key`
- `window_seconds`
- `sample_count`
- `follow_rate`
- `improvement_rate`
- `stale_or_worsened_rate`
- `confidence_adjustment`
- `adjusted_confidence`
- `low_calibration`
- `flags`

Low sample size and weak outcomes SHOULD be visible as flags rather than
silently changing actuation behavior.

## 9. Causal Threads

A causal thread joins related zones through bounded evidence such as shared:

- session
- workflow
- workstream
- output reference
- step
- changed path
- manifest
- rule
- signal
- hierarchy proximity

A causal thread SHOULD expose:

- `id`
- `root_zone`
- `summary`
- `members`
- `relationship_kinds`
- `confidence`
- `evidence`
- `truncated`

### 9.1 Thread Summary

The summary SHOULD include:

- root zone
- related zones and count
- latest recommendation
- active command history
- open risks
- last touched paths
- session, workflow, workstream, and output refs
- freshness state
- newest evidence timestamp
- stale-thread flag
- orphan-thread flag
- truncation state
- mutation boundary

Stale and orphan flags are advisory continuity signals. They MUST NOT trigger
automatic mutation.

## 10. Actuation Boundary

The following actions are explicit actuation surfaces and MUST NOT occur as a
side effect of readout:

- accept
- dismiss
- promote
- pause
- retire
- prune
- kill
- reinforce

Implementations SHOULD record explicit command events for auditable mutation
surfaces when a recommendation ledger is enabled.

## 11. Conformance Levels

### Level 1: Read Model

The implementation exposes signal-zone pressure, trend, recommendation packets,
and bounded evidence references.

### Level 2: Outcome-Aware

The implementation persists recommendation snapshots and command events, then
exposes recommendation outcomes without writing from read paths.

### Level 3: Thread-Aware

The implementation exposes bounded causal threads and compact continuity
summaries across CLI, agent, or MCP-style read APIs.

### Level 4: Calibration-Aware

The implementation exposes empirical calibration metadata derived from recent
outcome ledger rows.

## 12. Non-Normative BMO Mapping

BMO's initial implementation maps this spec to:

- `bmo signal zones`
- `bmo stigmergy explain`
- `bmo stigmergy triage`
- agent tools `leave_signal`, `explain_stigmergy`, `stigmergy_triage`
- MCP signal-zone read tools
- explicit rules commands for review and lifecycle mutation
- explicit recommendation snapshot capture via `--record-recommendation`

### Operator cognition readout (schema v2)

BMO exposes a separate read-only operator cognition JSON contract (`schema_version: 2`)
summarizing recommendation follow-through from the outcome ledger. Normative JSON
Schema and a bounded example live in this repository:

- `schemas/operator-cognition.schema.json`
- `examples/operator-cognition-readout-v2.json`

BMO validates a manifest-backed reference corpus in
`../bmo/internal/stigmergyconformance/testdata/operator_cognition/` via
`ValidateOperatorCognitionPayload` when `task test:stigmergy-spec` runs. This
readout MUST NOT infer operator psychology from chat or grade operators.
