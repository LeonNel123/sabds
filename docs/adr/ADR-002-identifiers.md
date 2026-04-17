# ADR-002: Identifier strategy

**Status:** Accepted
**Date:** 2026-04-17
**Deciders:** SABDS custodian

## Context

Every SABDS entity (`Broker`, `Person`, `Appointment`, `Binder`, `Credential`) needs an identifier. Two competing concerns:

1. **Human readability and continuity with existing SA regulatory practice.** FSP numbers are what the industry uses. Replacing them creates friction for no user-facing benefit.
2. **Cryptographic verifiability.** A credential issuer is identified by a cryptographic key. W3C VC 2.0 strongly encourages DIDs (Decentralized Identifiers) for both issuers and subjects because a DID resolves to a key material document.

## Decision

**Dual identifier model.** Every entity has two identifiers simultaneously:

1. A **canonical URN** — human-readable, regulatory-aligned, stable
2. A **DID** — cryptographic controller identifier, resolves to signing key material

The URN is the primary identifier in all human-facing contexts (dashboards, logs, document references). The DID is the primary identifier in cryptographic contexts (VC `issuer` field, `subject` field, signing operations).

### URN formats

| Entity | URN pattern | Example |
|---|---|---|
| Broker (FSP) | `urn:sabds:broker:ZA:fsp:{fspNumber}` | `urn:sabds:broker:ZA:fsp:12345` |
| Person | `urn:sabds:person:ZA:za-id:{hash}` or `urn:sabds:person:ZA:passport:{countryCode}:{hash}` | `urn:sabds:person:ZA:za-id:a7f3...` |
| Insurer | `urn:sabds:insurer:ZA:fsp:{fspNumber}` | `urn:sabds:insurer:ZA:fsp:3416` |
| UMA | `urn:sabds:uma:ZA:fsp:{fspNumber}` | `urn:sabds:uma:ZA:fsp:45678` |
| Appointment | `urn:sabds:appointment:{brokerFsp}:{insurerFsp}:{yyyymmdd}` | `urn:sabds:appointment:12345:3416:20260417` |
| Binder | `urn:sabds:binder:{insurerFsp}:{holderFsp}:{yyyymmdd}` | `urn:sabds:binder:3416:45678:20260417` |
| Credential | `urn:sabds:credential:{uuidv7}` | `urn:sabds:credential:018f0a12-...` |

Notes:
- `ZA` is the ISO 3166-1 alpha-2 country code. The standard is SA-first but not SA-only; the country segment future-proofs for SADC expansion.
- Person URNs **never embed raw ID numbers**. They embed a salted hash so the URN itself is not PII. The salt is per-issuer and never published; only the hash is stable.
- Appointments and Binders use dated URNs because the same broker-insurer pair may have multiple sequential relationships over time.
- Credential URNs use UUIDv7 for sortability by issuance time.

### DID method

**Canonical DID method: `did:web`** for all institutional entities (Broker, UMA, Insurer, and trusted issuers like FSCA / SARS when they come online).

`did:web` stores the DID Document at a well-known HTTPS URL (`https://broker.example.co.za/.well-known/did.json`). It is:
- Simple — no blockchain dependency
- Auditable — anyone can fetch and inspect
- Revocable — owner controls the document
- Compatible with existing PKI and X.509 infrastructure via the same domain

**Alternative DID method: `did:key`** permitted for ephemeral or air-gapped subjects (e.g. a natural person who does not run a web server).

**Rejected DID methods:**
- `did:ion`, `did:ethr`, `did:tdw`, any blockchain-anchored methods — introduce operational dependencies we do not need.
- `did:peer` — fine for pairwise relationships, wrong shape for institutional use.

### URN-DID binding

Each entity publishes its DID Document at a predictable location. The DID Document contains a `alsoKnownAs` entry containing the SABDS URN. A SABDS-conformant verifier confirms the binding by:

1. Resolving the DID to its Document.
2. Confirming the Document's `alsoKnownAs` includes the expected URN.
3. Confirming the URN's domain segment (where applicable) matches the DID's domain.

## Consequences

**Positive:**
- Zero friction for existing industry usage — FSP numbers remain first-class.
- Cryptographic verifiability layered on top without breaking either audience.
- No blockchain dependency, no token, no novel infrastructure.

**Negative:**
- Two identifiers per entity is conceptually heavier than one. Mitigated by consistent helper libraries and clear docs.
- `did:web` depends on the security of DNS and TLS. We consider this acceptable and equivalent to existing industry trust assumptions.

**Follow-up work required:**
- Publish a URN parser/validator utility.
- Define the `.well-known/sabds.json` manifest that an institutional entity publishes alongside its DID Document to advertise SABDS conformance.
- Document the salted-hash algorithm for Person URNs as an ADR-003 candidate.

## Alternatives considered

- **Pure DID-only model.** Rejected — breaks continuity with FSP number usage in operational contexts.
- **Pure URN-only model.** Rejected — no cryptographic verifiability without a DID to resolve to key material.
- **Use FSP number directly as identifier without any wrapping.** Rejected — no namespace, no country code, no forward compatibility.
- **UUIDv4 for Credential identifiers.** Rejected in favour of UUIDv7 because the time-ordered property is useful for audit and pagination.

## Revisions

### 2026-04-17 — Person URN format refined in ADR-008

**Trigger:** The "Follow-up work required" section above flagged the salted-hash algorithm for Person URNs as an ADR-candidate; that has now been completed.

**Refinement:** The Person URN format in this ADR's URN table is refined by **ADR-008**:

- Adds an explicit algorithm-version segment: `urn:sabds:person:ZA:za-id:v1:{64-hex}` and `urn:sabds:person:{countryAlpha2}:passport:v1:{64-hex}`.
- Pins the hash primitive (HMAC-SHA-256 with 32-byte KMS-resident per-issuer salt), input normalisation rules, and migration semantics.
- Makes explicit that cross-issuer Person matching pivots on `did:key`, not URN — a direct extension of this ADR's dual-identifier posture, not a contradiction of it.

The URN table rows for Broker, Insurer, UMA, Appointment, Binder and Credential are unchanged. The Decision in this ADR is not reopened; ADR-008 fills in the algorithmic detail that this ADR explicitly left open.
