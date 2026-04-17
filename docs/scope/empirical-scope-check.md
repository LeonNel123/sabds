# Empirical scope check: SA broker onboarding pack

**Status:** Working document, v0.1
**Last updated:** 2026-04-17
**Purpose:** Validate that the PRD Section 5 scope is grounded in what SA insurers, UMAs, and Lloyd's SA actually demand today, not what we wish they demanded. Every field in the SABDS core schema must trace to at least one row in this document.

---

## Methodology

This is a desk exercise based on publicly available material from:

- **Hollard** — Investments broker/adviser contract application (public)
- **Santam** — Supplier onboarding documentation (public, used as proxy for broker-side data since full broker pack is gated)
- **Lloyd's South Africa** — Coverholder application and annual compliance requirements
- **FSCA** — Board Notice 194 of 2017 (Fit and Proper), Board Notice 123 of 2009 (PI), Insurance Regulations Parts 5 & 6 (Binders)
- **FICA** — Financial Intelligence Centre Act requirements
- **SAUMA** — UMA-specific definitions and binder-holder requirements

Gaps: I do not have access to the full broker agency packs from Old Mutual Insure, Bryte, Guardrisk, Compass, Lombard, or individual UMAs. These will need to be empirically checked before v1.0 freeze. Publicly, we have enough to be confident about ~85% of the core; the remaining ~15% will be validated during Phase 0.

---

## Fields matrix

Each row is a data element. Columns indicate which source explicitly requires it. "✓" = explicitly required. "~" = implied or conditionally required. Blank = not evidenced in this source.

### A. Legal entity identity (Broker as a company)

| Field | Hollard | Santam | Lloyd's SA | FICA | Notes |
|---|---|---|---|---|---|
| Registered legal name | ✓ | ✓ | ✓ | ✓ | |
| Trading name(s) | ✓ | ✓ | ✓ | ~ | |
| CIPC registration number | ✓ | ✓ | ✓ | ✓ | Mandatory everywhere |
| Entity type (Pty Ltd, CC, Inc, trust, partnership, sole prop) | ✓ | ✓ | ✓ | ✓ | Affects downstream KYC requirements |
| Date of incorporation | ✓ | ✓ | ✓ | | |
| Tax reference number | ✓ | ✓ | ✓ | ✓ | |
| VAT number | ~ | ✓ | ✓ | | Only if VAT-registered |
| Physical address | ✓ | ✓ | ✓ | ✓ | |
| Postal address | ✓ | ✓ | ✓ | ~ | |
| Registered office address | ✓ | ✓ | ✓ | ✓ | May differ from physical |
| Primary phone | ✓ | ✓ | ✓ | | |
| Primary email | ✓ | ✓ | ✓ | | |
| Website URL | ~ | ~ | ✓ | | |

### B. Ownership and control

| Field | Hollard | Santam | Lloyd's SA | FICA | Notes |
|---|---|---|---|---|---|
| Directors (current) — full names, ID numbers | ✓ | ✓ | ✓ | ✓ | Hollard requires certified ID copies of ALL directors |
| Directors — date appointed | ~ | ~ | ✓ | ✓ | |
| Shareholders and % holdings | ✓ | ✓ | ✓ | ✓ | |
| Beneficial owners (ultimate natural persons) | ✓ | ✓ | ✓ | ✓ | FICA requires this regardless |
| Beneficial ownership declaration | ✓ | ✓ | ✓ | ✓ | Signed declaration |
| Holding company / group structure | ~ | ✓ | ✓ | ✓ | |
| Related-party disclosures | ~ | ~ | ✓ | ~ | Material for binder non-association rule |

### C. FSP authorisation (from FSCA)

| Field | Hollard | Santam | Lloyd's SA | FSCA | Notes |
|---|---|---|---|---|---|
| FSP licence number | ✓ | ✓ | ✓ | ✓ | Primary identifier |
| FSP category (I, II, IIA, III, IV) | ✓ | ✓ | ✓ | ✓ | |
| Authorisation date | ✓ | ✓ | ✓ | ✓ | |
| Licence status (active/suspended/withdrawn) | ✓ | ✓ | ✓ | ✓ | |
| Product categories and sub-categories authorised | ✓ | ✓ | ✓ | ✓ | Critical for scope |
| Conditions and restrictions on licence | ~ | ~ | ✓ | ✓ | |
| Compliance officer (name, qualification) | ✓ | ✓ | ✓ | ✓ | |
| Debarment / regulatory-action history | ~ | ~ | ✓ | ✓ | Lloyd's explicitly requires good-standing letter |
| Letter of good standing | | | ✓ | ✓ | Lloyd's: explicit consent required for this |

