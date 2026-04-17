# PRD: South African Broker Data Standard (SABDS)

**Version:** 0.1 (Draft)
**Owner:** [You]
**Status:** For internal review
**Last updated:** 17 April 2026

---

## 1. Summary

SABDS is an open, JSON-native data standard that describes the identity, regulatory status, authorisations, and commercial relationships of South African insurance intermediaries — brokers, UMAs, and the insurers/UMAs they contract with. It exists so that onboarding, verification, and ongoing due diligence between these parties can be done once, shared many times, and cryptographically verified on every use.

We will author SABDS, publish it under an open licence, and be its custodian. The standard is designed to work whether or not the rest of the SA industry ever adopts it: our own platform — and the insurers and UMAs we operate — will use it natively from day one. Any outside adoption is upside.

## 2. Problem

Every broker-to-insurer/UMA relationship in South Africa today involves the same paperwork, re-collected independently by each counterparty. A single broker writing across ten insurers and twenty UMAs submits effectively the same pack of 15–25 documents thirty times. Each counterparty manually verifies those documents, stores them in their own silo, and re-verifies annually.

The pack is broadly the same because the regulatory substrate is the same — FAIS, FICA, POPIA, the Binder Regulations of 2011/2017, Board Notice 194 of 2017, and the two Insurance Acts — but there is no shared data format, no shared registry, and no shared verification infrastructure.

The consequences are well documented:

- Broker onboarding with a new insurer takes 2–8 weeks of calendar time.
- UMAs with lean back-offices cap the number of brokers they trade with because onboarding cost per broker exceeds expected margin on small brokers.
- Annual reviews duplicate the original onboarding effort.
- When a broker's PI cover lapses, or a KI is debarred, or an FSP's licence category changes, counterparties learn weeks or months later — if at all.
- Fraud risk is elevated because each counterparty verifies in isolation against source documents the broker controls.

## 3. Goals and non-goals

### Goals

1. Produce a complete, publicly documented JSON Schema + OpenAPI + AsyncAPI description of broker, representative, appointment, binder, and credential data sufficient to replace the current paper onboarding pack for an SA short-term intermediary.
2. Make every material regulatory claim in the standard expressible as a W3C Verifiable Credential 2.0, so receivers verify signatures rather than trust documents.
3. Ship a reference implementation (validator, example server, example client, TypeScript types) under an open licence alongside the spec.
4. Adopt SABDS as the internal data contract for our own platform and the UMAs/insurers we operate, from day one.
5. Publish SABDS under a licence that permits free use, redistribution, and vendor implementation (CC-BY-4.0 for the spec, Apache-2.0 for reference code).

### Non-goals

1. This is not a policy, claims, premium, or consumer data standard. Astute/STRIDE already occupies that territory and we do not compete with it.
2. This is not a product catalogue, rates engine, or wording repository.
3. This is not an AML/sanctions screening service — the standard describes the *output* of such checks, not the checks themselves.
4. We are not building a regulator. The FSCA is the regulator; SABDS describes facts about entities, it does not adjudicate them.
5. Industry-wide consensus is not a goal. Adoption by our own operated entities is.

## 4. Principles

These are binding design principles. Any proposed feature that violates them requires an explicit exception with rationale.

