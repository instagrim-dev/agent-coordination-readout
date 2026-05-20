# Conformance

This directory defines the expected conformance shape for implementations of
the stigmergic delivery contract.

## Required Checks

1. Read surfaces do not mutate recommendation snapshots or command events.
2. Explicit review or decision commands can create bounded recommendation
   snapshots.
3. Explicit mutation commands create command events when the ledger is enabled.
4. Recommendation outcomes correlate snapshots with later matching command
   events.
5. Signal-zone readouts expose pressure, trend, recommendation packets, and
   bounded evidence refs.
6. Causal threads expose root, members, relationships, continuity summary, and
   truncation state.
7. CLI, agent, and MCP-style read APIs expose compatible JSON shapes for the
   same underlying read model.
8. Reference traces replay the lifecycle order from pressure deposit to
   recommendation, explicit command, outcome, calibration, and causal-thread
   handoff without embedding raw logs.
9. Runtime trace exports use the same JSONL envelope and replay checks as the
   reference corpus, while preserving read purity and redacting private local
   data.

## BMO Reference Checks

In the BMO repository, the current focused reference checks are:

```bash
task test:stigmergy-spec
```

That task validates the reference JSON fixtures against
`schemas/stigmergic-delivery.schema.json`, checks BMO-generated read payloads
against the same schema, proves read-purity for explain/triage/signal-zone
surfaces, validates `traces/` lifecycle fixtures, and verifies explicit
command-event audit rows for the mutation commands covered by the contract. It
also seeds a complete BMO runtime lifecycle and validates `bmo stigmergy trace
export` output against the trace schema, lifecycle replay invariants, privacy
rules, and read-purity expectations.
