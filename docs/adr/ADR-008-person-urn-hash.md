# ADR-008: Person URN salted-hash algorithm

**Status:** Accepted
**Date:** 2026-04-17
**Deciders:** SABDS custodian

## Context

ADR-002 established the dual-identifier model (URN + DID) for every SABDS entity. For `Person`, it specified:

- URN pattern: `urn:sabds:person:ZA:za-id:{hash}` or `urn:sabds:person:ZA:passport:{countryCode}:{hash}`.
- Constraint: *"Person URNs never embed raw ID numbers. They embed a salted hash so the URN itself is not PII. The salt is per-issuer and never published; only the hash is stable."*

ADR-002's follow-up section flagged that the salted-hash algorithm itself would be specified separately. That gap has not been closed, and `person.json` cannot be drafted without settling it. Nine of the fourteen "Defer v1.0" items in `docs/scope/proposal-triage-v0.2.md` (items #1, #3, #4, #5, #6, #7, #8, #39, plus #34 partially) are gated on the Person entity being modellable.

The core tension: a Person URN must be (a) stable enough to serve as a database key across the Person's lifecycle at a given issuer, and (b) privacy-preserving such that possession of the URN does not reveal the underlying ID. SA ID numbers have 13 digits with embedded substructure (birth date, gender, citizenship) — low entropy — so any hash scheme without a strong salt is trivially dictionary-attackable. The design question is not whether to salt, but how, and how to manage the salt.

A related question ADR-002 did not answer: is a Person identified by a single SABDS URN across all issuers, or by distinct per-issuer URNs? The salt-is-per-issuer constraint in ADR-002 implicitly requires per-issuer URNs; this ADR makes the cross-issuer identity story explicit.

## Decision

1. **Hash primitive:** HMAC-SHA-256(issuer_salt, normalised_id). Output is the 32-byte HMAC digest serialised as lowercase hex (64 characters). HMAC is used, not plain SHA-256, so the salt binds cryptographically to the input in the standard HMAC construction.

2. **Salt:** 32 bytes of cryptographically random data, generated at issuer onboarding. The salt is the "HMAC key" in HMAC-SHA-256 terminology. Stored in the issuer's KMS per ADR-003 with deny-export, deny-destruction-with-waiting-period, and signing-operation-equivalent audit logging. Never published. Stable for the issuer's lifetime; rotated only in response to a compromise event or algorithm sunset (see 4).