1. **Open by default.** CC-BY-4.0 spec, Apache-2.0 reference code. No membership gates, no licence fees, no audit clauses. Anyone can read, implement, extend, or fork.
2. **JSON-first.** Canonical representation is JSON Schema 2020-12. YAML and OpenAPI artefacts are generated from the JSON source, never the other way around. No XML. No SOAP. No DTDs. No ACORD.
3. **API-first, event-aware.** Everything is expressible in OpenAPI 3.1+ for synchronous flows and AsyncAPI 3.0 for change notifications. The spec defines shapes and message contracts, not transports.
4. **Cryptographically verifiable by default.** Every material regulatory claim is a W3C Verifiable Credential 2.0. Receivers verify signatures, not PDFs.
5. **Minimal core, extensible periphery.** Core schema covers what is universal to every SA broker-to-insurer/UMA relationship. Extensions handle vendor- or insurer-specific fields without touching core.
6. **SA-native, internationally compatible.** Designed around SA regulatory concepts (FSP, KI, binder holder, non-mandated intermediary, FAIS categories) but modelled so that bridges to UK FCA, US NAIC, Australian ASIC concepts are mechanical.
7. **Progressive disclosure ready.** Schema supports selective disclosure and zero-knowledge proofs (e.g. "prove PI cover ≥ R5m without revealing exact amount") via the VC 2.0 data integrity layer.
8. **Explicit versioning.** SemVer for the spec. OpenAPI `deprecated` keyword and HTTP `Sunset` headers for graceful deprecation. Never break consumers silently.
9. **Human-readable identifiers.** URN-based IDs (e.g. `urn:sabds:broker:ZA:FSP:12345`). No opaque UUIDs in public-facing fields where a readable form is possible.
10. **Boring where possible.** ISO 8601 for all dates/times in UTC. Integer cents for all ZAR amounts. ISO 3166 for countries. ISO 639 for languages. BCP 47 for locales. No bespoke enums where a standard exists.

## 5. Scope: what the pack actually contains today

The following is derived from public Santam, Hollard, FIA and FSCA material, from the FAIS Act's Board Notice 194 of 2017 ("fit and proper"), the 2011/2017 Binder Regulations, and the Short-Term Insurance Act as amended. The standard must cover every item in this list natively.

### 5.1 Broker entity data

- Legal entity type (Pty Ltd, CC, Inc, sole prop, trust, partnership)
- Registered name and trading name(s)
- CIPC registration number
- Tax number and VAT number
- Physical, postal, and registered office addresses
- Shareholders and beneficial owners (required by FICA and the Companies Act)
- Directors (current and historical)
- External auditor appointment
- Website, primary email, primary phone

### 5.2 FSP licence data (from FSCA)

- FSP number
- FSP category (Cat I, II, IIA, III, IV)
- Authorisation date
- Licence status (active, suspended, withdrawn, lapsed)
- Product sub-categories authorised (Short-term Personal, Short-term Commercial, Long-term A/B/C, Funeral, etc.)
- Conditions and restrictions on licence
- Compliance officer appointment
- Regulatory actions, fines, debarments on record

### 5.3 Representatives and Key Individuals

Under FAIS Board Notice 194 of 2017, every person providing advice or intermediary services must meet fit-and-proper requirements. Per the FSCA's requirements, a representative has 24 months to successfully complete the Regulatory exams after the date first date of first appointment. A Key Individual needs to already have completed the RE qualification before they can be appointed.

Per-person data:

- ID or passport number
- Role (KI / Rep / both)
- Categories and sub-categories the person is authorised for under the FSP
- RE1 (KI) or RE5 (Rep) completion status and date
- Recognised qualification (NQF level, institution, date)
- Class of Business completion per product category
- Product-specific training records
- CPD hours cycle-to-date
- Honesty/integrity declaration and date
- Debarment history
- Supervision status if under supervision
- Date of first appointment at this FSP

### 5.4 Professional Indemnity and Fidelity cover

Per FAIS Board Notice 194 of 2017 and Board Notice 123 of 2009, PI cover is mandatory. Category I FSPs are required to have PI cover or guarantees of at least R1 million. Category I or Category IV FSPs who receive or hold clients' financial products or funds must have guarantees or FI cover of at least R1m.

- Underwriter (an insurer) and broker of record
- Policy number
- Cover type (PI, Fidelity, Cyber, Crime combined)
- Sum insured / limit of indemnity
- Deductible / excess
- Retroactive date
- Inception and expiry
- Exclusions material to counterparty reliance
- Premium payment status

### 5.5 FICA / KYC status

- Risk rating applied by accountable institution
- Date of last FICA review
- Beneficial ownership declaration reference
- Sanctions screening last-run date and result
- PEP screening last-run date and result
- Source of funds documentation status

