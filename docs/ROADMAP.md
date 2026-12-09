# Roadmap and Readiness Gates

**Status:** Draft

The roadmap is gate-driven. Calendar dates do not substitute for evidence.

## Phase 0 — Specification baseline

Deliver:
- Product scope and non-goals.
- Architecture and trust model.
- Threat model.
- Security invariants.
- A2A-FP state machine and authorization schema.
- Capital and governance constraints.
- Open questions and decision records.

Exit condition: specifications are internally consistent, reviewed, versioned, and have explicit assumptions and unresolved issues.

## Phase 1 — Local Security Core

Candidate components:
- Identity and account binding.
- Capability grants and revocation.
- Policy evaluator.
- Atomic budget manager.
- Secure signing boundary.
- Smart-account enforcement.

Exit condition: local implementation passes defined tests and demonstrates invariant preservation for the scoped model.

## Phase 2 — A2A Financial Protocol

Candidate components:
- Intent and negotiation data model.
- Authorization and nonce management.
- Reservation lifecycle.
- Escrow and settlement.
- Evidence and receipts.
- Dispute and cancellation semantics.

Exit condition: protocol state transitions are tested under retries, concurrency, expiry, revocation, and partial failures.

## Phase 3 — Adversarial simulation

Test compromised agents, prompt injection, replay, double spending, concurrent requests, malicious counterparties, governance manipulation, validator faults, and infrastructure outages.

Exit condition: documented test coverage, reproducible results, and resolved critical findings.

## Phase 4 — Formal analysis and independent review

Use appropriate formal models, smart-contract analysis, fuzzing, dependency review, and independent security assessment.

Exit condition: scoped reports, explicit residual risks, and remediation evidence.

## Phase 5 — Controlled public test environment

Only after prior gates. Use non-production assets and explicit limits. Publish operational assumptions, monitoring, incident response, and test environment limitations.

## Phase 6 — Production-readiness decision

Requires security, economic, operational, legal, governance, and recovery reviews. A production decision must be explicit and separate from any testnet release.

## Readiness dimensions

- Documentation readiness.
- Security design readiness.
- Implementation readiness.
- Verification readiness.
- Economic readiness.
- Operational readiness.
- Legal and governance readiness.

Passing one dimension does not imply passing the others.
