# Threat Model

**Status:** Draft  
**Method:** Assets, actors, trust boundaries, attack classes, controls, residual risk.

## Protected assets

- User- or agent-controlled funds.
- Delegated grants and capability state.
- Signing authority and cryptographic keys.
- Budget and reservation state.
- Agent identities and protocol credentials.
- Governance configuration and treasury allocations.
- Settlement records, service evidence, and audit history.
- Availability and integrity of the protocol.

## Adversary classes

- Malicious or compromised agent.
- Prompt-injection attacker influencing agent context.
- Compromised agent runtime or host.
- Malicious payer, payee, validator, oracle, or service provider.
- Governance coalition or Sybil identity operator.
- Smart-contract attacker.
- Infrastructure or supply-chain compromise.
- External attacker exploiting operational misconfiguration.

## Threat categories

| Threat | Primary security objective |
|---|---|
| Prompt injection and instruction hijacking | Treat content as data; preserve tool and policy boundaries. |
| Agent compromise | Limit blast radius through capability and budget constraints. |
| Key theft or signer compromise | Isolate keys and require independently validated payloads. |
| Signature replay or cross-domain reuse | Bind signatures to chain, contract, protocol version, nonce, and expiry. |
| Delegation escalation | Enforce subset delegation and bounded grant depth/scope. |
| Concurrent spending | Atomically reserve budget and prevent oversubscription. |
| Double settlement | Enforce one-time authorization consumption. |
| Identity spoofing or Sybil behavior | Separate identity, eligibility, stake, and reputation assumptions. |
| Oracle manipulation | Bound oracle authority and define fallback/expiry behavior. |
| Contract exploit | Use secure development, invariant testing, independent review, and constrained upgrades. |
| Sequencer, validator, or RPC failure | Define finality, availability, censorship, and recovery assumptions. |
| Governance capture | Protect constitutional invariants from ordinary governance changes. |
| Denial of service | Bound resource consumption and define graceful degradation. |
| Supply-chain compromise | Pin and verify dependencies, builds, and release provenance. |
| Correlated AI failure | Avoid relying on model diversity or consensus as the only control. |

## Security approach

1. Define the asset and trust boundary.
2. State the adversary capability.
3. Identify the invariant at risk.
4. Specify preventive and detective controls.
5. Define adversarial tests and expected failure behavior.
6. Record residual risk and evidence.

## Out of scope for this draft

This document is not a complete STRIDE/LINDDUN analysis, formal attack tree, quantitative risk assessment, or independent audit. Those are required before a production-readiness claim.

## Residual risk

A control can reduce risk without eliminating it. In particular, off-chain service quality, identity independence, validator collusion, chain-level censorship, and governance capture require explicit assumptions and cannot be solved by smart contracts alone.