### 5.6 Financial stability indicators

- Latest audited financial statements availability (date, auditor, opinion type)
- Solvency attestation where required
- Going-concern status
- Premium trust account details (bank, account number hash, confirmation letter)

### 5.7 BEE status

- BEE level (1–8 or non-compliant)
- Scorecard type (QSE, Generic, Exempt Micro Enterprise)
- Verification agency (SANAS accredited)
- Certificate validity period
- Black ownership %, black women ownership %

### 5.8 Appointments (broker ↔ insurer)

- Counterparty reference
- Relationship type (intermediary agreement, sub-broker agreement, direct collection)
- Products in scope
- Geographic scope
- Commercial terms scope (commission %, fee basis — values themselves may be confidential per agreement)
- Effective date, review date, termination notice period
- Risk transfer status (whether premium collected by broker is at insurer's risk from receipt)
- Signed agreement reference (document hash, counter-signed date)

### 5.9 Binders (broker/UMA ↔ insurer)

Per the 2011/2017 Binder Regulations, binder holders can only be non-mandated intermediaries or UMAs. An insurance broker cannot be associated with an UMA or mandated intermediary if it provides business to that UMA. The schema must capture the regulated distinctions.

- Binder function(s) granted: enter into policies / determine wording / determine benefits / determine premiums / settle claims
- Binder holder type (UMA vs non-mandated intermediary)
- Classes of business covered
- Monetary limits per class
- Geographic limits
- Underwriting guidelines reference (document hash)
- Binder fee structure reference
- Review frequency
- Termination provisions summary
- Association disclosure (for the regulatory non-association rule)
- Post-approval 30-day notification to FSCA (where required) status

### 5.10 Lloyd's-specific extensions

For coverholder status, per Lloyd's South Africa requirements:

- Coverholder approval status
- Sponsoring Lloyd's broker or managing agent
- Due diligence cycle date
- Fee cap compliance attestation

## 6. High-level data model

Eight root entities, each with a URN identifier and each capable of carrying VCs.

```
Broker          FSP-registered entity providing advice or intermediary services
Person          Natural person who is a KI, Rep, director, or beneficial owner
Insurer         Licensed short-term or long-term insurer
UMA             Underwriting Management Agency (a specific Broker subtype)
Appointment     Relationship between Broker and Insurer
Binder          Delegated authority from Insurer to Broker-or-UMA
Credential      W3C VC 2.0 wrapping any of the above's material claims
Event           AsyncAPI envelope for change notifications
```

Cardinality:

- A `Broker` has 1..n `Person` (KIs and Reps).
- A `Broker` has 0..n `Appointment` (one per Insurer relationship).
- A `Broker` or `UMA` has 0..n `Binder` (one per Insurer granting delegated authority).
- Every first-class attribute of `Broker`, `Person`, `Appointment`, `Binder` has 0..n `Credential` attesting it.

## 7. Verifiable Credential issuer map

Each row is a credential type, its issuer, and its subject.

| Credential type | Issuer | Subject | Notes |
|---|---|---|---|
| FSP Authorisation | FSCA | Broker | Starts as third-party-attested; FSCA signature is the long-term goal |
| FSP Licence Categories | FSCA | Broker | Same |
| Key Individual Approval | FSCA | Person | Same |
| Representative Approval | Broker | Person | Broker self-attests, counterparty verifies Broker's signing key against FSP register |
| RE1 / RE5 Completion | Moonstone (exam body) | Person | |
| Recognised Qualification | Tertiary institution | Person | |
| Class of Business | Training provider | Person | |
| CPD Hours | Training provider | Person | |
| PI Cover | Underwriting insurer | Broker | |
| Fidelity / Crime Cover | Underwriting insurer | Broker | |
| FICA Status | Accredited accountable institution | Broker or Person | |
| Beneficial Ownership | Broker, counter-signed by accountant or auditor | Broker | |
| BEE Rating | SANAS-accredited verification agency | Broker | |
| Bank Account Verification | Bank | Broker | |
| Tax Compliance | SARS | Broker | Long-term goal |
| Intermediary Appointment | Insurer | Broker | |
| Binder Grant | Insurer | Broker or UMA | |
| Coverholder Approval | Lloyd's / LSA | Broker | |

## 8. Transport and API surface

The standard is transport-agnostic, but ships with two reference transport bindings.

### 8.1 REST (OpenAPI 3.1+)

- `GET /v1/brokers/{fspNumber}` — canonical broker record
- `GET /v1/brokers/{fspNumber}/persons` — KIs and Reps
- `GET /v1/brokers/{fspNumber}/appointments` — relationships
- `GET /v1/brokers/{fspNumber}/binders` — delegated authorities
- `GET /v1/brokers/{fspNumber}/credentials` — all VCs
- `POST /v1/credentials/verify` — verify a VC bundle
- `POST /v1/credentials/present` — accept a verifiable presentation

Authorisation: OAuth 2.1 with mTLS for insurer-to-insurer server-to-server. DPoP-bound bearer tokens for user-agent flows.

### 8.2 Events (AsyncAPI 3.0)

Published when any material field changes:

- `broker.status.changed`
- `broker.licence.categoryAdded` / `.categoryRemoved`
- `broker.piCover.renewed` / `.lapsed` / `.cancelled`
- `person.appointed` / `.terminated` / `.debarred`
- `appointment.effective` / `.terminated`
- `binder.granted` / `.amended` / `.terminated`
- `credential.revoked`

Default transport: webhooks with HMAC signatures. Optional: Kafka, NATS for high-volume counterparties.

## 9. Governance

Because we are authoring and hosting the standard:

- **Custodian:** The entity we designate. Stewardship is an explicit role with named humans, not a diffuse committee.
- **Contribution model:** Public git repository, RFC-style change process, pull requests, public issue tracker.
- **Release cadence:** Quarterly minor releases, yearly major releases, security patches as needed.
- **Backward compatibility policy:** Within a major version, no breaking changes. Field deprecations require 12 months' notice via `deprecated` flag before removal in next major.
- **Conformance:** A published conformance suite (JSON Schema validator + example corpus + signed-credential test vectors). Self-certification with public test reports.
- **Advisory council (optional, post-v1.0):** If FIA, SAIA, SAUMA, or individual insurers/UMAs want formal input seats, a council is constituted. Until then: benevolent custodianship with public RFC.

## 10. Rollout plan

### Phase 0 — Internal design (0–2 months)
- Complete v0.x draft of core schemas (`Broker`, `Person`, `Appointment`, `Binder`)
- Decide canonical VC proof format (Data Integrity vs JOSE — recommend JOSE for tooling maturity)
- Stand up the public git repo under an open licence
- Publish this PRD as the repo README

### Phase 1 — Reference implementation (2–5 months)
- TypeScript types generated from JSON Schema
- OpenAPI server stub
- VC issuer library (for our platform to issue credentials as the default issuer until regulators catch up)
- VC verifier library
- Example credential packs for five archetypal brokers

### Phase 2 — Internal adoption (5–8 months)
- Every UMA and insurer we operate migrates onboarding to SABDS
- All new broker-counterparty relationships use SABDS natively
- Legacy data backfilled where possible
- Public case study published

### Phase 3 — Outward motion (8–15 months)
- Publish conformance suite
- Open RFC process
- Approach FIA and SAUMA with reference implementation in hand, not as a request for sponsorship
- Approach one mid-tier insurer as a second-party implementer
- Release v1.0 when at least two independent parties have verified-conformant implementations

### Phase 4 — Standard maturity (15+ months)
- Regulator engagement (FSCA) with VC issuer SDK
- Bridges to international standards where our brokers write offshore (Lloyd's coverholder data, UK FCA AR register)

## 11. Success metrics

For our own platform:

- Time to onboard a new broker into an operated UMA or insurer: target <48 hours from current 2–8 weeks
- Onboarding data re-entry across counterparties: target zero
- Annual review cost per broker: target <20% of current
- Detection latency for lapsed PI cover: target <24 hours from current "annual review or never"
- Fraud incidents from forged PI / FSP / BEE certificates: target zero (detectable via failed signature verification)

For the standard itself:

- v1.0 published with at least two independent conformant implementations
- Adoption by at least one external party outside our portfolio by end of year two
- Zero breaking changes within v1.x

## 12. Risks and mitigations

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| FSCA never issues VCs, so identity claims remain third-party-attested | Medium | High | Standard works with attestation-by-trusted-third-party until regulator catches up. Our platform acts as the default attester for FSP register lookups. |
| Incumbent insurers ignore SABDS because onboarding friction is a competitive moat | High | High | Strategy explicitly does not require their adoption. Start with UMAs we operate, mid-tier insurers, and new entrants who benefit most. |
| Astute builds a competing onboarding layer on top of STRIDE | Medium | Medium | Co-operate where possible; Astute's mandate is data-in-motion and we are identity-and-authorisation. Avoid scope overlap. |
| POPIA compliance friction on sharing broker-entity data across counterparties | Medium | Medium | VC model is privacy-preserving by design — broker holds credentials, presents selectively; counterparty never has a persistent copy of raw source data. |
| Spec accretes complexity until it becomes the next ACORD | High | Low-Medium | Hard scope discipline. Every new field requires an RFC with an in-production implementer requesting it. Deprecation is as serious as addition. |
| Our custodianship is perceived as self-interested | Medium | Medium | Open licence, public repo, public RFCs, published governance. Invite independent implementers early. Be willing to cede custodianship to a neutral body if one emerges with sufficient credibility. |
| Verifiable Credentials tooling immature in SA | Low | Low | VC 2.0 is a May 2025 W3C Recommendation with strong vendor tooling globally. SA has no structural impediment to adoption. |

## 13. Open questions

1. Which VC proof format — W3C Data Integrity or IETF JOSE/COSE (SD-JWT VC)? Recommend SD-JWT VC for tooling maturity and EU alignment, but this needs a design decision recorded in the repo as an ADR.
2. Identifier format for `Broker` — stick with FSP number (familiar, but FSCA-controlled) or use a DID (self-sovereign, but adds complexity)? Probable answer: both — FSP number as the primary human-readable identifier, DID as the cryptographic controller identifier, linked.
3. Where does the signing-key material for our default attestation VCs live? HSM vs cloud KMS vs threshold signing — needs a security ADR.
4. How do we treat confidential commercial terms (commission %, binder fees) — excluded from the schema entirely, or included with encrypted field-level protection? Likely excluded from core; represented by a commitment hash only.
5. Do we need a SABDS conformance mark and certification programme, or is self-certification sufficient?

## 14. Appendix A — references consulted for the onboarding-pack scope

- FAIS Act 37 of 2002 and Board Notice 194 of 2017 ("Determination of Fit and Proper Requirements")
- Board Notice 123 of 2009 (Professional Indemnity requirements)
- Short-Term Insurance Act 53 of 1998 and 2011/2017 Binder Regulations
- Long-Term Insurance Act 52 of 1998
- FICA (Financial Intelligence Centre Act 38 of 2001) as amended
- POPIA (Protection of Personal Information Act 4 of 2013)
- FSCA Ins Notice 19 and 20 of 2020 (direct collection of premiums)
- Santam public supplier-onboarding documentation
- Hollard, Lombard, Compass published broker-application material
- SAUMA Code of Conduct (membership definitions and binder-holder status)
- Lloyd's South Africa coverholder due-diligence framework
- FIA position papers on PPR and binder legislation

## 15. Appendix B — what SABDS deliberately is not

- Not a policy admin system
- Not a claims system
- Not a premium settlement system
- Not a sanctions screening provider
- Not a regulator
- Not an implementation — the platform we build that uses SABDS is a separate product
- Not a successor to ACORD or an attempt to be ACORD-compatible
- Not dependent on industry consensus for its viability

---

*End of PRD v0.1*