### D. Key Individuals and Representatives

| Field | Hollard | Santam | Lloyd's SA | FSCA BN 194 | Notes |
|---|---|---|---|---|---|
| Full name | ✓ | ✓ | ✓ | ✓ | |
| ID number / passport | ✓ | ✓ | ✓ | ✓ | Hollard: certified copy |
| Role (KI / Rep / both) | ✓ | ✓ | ✓ | ✓ | |
| Categories person is authorised for | ✓ | ✓ | ✓ | ✓ | Per BN 194 |
| Date of first appointment | ~ | ~ | ✓ | ✓ | Drives 24-month RE5 deadline for Reps |
| RE1 completion (KI) | ~ | ~ | ✓ | ✓ | Required before appointment as KI |
| RE5 completion (Rep) | ~ | ~ | ✓ | ✓ | Within 24 months of first appointment |
| Recognised qualification (institution, NQF level, date) | ~ | ~ | ✓ | ✓ | |
| Class of Business completion per category | ~ | ~ | ~ | ✓ | Mandatory under BN 194 |
| Product-specific training records | ~ | ~ | ✓ | ✓ | |
| CPD hours cycle-to-date | ~ | ~ | ✓ | ✓ | Annual cycle |
| Honesty/integrity declaration | ✓ | ✓ | ✓ | ✓ | |
| Supervision status (if under supervision) | ~ | ~ | ✓ | ✓ | |
| Debarment history | ~ | ~ | ✓ | ✓ | |

### E. Professional Indemnity and Fidelity cover

| Field | Hollard | Santam | Lloyd's SA | FSCA BN 123/194 | Notes |
|---|---|---|---|---|---|
| PI cover in force (y/n) | ✓ | ✓ | ✓ | ✓ | Mandatory per BN 194 |
| PI underwriting insurer | ✓ | ✓ | ✓ | ~ | |
| PI policy number | ✓ | ✓ | ✓ | | |
| PI limit of indemnity | ✓ | ✓ | ✓ | ✓ | Min R1m for Cat I per BN 37 of 2009 |
| PI deductible | ~ | ~ | ✓ | | |
| PI retroactive date | ~ | ~ | ✓ | ~ | Materially affects long-tail claims |
| PI inception / expiry | ✓ | ✓ | ✓ | ✓ | |
| PI premium payment status | ~ | ~ | ✓ | ~ | |
| PI material exclusions | | | ✓ | | Lloyd's annual compliance explicit |
| Fidelity cover (if holding client money) | ✓ | ✓ | ✓ | ✓ | Min R1m for Cat I/IV holding funds per BN 37 |
| Fidelity underwriter, policy no, limit | ✓ | ✓ | ✓ | ✓ | |
| Cyber / Crime combined cover | ~ | ~ | ~ | | Increasingly common, not yet mandatory |

### F. FICA / KYC status

| Field | Hollard | Santam | Lloyd's SA | FICA | Notes |
|---|---|---|---|---|---|
| FICA risk rating applied | ✓ | ✓ | ✓ | ✓ | |
| Date of last FICA review | ✓ | ✓ | ✓ | ✓ | |
| Sanctions screening result | ~ | ~ | ✓ | ✓ | |
| PEP (Politically Exposed Person) screening | ~ | ~ | ✓ | ✓ | Applies to directors and BOs |
| Source of funds evidence | ~ | ~ | ✓ | ✓ | |
| Accountable institution performing KYC | ✓ | ✓ | ✓ | ✓ | |

### G. Financial stability

