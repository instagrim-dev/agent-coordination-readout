# Agent Instructions

This repository owns the Agent Coordination Readout specification — the
read-model and explicit-actuation contract over the Agent Coordination
Substrate.

## Scope

- Specify observable contracts, JSON shapes, invariants, and conformance
  expectations for coordination readout surfaces.
- Prefer normative current behavior over roadmap language.
- Keep implementation notes clearly marked as non-normative.
- Do not move product code into this repository.

## Upstream

The normative substrate behavior is defined in:

- [agent-coordination-substrate](https://github.com/instagrim-dev/agent-coordination-substrate)

When updating the spec, verify against the substrate specification and
at least one conforming implementation before changing normative language.

## Style

- Authoritative specification prose only. No narration about the
  document's creation, derivation, or editing process.
- RFC 2119 keywords for normative requirements.
- Engineering-native vocabulary (see Appendix A in SPEC.md).
