# Security Invariants

**Status:** Draft; candidate properties, not yet formally verified.

An invariant is a property that must remain true across every permitted state transition. Each property needs a precise state model, implementation mapping, adversarial tests, and evidence.

| ID | Invariant | Required property |
|---|---|---|
| NXS-INV-001 | No unauthorized transfer | Every transfer requires a valid authorization for the exact action. |
| NXS-INV-002 | Bounded spending | Spent plus reserved plus newly requested amount cannot exceed the applicable budget. |
| NXS-INV-003 | Bounded delegation | Child authority is a subset of parent authority. |
| NXS-INV-004 | No double settlement | One authorization can settle at most once. |
| NXS-INV-005 | Identity binding | Authorization is bound to the intended payer, payee, and account. |
| NXS-INV-006 | Revocation enforcement | A revoked grant cannot authorize a new settlement. |
| NXS-INV-007 | Key isolation | Agent-controlled execution cannot access unrestricted signing keys. |
| NXS-INV-008 | Deterministic authorization | The signer and settlement layer operate on the same canonical payload. |
| NXS-INV-009 | Atomic budget reservation | Concurrent requests cannot oversubscribe a budget. |
| NXS-INV-010 | Domain separation | Signatures cannot be replayed across chains, contracts, or protocol domains. |
| NXS-INV-011 | Expiry enforcement | Expired grants and authorizations cannot create new settlements. |
| NXS-INV-012 | Asset restriction | Only explicitly permitted assets may be used. |
| NXS-INV-013 | Recipient restriction | Only permitted recipients may receive funds. |
| NXS-INV-014 | Agent fund isolation | One agent cannot spend another agent's funds without explicit bounded authority. |
| NXS-INV-015 | Governance boundaries | Ordinary governance cannot weaken constitutional security invariants. |
| NXS-INV-016 | Fail closed | Missing, stale, malformed, or ambiguous authorization state cannot authorize a transfer. |
| NXS-INV-017 | Immutable settlement binding | Settlement is bound to the authorized amount, asset, recipient, and intent. |
| NXS-INV-018 | Audit integrity | Receipts and audit references cannot be silently rewritten. |
| NXS-INV-019 | Safe recovery | Recovery cannot grant broader authority than the explicitly defined recovery policy. |
| NXS-INV-020 | Protocol version binding | Authorization is bound to a supported protocol version. |

## Core formalization candidates

- Transfer implies valid authorization.
- Spent(grant) + Reserved(grant) + NewAmount is less than or equal to Budget(grant).
- Capabilities(child) is a subset of Capabilities(parent).
- SettlementCount(authorizationId) is less than or equal to one.
- Revoked(grantId) implies no new settlement may use grantId.
- Governance actions cannot disable or weaken constitutional invariants.

## Verification obligations

- Define state variables and transition relations.
- Model concurrency, retries, expiry, revocation, and partial failures.
- Use unit, property-based, invariant, and stateful fuzz tests.
- Use formal methods for critical state machines and cryptographic protocol claims where appropriate.
- Publish exact scope, assumptions, tool versions, commit identifiers, and limitations.

No invariant in this file is currently labeled Verified.
