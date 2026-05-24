# BMO Stigmergic Delivery Specification

This repository owns a standalone specification for BMO's stigmergic delivery
read model and explicit actuation contract.

The spec describes how agents and operators exchange bounded delivery evidence
through typed signals, pressure readouts, recommendation packets, outcome
calibration, and cross-zone causal threads.

## Status

Draft v0.1.

This is a BMO-derived specification. It is intended to become independently
reviewable while staying aligned with the live BMO implementation.

## Core Documents

- [SPEC.md](SPEC.md) - normative behavioral contract.
- [schemas/stigmergic-delivery.schema.json](schemas/stigmergic-delivery.schema.json) - draft JSON schema for wire/read models.
- [schemas/operator-cognition.schema.json](schemas/operator-cognition.schema.json) - draft JSON schema for operator cognition readout v2.
- [examples/](examples/) - concrete JSON examples.
- [traces/](traces/) - replayable reference trace corpus.
- [conformance/README.md](conformance/README.md) - conformance test expectations.

## Design Boundary

Stigmergic delivery is read-first. Read surfaces can expose pressure, trend,
recommendations, outcomes, calibration, and causal threads. Mutation remains
separate and explicit: accept, dismiss, promote, pause, retire, kill, and
reinforce are commands, not side effects of reading.

## Upstream Implementation Anchors

The initial draft is grounded in the local BMO source tree:

- `../bmo/internal/signalfabric/types.go`
- `../bmo/internal/app/stigmergy_recommendation.go`
- `../bmo/internal/app/stigmergy_threads.go`
- `../bmo/internal/app/stigmergy_trace_export.go`
- `../bmo/internal/app/recommendation_outcome_ledger.go`
- `../bmo/internal/stigmergyconformance/`
- `../bmo/docs/topics/organism/stigmergic-delivery.md`
- `../bmo/docs/topics/organism/signal-fabric.md`
