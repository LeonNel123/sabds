# ADR-001: Verifiable Credential proof format

**Status:** Accepted
**Date:** 2026-04-17
**Deciders:** SABDS custodian

## Context

SABDS makes every material regulatory claim about a broker (FSP authorisation, PI cover, KI approval, binder grant, BEE rating) expressible as a W3C Verifiable Credential 2.0. VC 2.0 is a data model — it does not prescribe a single cryptographic proof format. Two mature families exist:

1. **W3C Data Integrity** proofs (formerly "Linked Data Proofs"). JSON-LD based. Native to the original W3C VC community. Proof is embedded in the credential as a `proof` block.
2. **IETF JOSE / SD-JWT VC**. JWT-based. The credential is a signed JWT; selective disclosure uses salted hash-based disclosure (SD-JWT). Aligned with the EU Digital Identity Wallet (EUDI), eIDAS 2, and most modern identity providers.

We must pick one as the canonical proof format and at most one as an alternative.

## Decision

**Canonical proof format: SD-JWT VC (IETF draft, on standards track).**

**Alternative proof format permitted at boundaries: W3C Data Integrity with Data Integrity `eddsa-rdfc-2022` or `ecdsa-rdfc-2019` cryptosuites** — only for interop with counterparties that cannot yet consume SD-JWT VC.

Credential envelope: W3C VC Data Model 2.0 (May 2025 Recommendation). Signing algorithms: Ed25519 (preferred) and ECDSA P-256 (fallback for HSM/KMS compatibility).

## Rationale

SD-JWT VC wins on four grounds that matter for this project:

1. **Tooling maturity.** JWT libraries exist in every language, have been through years of production hardening, and need no JSON-LD context resolution. Data Integrity requires canonicalisation (RDFC) which is a rabbit hole of implementation bugs that has slowed adoption for a decade.
2. **Selective disclosure is the canonical use case.** SABDS must support "prove PI cover ≥ R5m without revealing exact amount" and "prove RE5 passed without revealing exam date." SD-JWT's salted-hash disclosure mechanism is designed for exactly this; it is built into the format rather than bolted on.
3. **Regulatory alignment.** EUDI Wallet, eIDAS 2.0, and the EU PID rulebook all converge on SD-JWT VC. SA regulators will follow these frameworks when they catch up. Picking SD-JWT VC now minimises future migration cost.
4. **No JSON-LD dependency.** Our schema is JSON Schema 2020-12 native. JSON-LD is a different ecosystem with its own semantics, tooling, and failure modes. Introducing it here would violate Principle 2 (JSON-first, no XML) in spirit even if not in letter.

Data Integrity is explicitly permitted at boundaries because some counterparties (notably anyone deep in the Hyperledger Aries / Indy ecosystem) have production infrastructure for it and we do not want to force rebuilds.

## Consequences

**Positive:**
- Lighter implementation burden — any JWT library works out of the box.
- Cleaner interop with banks, government ID schemes (eventually), and international identity platforms.
- Selective disclosure support is a feature of the proof format, not an extension.

**Negative:**
- The "original" W3C VC community may view this as heretical. We are comfortable with this.
- Some W3C-aligned tooling (specifically Data Integrity validators) is not directly usable; we will publish a converter utility.

**Follow-up work required:**
- Publish a reference SD-JWT VC issuer library.
- Publish a reference verifier library with both SD-JWT VC and Data Integrity support for inbound credentials.
- Define the SABDS Type Metadata document registering each SABDS credential type (per IETF SD-JWT VC spec).

## Alternatives considered

- **mdoc / ISO 18013-5.** Too mobile-driving-licence-specific; wrong ergonomic fit for entity credentials.
- **AnonCreds.** Zero-knowledge capability is impressive but tooling is niche and SA adoption prospects are negligible.
- **Plain JWT without selective disclosure.** Rejected — selective disclosure is a core requirement.

## References

- W3C Verifiable Credentials Data Model 2.0, May 2025 Recommendation
- IETF SD-JWT VC draft
- EU Digital Identity Wallet Architecture and Reference Framework
