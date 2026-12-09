# Publication Policy

## Purpose

This policy defines what may be published in the public Nexus repository and what must remain in nexus-core or another controlled repository.

## Sources of truth

- nexus-core is the engineering source of truth for implementation, internal design details, tests, formal models, and security evidence.
- nexus is the public source of truth for approved public specifications, public status, and approved release artifacts.
- Research source records and full research notes remain in the research repository unless separately approved for publication.

Neither repository is an automatic mirror of the other.

## Publication requirements

Every public artifact must:
1. Have an identified owner and stable path.
2. State its maturity label and version where applicable.
3. Separate established facts, design goals, assumptions, and open questions.
4. Avoid unsupported security, performance, decentralization, or compliance claims.
5. Be reviewed for secrets, personal data, customer data, exploitability, and operational sensitivity.
6. Include references and dates for externally sourced claims.
7. Be approved for publication before being copied or adapted from private material.

## Never publish

- Private keys, seed phrases, credentials, tokens, cookies, or secrets.
- Customer or personal data.
- Unpatched exploitable vulnerabilities or weaponizable exploit instructions.
- Internal incident details that increase risk before remediation.
- Private infrastructure addresses, access paths, or operational procedures.
- Unreviewed test fixtures containing sensitive or realistic secrets.
- Raw internal audit evidence where disclosure could create avoidable risk.

## Vulnerability disclosure

Security reports should be sent privately using the process in SECURITY.md. Do not publish a newly discovered exploitable vulnerability before coordinated remediation and an agreed disclosure timeline.

## Public claims

A passing test is evidence only for the tested scope. A formal model is evidence only for its modeled assumptions and properties. An audit is evidence only for its scope, commit, configuration, and date.

Never describe Nexus as unbreakable, fully secure, certified, production-ready, or formally verified without specific and reviewable evidence supporting that exact claim.

## Publication workflow

1. Select an artifact in nexus-core.
2. Review technical accuracy and evidence.
3. Perform security and disclosure review.
4. Remove private-only details.
5. Approve a public version and maturity label.
6. Publish the artifact in nexus with provenance and version information.
7. Record material changes and feedback.
