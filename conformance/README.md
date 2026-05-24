# Conformance

This directory defines conformance expectations for implementations of the
Agent Coordination Readout specification.

## Required Checks

1. Read surfaces do not mutate recommendation snapshots or command events.
2. Recommendation snapshot capture is an explicit audit-write action, not an
   implicit side effect of normal review or decision commands.
3. Explicit mutation commands create command events when the ledger is enabled.
4. Recommendation outcomes correlate snapshots with later matching command
   events.
5. Signal-zone readouts expose pressure, trend, recommendation packets, and
   bounded evidence refs.
6. Causal threads expose root, members, relationships, continuity summary, and
   truncation state.
7. All read API surfaces (HTTP, agent tool, CLI, MCP) expose compatible JSON
   shapes for the same underlying read model.
8. Reference traces replay the lifecycle order from pressure deposit to
   recommendation, optional explicit command, outcome, calibration, and
   causal-thread handoff without embedding raw logs. A `command_recorded` event
   appears only when the terminal outcome indicates the recommendation was
   followed.
9. Runtime trace exports use the same JSONL envelope and replay checks as the
   reference corpus, while preserving read purity and redacting private data.

## Validating Conformance

A conforming implementation SHOULD:

1. Validate read-model JSON payloads against `schemas/stigmergic-delivery.schema.json`.
2. Validate operator cognition payloads against `schemas/operator-cognition.schema.json`.
3. Replay reference traces from `traces/` and verify terminal facts match `traces/scenarios.json`.
4. Prove read-purity: calling readout endpoints produces no state changes.

## Operator Cognition Readout

Schema and reference corpus:

- Schema: `schemas/operator-cognition.schema.json`
- Example: `examples/operator-cognition-readout-v2.json`

## Additive Compatibility

New optional top-level fields may be added without a schema version bump.
Removing pattern keys or changing `schema_version` requires an explicit
contract revision.
