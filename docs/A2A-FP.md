# Nexus Agent-to-Agent Financial Protocol (A2A-FP)

**Specification version:** 0.1.0-draft  
**Status:** Draft; not an interoperable or production-ready standard.

## Purpose

A2A-FP describes a constrained workflow for one autonomous agent to pay another agent for an agreed service or deliverable.

The protocol separates service negotiation from financial authorization and settlement. An agent's request is never sufficient authority to move funds.

## Actors

- Payer Agent
- Payee Agent
- Identity Registry
- Policy Authority
- Budget Authority
- Secure Signer
- Settlement Contract
- Escrow Contract, when required
- Validator Agents or evidence evaluators
- Governance Agents

## High-level flow

1. Agent discovery.
2. Service and price negotiation.
3. Payment intent creation.
4. Identity and capability verification.
5. Policy evaluation.
6. Atomic budget reservation.
7. Canonical authorization and isolated signing.
8. On-chain authorization verification.
9. Escrow or settlement.
10. Service delivery.
11. Evidence submission and evaluation, where required.
12. Release, refund, or dispute transition.
13. Receipt creation and audit recording.

## Authorization binding

A canonical authorization should bind, at minimum:

- Intent identifier.
- Payer and payee identities.
- Chain identifier.
- Asset identifier.
- Amount and exact recipient.
- Service commitment or service hash.
- Grant identifier.
- Nonce and deadline.
- Settlement mode.
- Evidence policy reference.
- Protocol version.
- Verifying contract/domain.

The final schema and canonical encoding remain open design work.

## Budget lifecycle

A reservation follows a state machine:

AVAILABLE → RESERVED → SETTLED

or

AVAILABLE → RESERVED → RELEASED / EXPIRED

An unresolved or unknown reservation must not be treated as available budget. Retries must be idempotent and bound to the original intent and authorization.

## Evidence and settlement

On-chain settlement proves that a transaction met the contract's checks and was recorded according to the chain's rules. It does not, by itself, prove that an off-chain service was correct, complete, safe, or valuable.

Evidence requirements must be explicit, bounded, and suitable for the service type. Disputes require defined outcomes, time limits, and authority boundaries.

## Security requirements

- Replay-resistant nonces and expiry.
- Cryptographic domain separation.
- Exact binding of payer, payee, asset, amount, and recipient.
- Atomic budget reservation.
- One-time authorization consumption.
- Bounded grant authority and revocation semantics.
- Explicit failure and retry behavior.
- Version binding and upgrade compatibility rules.

## Open questions

- Identity and agent-account binding.
- Evidence formats and validator independence.
- Escrow and dispute-resolution semantics.
- Cancellation and in-flight revocation behavior.
- Cross-chain scope, if any.
- Fee allocation and economic incentives.
- Privacy-preserving receipts.
- Interoperability with existing agent identity and payment standards.

## Standards alignment

Nexus will evaluate existing standards and protocols rather than assume it should replace them. Relevant areas include agent identity and reputation, HTTP-native payment flows, payment mandates, smart accounts, typed-data signatures, and cross-agent messaging. Any adoption must be documented through an Architecture Decision Record and a compatibility analysis.
