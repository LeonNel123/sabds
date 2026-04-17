# ADR-004: Confidential commercial terms

**Status:** Accepted
**Date:** 2026-04-17
**Deciders:** SABDS custodian

## Context

Appointments and binders contain commercially sensitive fields — commission rates, binder fees, profit-share arrangements, override commissions, volume bonuses. These are negotiated bilaterally and insurers will not permit them to flow through a shared data layer the way regulatory facts do.

At the same time, a receiving counterparty sometimes needs to verify facts *about* these terms without seeing them:

- "Does this broker have a commission arrangement with Insurer X at all?" (yes/no)
- "Is the commission rate compliant with any cap that applies?" (yes/no)
- "Are the binder fees below the regulated cap per the 2017 Insurance Regulations?" (yes/no)

Three design choices:

1. **Exclude from core entirely.** Commercial terms never touch SABDS.
2. **Include in core with field-level encryption.** The field is there but ciphertext-only for anyone without the decryption key.
3. **Represent as commitments only.** The core contains a cryptographic commitment (hash) to the confidential value, and counterparties can request zero-knowledge proofs about properties of the value.

## Decision

**Hybrid approach:**

1. **Monetary terms (commission %, fees, profit share, overrides) are excluded from core schema entirely.** The core has no fields for them.
2. **The *existence* of commercial terms is represented.** An `Appointment` or `Binder` has a boolean `hasConfidentialCommercialTerms` and a reference to the executed agreement (document hash, counter-signed date, parties).
3. **Regulatory-compliance facts about commercial terms are represented as attestations.** The relevant party (auditor, compliance officer, regulator) issues a VC stating "The binder fee arrangement on Binder X complies with regulatory caps effective at date Y." The underlying rate is not in the credential.
4. **Future extension reserved for commitments.** A reserved top-level field `confidentialTermsCommitment` on both `Appointment` and `Binder` holds a cryptographic commitment to structured commercial terms. v1.0 does not populate it; v2.0 may, once there is a validated zero-knowledge proof scheme appropriate for the use case.

## Rationale

Pure exclusion (option 1) is the simplest v1.0 answer. It unblocks implementation and respects the commercial reality that insurers will veto anything that exposes rates. The loss is that a receiving counterparty cannot verify regulatory-compliance facts about the commercials without asking the broker for additional documentation.

Pure field-level encryption (option 2) is a trap. It pretends to solve confidentiality but in practice the encryption keys leak to every counterparty and the ciphertext becomes effectively public. And field-level encryption breaks schema validation tooling in ugly ways.

Pure commitments (option 3) is the elegant long-term answer but requires mature ZK proof tooling and a well-defined commitment scheme. Neither is ready in the SA market at v1.0.

The hybrid approach:
- Solves the v1.0 problem by excluding rates entirely and providing compliance attestations as a bridge.
- Leaves room for the commitment-based v2.0 answer without baking in the wrong scheme.
- Preserves the regulatory value proposition (you can still verify compliance facts) without forcing insurers to expose rates.

## Consequences

**Positive:**
- Insurers can adopt SABDS without commercial-exposure concerns.
- Regulatory-compliance facts are still verifiable via attestation VCs.
- v2.0 migration path is clear if and when ZK tooling matures.

**Negative:**
- Counterparties who want to audit commission-rate compliance must rely on an attester (auditor or compliance officer) rather than verify directly.
- The attester-of-record becomes a trust anchor for commercial compliance.

**Follow-up work required:**
- Define the `CommercialTermsComplianceAttestation` credential type.
- Document the boundary between what is core (existence, parties, dates, document hash) and what is out of scope (rates, fees, overrides).
- In v2.0 planning, revisit with a concrete ZK commitment scheme (Bulletproofs, Plonk-based, or similar) if tooling has matured.

## Alternatives considered

- **Store rates in an opaque "private section" outside core.** Rejected — creates a second-class data region that inevitably collects more than it should.
- **Put everything in core and rely on access control.** Rejected — SABDS is a data standard, not an access-control system; transport-level ACLs are the wrong place to hide schema content.
- **Just ship commitments in v1.0.** Rejected — no credible ZK tooling in the SA market, risk of picking the wrong commitment scheme.

## Revisions

### 2026-04-17 — Placement and naming alignment with schemas

**Trigger:** Internal audit of the v0.1 schemas against this ADR identified drift between the ADR's Decision item 4 and the actual schema artefacts:

- `broker.json` carried a null-typed field `confidentialCommercialTermsReserved`. This was wrong on two counts: (a) the field was on the wrong entity — a `Broker` is an entity description and carries no commercial terms; commercial terms are attributes of specific relationships (Appointments and Binders); and (b) the name did not match this ADR's Decision, which specifies `confidentialTermsCommitment`.
- `appointment.json` and `binder.json`, where the reserved field belongs per Decision item 4, had no placeholder at all.

**Resolution (non-breaking):**

- `confidentialCommercialTermsReserved` removed from `broker.json`. Removal is safe because the field was null-typed (no conformant v0.1 document could have populated it).
- `confidentialTermsCommitment` added as a top-level optional field on both `appointment.json` and `binder.json` with shape `{ type: ["object", "null"], default: null, additionalProperties: true }`. The description explicitly requires v1.x producers to leave it null or absent and requires v1.x validators to accept an arbitrary object there, so a v2.x-produced document remains parseable by a v1.x consumer — preserving the forward-compatibility path this ADR's Decision item 4 was created to preserve.

**No change to the Decision itself.** This revision records the alignment of the schema artefacts with the Decision that was already accepted on 2026-04-17; it is not a reopening of the design question.
