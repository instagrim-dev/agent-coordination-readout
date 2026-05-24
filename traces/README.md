# Reference Trace Corpus

This directory contains replayable, redacted reference traces for the
stigmergic delivery contract.

Each `*.jsonl` file is an ordered scenario history. Every line is a standalone
JSON object with a `trace_event` field and validates against
`schemas/stigmergic-delivery.schema.json`.

The traces are contract fixtures, not raw BMO logs. They contain bounded IDs,
zones, states, counters, command actions, and path hints only. Raw prompts,
message bodies, workflow outputs, secrets, and absolute local paths are out of
scope for this corpus.

BMO runtime trace export uses the same JSONL envelope. A live export is expected
to be a redacted contract story from current BMO state, not a database dump:
pressure, recommendation, optional explicit command, outcome, calibration, and
the next-agent packet. `command_recorded` appears only when the outcome says a
recommendation was followed.

## Scenarios

- `followed-recommendation.jsonl`: pressure is deposited, an investigate
  recommendation is reviewed, outcome improves, calibration stays healthy, and
  the handoff packet records command history.
- `ignored-recommendation.jsonl`: a recommendation is emitted but no matching
  command follows.
- `stale-pressure.jsonl`: pressure cools into stale state and the handoff packet
  tells the next agent that the thread is stale.
- `orphan-thread.jsonl`: command evidence exists without pressure improvement,
  producing an orphan-thread handoff.
- `low-calibration.jsonl`: thin historical samples mark calibration as weak.
- `contested-pressure.jsonl`: conflicting evidence produces contested pressure
  and blocking evidence.

`scenarios.json` lists the expected terminal facts used by conformance tests.