| Field | Hollard | Santam | Lloyd's SA | FSCA | Notes |
|---|---|---|---|---|---|
| Latest audited financial statements | ~ | ✓ | ✓ | ~ | Lloyd's explicit |
| Auditor name and registration | ~ | ✓ | ✓ | ✓ | |
| Audit opinion type (unqualified, qualified, etc.) | ~ | ✓ | ✓ | ✓ | |
| Solvency attestation | | | ✓ | ~ | Required under Insurance Regulations Parts 5/6 |
| Going-concern statement | | | ✓ | | |

### H. Bank account / premium trust

| Field | Hollard | Santam | Lloyd's SA | FSCA | Notes |
|---|---|---|---|---|---|
| Bank name | ✓ | ✓ | ✓ | ~ | |
| Account holder name (must match FSP) | ✓ | ✓ | ✓ | ✓ | Hollard: "Proof of banking details in the name of the FSP" |
| Account number | ✓ | ✓ | ✓ | ~ | |
| Bank confirmation letter (not older than 3 months) | ✓ | ✓ | ✓ | ~ | Hollard: cancelled cheque OR statement ≤3 months old |
| Branch code | ✓ | ✓ | ✓ | ~ | |
| Premium trust account separate from operating account | ~ | ~ | ✓ | ✓ | Required for broker holding client money |

### I. BEE status

| Field | Hollard | Santam | Lloyd's SA | FSCA | Notes |
|---|---|---|---|---|---|
| BEE contributor level (1–8 or non-compliant) | ✓ | ✓ | ~ | ~ | Commercially material, not always regulatorily required |
| Scorecard type (Generic / QSE / EME) | ✓ | ✓ | ~ | | |
| Verification agency (SANAS-accredited) | ✓ | ✓ | ~ | | |
| Certificate validity period | ✓ | ✓ | ~ | | |
| Black ownership % | ✓ | ✓ | ~ | | |
| Black women ownership % | ✓ | ✓ | ~ | | |

### J. Appointment / Intermediary Agreement

| Field | Hollard | Santam | Lloyd's SA | FSCA | Notes |
|---|---|---|---|---|---|
| Counterparty (insurer) reference | ✓ | ✓ | ✓ | ✓ | |
| Relationship type (intermediary / sub-broker / direct collection) | ✓ | ✓ | ✓ | ✓ | |
| Products in scope | ✓ | ✓ | ✓ | ✓ | |
| Geographic scope | ~ | ~ | ✓ | ✓ | |
| Effective date | ✓ | ✓ | ✓ | ✓ | |
| Review date | ~ | ~ | ✓ | ✓ | |
| Termination notice period | ~ | ~ | ✓ | ✓ | |
| Risk transfer clause (yes/no) | ~ | ~ | ✓ | ✓ | Material for direct premium collection |
| Signed agreement document hash | | | ✓ | ~ | |
| Tripartite structure (insurer + intermediary + sub-broker) | ~ | ~ | ✓ | ✓ | Post-PPR requirement; insurer must be signatory |

### K. Binder (broker/UMA ↔ insurer)

| Field | Hollard | Santam | Lloyd's SA | FSCA BinReg | Notes |
|---|---|---|---|---|---|
| Binder functions granted | | | ✓ | ✓ | Enter policies / wording / benefits / premiums / claims |
| Binder holder type (UMA vs NMI) | | | ✓ | ✓ | Cannot both hold binder and be mandated broker associated with that UMA |
| Classes of business covered | | | ✓ | ✓ | |
| Monetary limits per class | | | ✓ | ✓ | |
| Geographic limits | | | ✓ | ~ | |
| Underwriting guidelines reference (doc hash) | | | ✓ | ✓ | |
| Binder fee structure exists (y/n) | | | ✓ | ✓ | Content confidential per ADR-004 |
| Review frequency | | | ✓ | ✓ | Annual minimum under 2017 regs |
| Association-disclosure attestation | | | ✓ | ✓ | For the non-association rule |
| Post-approval FSCA 30-day notification done (y/n) | | | ~ | ✓ | Where applicable |
| Binder fee cap compliance attestation | | | ✓ | ✓ | 2017 regs capped binder fees |

### L. Lloyd's coverholder-specific

