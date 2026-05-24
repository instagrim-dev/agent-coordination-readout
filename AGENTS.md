# Agent Instructions

This repository owns the BMO Stigmergic Delivery specification. Keep it
independent from the BMO implementation repository.

## Scope

- Specify observable contracts, JSON shapes, invariants, and conformance
  expectations for stigmergic delivery.
- Prefer normative current behavior over roadmap language.
- Keep implementation notes clearly marked as non-normative.
- Do not move BMO product code into this repository.

## Source Alignment

The initial source of truth is the local BMO implementation and docs under:

- `../bmo/internal/signalfabric/`
- `../bmo/internal/app/stigmergy_*.go`
- `../bmo/internal/app/recommendation_outcome_ledger.go`
- `../bmo/docs/topics/organism/stigmergic-delivery.md`
- `../bmo/docs/topics/organism/signal-fabric.md`

When updating the spec, verify behavior against source code or tests before
changing normative language.