3. **URN format with explicit algorithm version:**
   - SA ID: `urn:sabds:person:ZA:za-id:v1:{64-hex}`
   - Passport: `urn:sabds:person:{issuingCountryAlpha2}:passport:v1:{64-hex}`

   `v1` identifies the algorithm bundle defined in this ADR (HMAC-SHA-256 with 32-byte salt and the normalisation rules below). Future algorithm bundles carry `v2`, `v3`, etc. The country segment immediately after `person:` names the country whose register anchors the identifier (`ZA` for SA IDs; the passport's issuing country for passports).

4. **Versioning and migration.** `v1` URNs are permanent for the life of `v1`. If HMAC-SHA-256 becomes untrusted, or an issuer's salt is compromised, a coordinated migration produces `v2` URNs. Old and new URNs coexist during a deprecation window announced under Charter §7.2 (cryptographic agility). A Person record carries both URNs during migration. Re-salting alone (v1 → v1 with a new salt) is not supported — the version segment MUST change when the salt does, so that consumers can tell the difference.

5. **Input normalisation.**
   - **SA ID** (exactly 13 digits, numeric only): strip leading and trailing whitespace. No other transformation. Leading zeros preserved. The input to HMAC is the ASCII byte sequence of the 13 digits.
   - **Passport number** (alphanumeric, jurisdiction-specific length): strip leading and trailing whitespace. Case-fold to uppercase (A–Z, 0–9). Internal whitespace and punctuation (hyphens, slashes) are preserved as-is, because a small number of issuing jurisdictions use them meaningfully. The input to HMAC is the ASCII byte sequence of the normalised form.

   Implementers MUST apply identical normalisation at every derivation call site. A conformance-suite vector (ADR-005) will fix the expected byte sequences unambiguously.

6. **Cross-issuer matching via DID, not URN.** A Person who is a KI at FSP 12345 and a Rep at FSP 67890 has two distinct SABDS Person URNs — one per issuer, each computed with that issuer's own salt. Matching across issuers uses the Person's `did:key` (ADR-002 already permits this for natural persons) and verifiable presentations with selective disclosure. A credential issued about the Person carries their `did:key` as the subject identifier; counterparties match on the `did:key`.

7. **Regulatory-register matching** (e.g. FSCA debarment register, which publishes by raw ID) happens out of band. SABDS records carry only the salted-hash URN; a relying party needing to cross-reference a regulator's raw-ID register must request the raw ID from the Person (or the issuer holding the record) through a separate channel. This is a deliberate choice — embedding raw IDs in SABDS records would violate ADR-002's URN constraint.

## Rationale

**On HMAC-SHA-256 vs alternatives.** The threat model: an attacker possesses a set of SABDS Person URNs and wants to learn which SA IDs are present in that set. The SA ID space is roughly 10^13 candidate values; the structural constraints (valid birth date, Luhn checksum, valid country/citizenship codes) reduce the effective search to ~10^11 — still small enough that any hash scheme with a public or guessable salt is dictionary-attackable in seconds on commodity hardware.

- **Plain SHA-256 without salt:** trivially defeated by precomputation.
- **HMAC-SHA-256 with a public salt:** still trivially defeated — precompute per issuer.
- **HMAC-SHA-256 with a private KMS-resident salt (this ADR):** the attacker must first compromise the issuer's KMS before a dictionary attack becomes feasible. The KMS is the defensive perimeter.
- **Argon2id / scrypt with a private salt:** memory-hardness multiplies the attacker's cost — but an attacker who has breached the KMS has already won. Memory-hardness adds issuance-time operational cost for marginal gain when the salt is KMS-protected.
- **BLAKE3:** cryptographically sound, but HMAC-SHA-256 has wider library support across every implementation language and a longer cryptanalysis history.

The protective perimeter is the KMS, not the hash function's computational cost. HMAC-SHA-256 is the right floor.

**On per-issuer URN fragmentation.** Accepting per-issuer URNs resolves the tension between "globally unique URN" and "privacy" cleanly. A globally-matchable URN would require either (a) a published salt — which defeats privacy — or (b) a central SABDS-operated salt service — which defeats the "minimal core, no central services" principle (PRD §4). Neither is acceptable. Instead, cross-issuer matching uses `did:key`: the Person controls their own key material, so matching becomes a consented act (the Person presents a credential bound to their `did:key`) rather than a third-party observation of SABDS URNs. This is the correct privacy posture for a standard about natural persons' regulatory status.

**On versioning.** Embedding `v1` in the URN adds ~3 characters and gives us a self-describing identifier that supports algorithm migration without a data-wide rewrite. Without versioning, any future cryptanalytic weakness in SHA-256 forces every Person URN in the ecosystem to be reissued simultaneously; with versioning, `v1` and `v2` URNs coexist during a deprecation window and consumers can tell which algorithm bundle applies.

**On passport normalisation.** Stripping leading/trailing whitespace and case-folding to upper is defensible across virtually every passport-issuing jurisdiction. Internal whitespace and punctuation are preserved because a small number of jurisdictions use them meaningfully (e.g. some UK-legacy and some emerging-market formats) and aggressive normalisation risks collisions. When in doubt, record the passport number as it appears on the physical document and let the issuer apply the minimal normalisation defined here.

## Consequences

**Positive:**
- Person entity is modellable. Unblocks the 9 Person-dependent Defer-v1.0 triage items in one stroke.
- Privacy posture is clean: URN alone does not reveal the ID; salt compromise is gated by KMS.
- Future migration path is explicit via `v1` → `v2`.
- No new identifier types beyond what ADR-002 already committed to.

**Negative:**
- Per-issuer URN fragmentation means SABDS data *alone* cannot join a Person's records across issuers. Matching requires `did:key` presence or a regulator-side raw-ID lookup. Implementers must understand this is by design; naive SQL joins on Person URN across SABDS data from multiple issuers will produce no matches even for the same natural person.
- Conformance-suite tests can only verify URN derivation against a *published test salt* — production salts are never exposed, so end-to-end URN-derivation tests are issuer-internal.
- The `v1` segment adds a small parsing burden to every URN-consumer library. Worthwhile for the migration property.
- A Person holding both an SA ID and a foreign passport can be registered at the same issuer under either URN form; which is canonical is the issuer's operational decision. `person.json` will need to permit both and mark one as primary.

**Follow-up work required:**

1. Update `common.json#/$defs/SabdsUrn` regex to accept the `v1:` algorithm-version segment for Person URNs. Open-enum-style pattern extension under Charter §6.2.
2. Define a dedicated `PersonUrn` sub-type in `common.json#/$defs` that encodes the tighter regex (country segment, scheme segment, version segment, 64-hex digest).
3. Draft `person.json` using the above types.
4. Publish a conformance-suite test vector bundle (ADR-005) for HMAC-SHA-256 derivation with a clearly-marked *test* salt, so implementers can self-check without ever seeing production salts.
5. Document the per-issuer salt-generation and KMS-storage procedure in the SABDS issuer-hardening checklist (an open follow-up from ADR-003).
6. Define the migration-announcement format for `v1` → `v2` transitions under Charter §7.2, including the deprecation-window length and the dual-URN carriage rule on Person records.
7. Add a Revisions note to ADR-002 pointing to this ADR for the Person URN format refinement.

## Alternatives considered

- **Plain SHA-256, no salt.** Rejected on dictionary-attack grounds.
- **HMAC-SHA-256 with a public salt.** Rejected — still dictionary-attackable per issuer.
- **Argon2id / scrypt with a private salt.** Rejected — memory-hardness adds cost without meaningful security gain once the salt is KMS-resident. The defensive perimeter is the KMS, not the hash cost.
- **BLAKE3 with a private salt.** Rejected on library-maturity grounds; HMAC-SHA-256 wins on ubiquity and cryptanalysis history.
- **Unversioned URN format** (the literal form in ADR-002's URN table). Rejected — algorithm sunset becomes a synchronous ecosystem-wide rewrite rather than a managed migration.
- **A global SABDS-operated salt service.** Rejected — violates PRD §4 "minimal core, no central services" and creates a single point of compromise.
- **A SABDS-assigned UUID per Person, unrelated to the ID.** Rejected — loses the ID-derivation property that makes intra-issuer lookups efficient, and would require an additional lookup service for issuers to turn an ID into a URN.
- **`did:key` as the only Person identifier, no URN at all.** Rejected — natural persons routinely do not run their own key material, and requiring a `did:key` at every registration would make onboarding dependent on the Person's cryptographic literacy. The URN handles the "I have an FSP record for this ID" use-case; `did:key` is layered on when the Person can carry one.

## References

- ADR-002 (dual-identifier model; Person URN constraint and follow-up-ADR pointer)
- ADR-003 (signing-key custody; salt-storage profile carries through here)
- ADR-005 (conformance suite; test-vector home)
- Governance Charter §7.2 (cryptographic agility)
- RFC 2104 (HMAC)
- FIPS 180-4 (SHA-256)
- RFC 8141 (URN syntax)
- `docs/scope/proposal-triage-v0.2.md` items #1, #3, #4, #5, #6, #7, #8, #34, #39 (Person-entity-dependent; unblocked by this ADR)
