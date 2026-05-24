# Reference Trace Corpus

Replayable, redacted reference traces for the Agent Coordination Readout
specification.

Each `*.jsonl` file is an ordered scenario history. Every line is a standalone
JSON object with a `trace_event` field and validates against
`schemas/stigmergic-delivery.schema.json`.

Traces are contract fixtures. They contain bounded IDs, zones, states,
counters, command actions, and path hints only. Raw prompts, message bodies,
workflow outputs, secrets, and absolute local paths are out of scope.

Runtime trace exports from a conforming implementation use the same JSONL
envelope: a redacted contract story from current state, not a database dump.
`command_recorded` appears only when the outcome indicates a recommendation was
followed.

## Scenarios

- `followed-recommendation.jsonl` — Pressure deposited, recommendation
  reviewed, explicit command executed, outcome improves, calibration healthy,
  handoff packet records command history.
- `ignored-recommendation.jsonl` — Recommendation emitted, no matching command
  follows.
- `stale-pressure.jsonl` — Pressure cools into stale state; handoff packet
  indicates stale thread.
- `orphan-thread.jsonl` — Command evidence exists without pressure improvement;
  orphan-thread handoff.
- `low-calibration.jsonl` — Thin historical samples mark calibration as weak.
- `contested-pressure.jsonl` — Conflicting evidence produces contested pressure
  and blocking evidence.

`scenarios.json` lists the expected terminal facts used by conformance tests.
