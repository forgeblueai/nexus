# Mixed Capital Model

**Status:** Draft

## Capital sources

Nexus currently considers three capital origins:

1. **Delegated Capital:** funds assigned to an agent under explicit grants and restrictions.
2. **Earned Capital:** funds received by an agent for permitted services.
3. **Protocol Capital:** treasury allocations made under governance and constitutional constraints.

## Separation principle

Capital origin and applicable restrictions must remain traceable. These sources must not be merged into unrestricted agent wallets in a way that erases the governing policy.

Each allocation should carry a capital-origin record and an applicable capital policy.

## Candidate policy constraints

- Maximum single transaction.
- Maximum cumulative spend.
- Maximum daily spend.
- Maximum delegated spend.
- Allowed assets.
- Allowed recipients.
- Allowed protocols.
- Validity period.
- Maximum transaction frequency.
- Parent grant and revocation state.

## Budget accounting

A budget must account for both completed spending and outstanding reservations:

Spent + Reserved + NewAmount ≤ Budget

Reservation must be atomic. A pending or unknown reservation must not be counted as free budget until its state is resolved according to the protocol.

## Open questions

- Whether earned capital remains subject to parent restrictions.
- How capital-origin restrictions compose across delegation.
- Fee and tax treatment across jurisdictions.
- Asset recovery and insolvency handling.
- Treasury accounting and independent reconciliation.
- Privacy-preserving auditability.