| Field | Lloyd's SA | Notes |
|---|---|---|
| Coverholder approval status (approved / pending / suspended / withdrawn) | ✓ | |
| Sponsoring Lloyd's broker | ✓ | |
| Sponsoring managing agent | ✓ | |
| Syndicates the coverholder writes for | ✓ | |
| ATLAS record reference | ✓ | |
| Coverholder Undertaking signed (date) | ✓ | |
| Annual compliance cycle date | ✓ | Six sections: stakeholders, PI, licences, financials, bank accounts, reputation |
| Classes of business approved to write | ✓ | |
| Territories approved | ✓ | |
| Fee cap compliance attestation | ✓ | |

### M. Operational systems (newer PPR-driven requirements)

| Field | Hollard | Santam | Lloyd's SA | FSCA | Notes |
|---|---|---|---|---|---|
| Policy administration system used | ~ | ~ | ✓ | ✓ | Lloyd's 2018 PPR data management requirement |
| Business continuity / DR plan in place | ~ | ~ | ✓ | ✓ | |
| Data integration capability for insurer data access | | | ✓ | ✓ | FSCA Ins Notice 19/20 of 2020 for direct collection |
| POPIA compliance attestation | ✓ | ✓ | ✓ | ✓ | |

---

## Gaps identified vs PRD Section 5

Comparing this matrix against the PRD Section 5 scope:

**Fields present in PRD but weakly evidenced in real packs:**
- "Underwriting guidelines reference (document hash)" — PRD treats this as a first-class binder field; in real practice it exists but is usually attached as a standalone document rather than a structured field. Keep as document reference with hash.
- "Retroactive date" on PI cover — Lloyd's treats this as material; SA primary insurers often don't ask for it explicitly. Include in schema, mark as recommended not required.

**Fields required by real packs but not in PRD Section 5:**
- **Tripartite agreement structure** — post-PPR the insurer must always be a signatory even in sub-broker relationships. Need an explicit modelling primitive for this. **Add to schema as `Appointment.tripartiteParties`**.
- **Coverholder-specific fields** — PRD mentioned Lloyd's at a high level; this matrix shows the Lloyd's-specific fields are a meaningful extension, not just a passing mention. **Add a dedicated `LloydsCoverholderExtension` in the schema.**
- **POPIA compliance attestation** — mentioned in risks but not in PRD core. Every counterparty asks for it. **Add as a standard `Credential` type.**
- **Direct-collection data-integration capability attestation** — FSCA Ins Notice 19/20 of 2020 creates a specific attestation need. **Add as a standard `Credential` type.**
- **Sanctions and PEP screening** — PRD treats them as single fields; in practice they are separate screenings with separate cycle dates and separate vendors. **Split into two fields.**

**Fields in real packs that are explicitly out of scope for SABDS:**
- Certified copies of ID documents (Hollard, multiple). SABDS represents the *fact* of ID verification via a VC issued by the KYC accountable institution. The document itself stays with that institution.
- Site visit declarations (Hollard). This is a process record, not an identity fact. Out of scope.
- Cohabitation declarations (Hollard investment-specific). Investment-industry specific, not relevant for short-term broker scope.

## Actions for schema v0.1

1. Add `Appointment.tripartiteParties` (array of party references)
2. Add `LloydsCoverholderExtension` as an optional extension on `Broker`
3. Add `POPIACompliance` credential type
4. Add `DirectCollectionCapability` credential type
5. Split sanctions and PEP screening into separate fields on the KYC status object
6. Mark PI `retroactiveDate` as recommended, not required
7. Confirm: `Binder.underwritingGuidelinesDocumentHash` stays as document-hash reference, not structured
8. Confirm: the v2.x reserved field for confidential-terms commitments (`confidentialTermsCommitment`) lives on `Appointment` and `Binder` only, never on `Broker`. Commercial terms are a property of the *relationship*, not of the entity. Per ADR-004 Revisions note, 2026-04-17.

## Known gaps requiring Phase 0 validation

Before v1.0 freeze, we need to empirically check at least three more packs:

1. **A short-term insurer broker pack** — Old Mutual Insure, Bryte, or Lombard (public-facing supplier packs are insufficient)
2. **A UMA broker pack** — at least one, ideally Compass-hosted
3. **A Lloyd's coverholder in SA** — full ATLAS annual compliance submission (to validate the Lloyd's extension shape)

If any of these surface fields not in this matrix, the matrix and the schema both update before v1.0.
