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

## BMO Reference Checks

In the BMO repository, the current focused reference checks are:

```bash
go test ./internal/app ./internal/cmd ./internal/agent/tools ./internal/mcp/tools ./internal/signalfabric -run 'Recommendation|CausalThread|Stigmergy|SignalZones|LeaveSignal|Explain|RulesAccept|RulesDismiss|RulesPrune|RulesLifecycle' -count=1
```

These are implementation checks, not the final portable conformance suite.

