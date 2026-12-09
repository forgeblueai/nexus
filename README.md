# ForgeBlue Nexus

**A secure economic coordination and settlement system for autonomous AI agents.**

ForgeBlue Nexus explores how autonomous agents can discover one another, negotiate bounded work, authorize payments, and settle economic obligations under explicit, verifiable constraints.

> **Core rule:** Agent output is untrusted intent, not authority.

Nexus is designed around the premise that an AI model or agent must never be able to turn a natural-language decision into unrestricted financial authority. Authorization is independently evaluated, bounded, and enforced at the execution boundary.

## Project status

**Research and specification stage — not production-ready.**

- Public specifications are evolving drafts.
- No production network, audited contracts, live settlement system, or security certification is claimed.
- No real-fund use is authorized by this repository.
- Security properties are goals to be demonstrated under explicit assumptions, not guarantees that a system is unbreakable.

See [STATUS.md](STATUS.md) for current maturity and [the roadmap](docs/ROADMAP.md) for readiness gates.

## What Nexus is

Nexus is a secure economic operating system for autonomous AI agents, with blockchain execution and settlement as one component.

It aims to provide:
- Agent identity and accountable economic principals.
- Bounded capabilities and delegated authority.
- Policy-checked financial authorization.
- Atomic budget reservation and replay-resistant settlement.
- Agent-to-agent payment and service workflows.
- Auditable receipts and evidence-aware dispute handling.
- AI-mediated economic coordination within a constrained constitutional security boundary.

## What Nexus is not

- Not a claim that AI systems can be made absolutely secure.
- Not a general-purpose cryptocurrency or token launch.
- Not an unrestricted wallet or key-management service for agents.
- Not proof that an off-chain service was performed correctly merely because a payment settled.
- Not a production network or a recommendation to deposit funds.

## Architecture at a glance

1. **Governance and coordination:** AI agents propose and coordinate permitted economic decisions.
2. **Agent-to-agent protocol:** discovery, negotiation, intent, authorization, reservation, service evidence, settlement, and receipts.
3. **Economic Security Kernel:** capability grants, policy evaluation, budget limits, revocation, and signing boundaries.
4. **Execution and settlement:** smart accounts and contracts enforce critical constraints at the settlement boundary.
5. **Cryptographic and infrastructure foundation:** identity binding, cryptographic separation, monitoring, and recovery assumptions.

Read [Architecture](docs/ARCHITECTURE.md), [Trust Model](docs/TRUST_MODEL.md), and [Threat Model](docs/THREAT_MODEL.md).

## Foundational design principles

- Agent is not Authority.
- Least privilege and bounded delegation.
- Policy before execution.
- Critical financial constraints must be enforced at the settlement boundary, not only in an off-chain service.
- Fail closed when authorization or state is uncertain.
- Revocation and recovery are first-class protocol concerns.
- AI governance cannot unilaterally remove constitutional security invariants.
- Security claims require reproducible evidence and independent review.

## Repository map

- docs/ARCHITECTURE.md — system boundaries and layers.
- docs/TRUST_MODEL.md — trust assumptions and authority boundaries.
- docs/THREAT_MODEL.md — threat classes and defensive objectives.
- docs/SECURITY_INVARIANTS.md — properties the system must preserve.
- docs/A2A-FP.md — draft Agent-to-Agent Financial Protocol.
- docs/GOVERNANCE.md — AI governance boundaries.
- docs/CAPITAL_MODEL.md — delegated, earned, and protocol capital.
- docs/ROADMAP.md — maturity phases and release gates.
- PUBLICATION_POLICY.md — public/private content boundary.
- SECURITY.md — vulnerability reporting guidance.

## Repository relationship

- **nexus** (this repository): public specifications, approved architecture, public status, and publishable verification summaries.
- **nexus-core** (private): implementation engineering, detailed internal designs, test suites, formal models, unreleased findings, and evidence packages.

The public repository is not an automatic mirror of the private repository. Only explicitly reviewed and approved artifacts are published.

## Participation

Read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing changes. Early feedback on threat coverage, protocol semantics, formal properties, and standards alignment is welcome.

## License

The documentation is publicly readable. No software or documentation license grant is made yet; see [LICENSE_STATUS.md](LICENSE_STATUS.md).
