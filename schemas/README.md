# Schemas

JSON Schema definitions (Draft 2020-12) for the Agent Coordination Readout
specification.

| Schema | Description |
|--------|-------------|
| `stigmergic-delivery.schema.json` | Wire/read model for zone readouts, recommendation packets, outcomes, and causal threads |
| `operator-cognition.schema.json` | Operator cognition readout surface (schema v2) |

Schemas describe the shared JSON shape without encoding implementation-specific
limits. Implementations MAY extend with additional fields; extensions SHOULD use
an `x_` prefix to avoid collision with future spec versions.
