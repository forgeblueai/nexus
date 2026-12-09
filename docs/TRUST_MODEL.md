# Trust Model

**Status:** Draft

## Core assumption

No AI model, agent, prompt, runtime, tool response, or external data source is inherently trustworthy. The system must constrain actions even when an agent is malicious, compromised, or confidently wrong.

## Principals and components

| Component | Trust posture | Required treatment |
|---|---|---|
| AI model | Untrusted | Output is intent only. |
| Operational agent | Untrusted | Must hold bounded capabilities, never unrestricted authority. |
| Agent runtime | Untrusted / compromiseable | Isolate from signing keys and privileged infrastructure. |
| External data and oracles | Untrusted inputs | Validate, bound, cross-check, and record provenance. |
| Policy evaluator | Trusted only within a defined scope | Version, test, monitor, and fail closed. |
| Secure signer | High-assurance component | Accept only canonical, independently validated authorization payloads. |
| Smart account and settlement contracts | Critical enforcement components | Verify invariants on-chain and undergo rigorous review. |
| Validators and sequencer | Explicit infrastructure assumptions | Analyze censorship, reordering, downtime, and equivocation risks. |
| Governance agents | Constrained principals | Cannot unilaterally weaken constitutional security invariants. |

## Authority separation

The agent proposes an action. A policy authority determines whether the action is permitted. A secure signer signs only an approved canonical payload. The settlement contract independently checks the authorization and enforceable constraints.

No single natural-language response or agent message can bypass these boundaries.

## Delegation

Delegated capabilities must be a subset of the delegator's capabilities:

Authority(child) is a subset of Authority(parent).

A grant should bind at least:
- Principal and delegate identities.
- Permitted action scope.
- Asset and recipient constraints.
- Amount and cumulative budget limits.
- Validity window.
- Parent grant reference.
- Revocation reference and protocol version.

## Trust assumptions to validate

- Cryptographic primitives and implementations are sound for the selected security level.
- Signing keys remain isolated from agent-controlled execution.
- Contract code and upgrade controls preserve the required invariants.
- Chain consensus and finality assumptions are documented.
- External infrastructure does not silently become an authority bypass.
- Recovery mechanisms do not introduce a more powerful hidden authority.

## What this model does not prove

- That two agent identities represent independent operators.
- That an off-chain service was performed honestly.
- That a policy engine is bug-free.
- That a chain, bridge, oracle, or signer cannot fail.
- That AI governance is resistant to capture without a concrete Sybil and collusion model.

Every trust assumption must map to a threat, a control, a test, and a residual-risk statement.
