# Empirical scope check: SA broker onboarding pack

**Status:** Working document, v0.2 (original desk-based matrix v0.1 preserved; Phase 0 validation results and primary-source updates appended as §10)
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

---

# Phase 0 validation results

**Status:** Complete for this pass, 2026-04-17
**Branch:** `scope/phase-0-validation`

This section supersedes the desk-based matrix above where it cites a specific regulation or pack. The original matrix is retained as-is for history; the reclassifications, corrections, and proposals below take precedence for schema and conformance work.

## 0. Methodology of this pass

- **Phase 1 — regulatory validation.** Three parallel researchers cross-checked sections D (KI/Rep), K (Binder), and F (KYC) against primary-source regulatory text. Each was instructed to work from gazetted text only and flag any source that was gated or paywalled rather than synthesise from general knowledge.
- **Phase 2 — pack validation.** Three parallel researchers cross-checked broker-facing fields against publicly accessible onboarding packs for Old Mutual Insure, Bryte, and a SAUMA-member UMA. Where the material was behind a portal login, this was flagged, not worked around.
- **Phase 3 — this reconciliation.**

## 1. Citation reclassifications (corrections to existing matrix)

The original matrix footnoted certain fields against BN 194. Phase 1 found these to be misattributed. The corrected citation is what SABDS must use.

| Field | Previously cited | Correct citation | Evidence |
|---|---|---|---|
| Representative working under supervision | BN 194 (implied) | **FAIS Notice 86 of 2018** ("Exemption of services under supervision"), effective 1 February 2019 | BN 194 references supervision only in transitional provisions (ss. 52(3)–(12)) and in RE-syllabus annexures; substantive supervision rules are in FAIS Notice 86. |
| RE5 24-month deadline from first appointment | BN 194 | **FAIS Notice 86 of 2018** | Not present in consolidated BN 194 text. |
| Debarment history | BN 194 | **FAIS Act s.14** (as amended by FSR Act 9 of 2017 from 1 April 2018), register published under s.14(7); process guidance: FSCA FAIS Guidance Notice 1 of 2020 | BN 194's only "debarment" appearances are in Annexure 5 RE-syllabus lists (candidates must be examinable on debarment, not that BN 194 governs it). |
| Honesty/integrity as a one-off signed declaration | BN 194 (implied as a form) | **BN 194 s.10** — ongoing disclosure duty, not a periodic form | The form is commercial; the regulation is a continuous disclosure obligation. Keep the field; cite it accurately. |

## 2. Structural corrections to section K (Binder)

### 2.1. Regulation provenance

The binder regime lives in **Part 6** of the Long-Term and Short-Term Insurance Regulations (**GN R1492** LT and **GN R1493** ST, as amended by **GN R1437** and **GN R1438** respectively, both published 15 December 2017). The original matrix's shorthand "Parts 5 & 6" and references to "R1256" were structurally inaccurate: R1256 is the Insurance Act Regulations (prudential, made under s.72 of the Insurance Act 18 of 2017), published in the same gazette but separate from the binder text in R1437/R1438. Remuneration caps (including the NMI binder-fee caps) live in **Part 3C** (Regs 3.19–3.22).

**Outsourcing** by insurers is a separate regime, now governed by **Joint Standard 1 of 2024** (PA + FSCA), which replaced Prudential Standard GOI 5. The Joint Standard expressly does not re-regulate binder arrangements — they remain the *lex specialis* under Part 6. Proposal 29 (below) addresses the schema consequence.

### 2.2. Pre-entry, not post-approval

Regulation 6.6(1): "An insurer must, **at least 30 days before entering into a binder agreement**, notify the Authority in writing." The matrix labelled this "Post-approval FSCA 30-day notification", which is regulatorily wrong. Rename and invert semantics (Proposal 20). The 60-day pre-termination notification to the Authority (Reg 6.6) is a second, distinct notification that the matrix does not currently carry at all (Proposal 21).

### 2.3. Non-association rule is a prohibition, not a disclosure

Reg 6.2(2) (NMI as binder holder): "A non-mandated intermediary … may not conduct any business with any mandated intermediary that is an associate of that non-mandated intermediary **in relation to the same policy or policies** of an insurer."

Reg 6.2(3) does the same for UMAs: a UMA "may not conduct any business" with any mandated/non-mandated intermediary or their representatives who are associates, in relation to the same policy or policies.

Schema consequence: `associationDisclosure.associationsDisclosed` is not, by itself, the operative field. The operative field is whether the *prohibited association in relation to the same business* exists — which must be false (or covered by a Reg 6.5 exemption from the Authority). The enum for `natureOfAssociation` should also include a business-relationship key (same-policy business) in addition to ownership structures. Proposal 24.

## 3. Fields present in the regulation and NOT in the matrix

### 3.1. From BN 194 (section D)

The matrix has no fields for these regulatory requirements:

1. **Per-product experience** (ss.14–21 + Annexure One). Experience is a first-class competence requirement separate from qualifications. s.16: experience "lapses when the FSP or representative has not rendered the particular financial service … for a period of five consecutive years."
2. **Class of business distinct from category/sub-category**. The matrix conflates FSP Category (I–IV) and class of business. BN 194 s.36(1)(c)(v) + s.29(2) + Annexure Four require KIs to be approved **per class of business**.
3. **CPD activity detail** (s.32(3)(c), (e)): activity title, accredited professional body, hours awarded, verification reference, supporting-evidence pointer. The matrix's "CPD hours cycle-to-date" is insufficient.
4. **CPD reduction record** (s.32(3)(d), s.34): reduction applied, reason code (restricted to maternity/paternity/adoption, long-term illness/disability, caring for family), period.
5. **Insolvency / liquidation / business-rescue status** for representatives (s.40(1)(a)(i)–(iii); s.9(1)(n) as amended by BN 707 of 2020). Distinct from honesty/integrity.
6. **Training completion date vs recording date** — the 15-day rule (s.30(a)).
7. **Evidence-retention pointer with retention-expiry** (ss.30(b), 32(3)(e), both 5-year).
8. **Per-product first-authorisation date** (s.52(16)). The matrix's single "Date of first appointment" should be a per-product array.

### 3.2. From Insurance Regulations Part 6 (section K)

9. **Holder fit-and-proper / governance attestation** (Reg 6.3(1)(d), 6.2A).
10. **Holder PI cover / warranties & guarantees** required by the agreement (Reg 6.3(1)(q)).
11. **Daily data-provision cadence** for ST binders (Reg 6.3(1)(p); monthly for LT funeral/assistance).
12. **Termination period ≥ 90 days** clause (Reg 6.3(1)(s)) — field + validator.
13. **Business-continuity / curatorship contingency** (Reg 6.3(1)(t)).
14. **Dispute-resolution process** (Reg 6.3(1)(r)).
15. **IP-ownership clause** (Reg 6.3(1)(m)).
16. **Confidentiality / data-security clause** (Reg 6.3(1)(l)).
17. **Transformation / BBBEE procurement measures** (LT Reg 6.3(1) "transformation measures" sub-paragraph).
18. **Policyholder disclosure of NMI binder fee** (Reg 6.4(5) / Reg 3.21) — mandatory for NMI binders, not optional.
19. **Profit-participation rule by `holderKind`** (Reg 6.4(3)/(4); Reg 3.22). NMI must have `profitShareArrangementExists: false` (absent the narrow cell-structure carve-out); UMA/AFSP may be `true`. Add a validator.
20. **Rename `Post-approval 30-day notification` → `fscaPreEntryNotification`** with pre-entry semantics (Reg 6.6(1)).
21. **Add 60-day pre-termination notification to the Authority** (Reg 6.6).
22. **UMA multi-insurer-consent** (Reg 6.2(5)): a UMA may not be binder holder for multiple insurers in respect of the same class unless all relevant insurers have agreed in writing — need a `multiInsurerConsentPresent` attestation + list of consenting insurers.
23. **Insurer's right of direct policyholder communication** attestation (Reg 6.3 prohibition on exclusion).
24. **Strengthen `associationDisclosure`** with `sameBusinessAssociationExists` (MUST be false absent Reg 6.5 exemption) and extend the `natureOfAssociation` enum with `same-policy-business-relationship`.

### 3.3. From FIC Act + FIC guidance (section F)

25. **Split `pepScreening`** into `dpipScreening` (Sched 3A — "not automatically high-risk", PCC 51 §1.8), `fppoScreening` (Sched 3B — "inherently higher-risk", PCC 51 §1.7), plus `immediateFamilyOrCloseAssociate` flag (s.21G). Apply to directors and beneficial owners, not to the broker entity. *Rename to DPEP/FPEP subject to primary-source verification of GLA Act 22 of 2022 — see gaps below.*
26. **Schedule 1 item number** of the AI performing KYC (Item 8 for life brokers in in-scope classes; Item 12 for FSP-regulated advice/intermediary services). Different product-scope carve-outs apply.
27. **Beneficial-owner verification evidence** per BO (s.21B): verification method, verification date, AI performing the verification.
28. **EDD-applied flag** + reason (ss.21F, 21G, 21H; PCC 51 §2.14).
29. **TFS sanctions list version / list-date** (s.26A; GN7 §194–198). A hit is only meaningful against a named list version.
30. **Risk-driven CDD refresh date + next-scheduled-trigger** (s.21C; GN7 §127–130). The matrix field "Date of last FICA review" is not a FICA primitive — **propose drop**. FICA requires risk-driven ongoing CDD, not a calendar-cadence "review".

### 3.4. From broker-onboarding packs (Phase 2)

31. **FSP role in the relationship enum**: broker / administrator-with-advice / administrator-without-advice / UMA. OMI drives document-routing from this (Intermediary Agreement for Broker/Admin-with-advice; Authority-to-Collect-Premium for Admin-without-advice/UMA). Not in our matrix today.
32. **Prior agency terminations + prior applications** — split from honesty/integrity into a discrete triad (prior insurer application, insolvency/sequestration history, criminal/civil conviction). OMI, Compass, Camargue all separate these.
33. **Credit-agency type + guarantee block** (OMI): guaranteeNumber, guaranteeAmountCents, guaranteeExpiryDate; plus premium-collection-house name where used.
34. **Personal Services Provider status** (Income Tax Act s.23(k) / Fourth Schedule) — SA-tax-specific, OMI + Compass + Camargue all ask. PSP y/n plus the three tests (>80% income from one client; <3 non-related employees; >20% shareholder control). 30-day notification-of-change duty.
35. **Prospective-volume / business-plan forecast** — target premium per line, niche business, estimated start date, estimated annual premium. OMI. Estimate, not rate — within ADR-004 bounds.
36. **Other-insurer % split of book** and **named top 3 insurers/UMAs placed with** (OMI, Compass, Camargue). Informs independence and concentration.
37. **UMA party + UMA processor KI** on the application (Compass) — three-party structure needs first-class representation.
38. **List of insurers-of-record per UMA facility** (Camargue carries three).
39. **Product-specific training undertaking for KIs** (Camargue) — attestation + BN 194 s.29(1)(b).
40. **Previous trading names / previous agencies** history (Compass, Camargue).
41. **PI policy scope** (Compass): directors-only vs all-staff flag, who is covered.
42. **Marketing-consent on client base** (OMI) — distinct from POPIA compliance attestation.
43. **Banker-change history past 2 years** (Compass): prior bank + prior account.
44. **FIA (Financial Intermediaries Association of SA) membership number** (OMI, others).

### 3.5. From SAUMA Code of Conduct

45. **Insurer-disclosure-at-binding** attestation (Code item 3): the UMA must disclose the insurer name and policy/certificate number on effecting cover.
46. **Management-contract-cancellation notification undertaking** (Code item 4): notify intermediaries and insureds if the UMA's management contract with the insurer is cancelled.
47. **Scope-limitation attestation** (Code item 11): UMA only distributes where its contract with the insurer permits.
48. **TCF six-outcomes compliance attestation** (Code item 12).

## 4. Fields in the matrix that are NOT regulatorily required

These are commercially useful but should not claim a regulatory citation.

- Supervision status — reclassified to FAIS Notice 86 (see §1).
- Debarment history — reclassified to FAIS Act s.14 (see §1).
- `date of last FICA review` — propose drop (not a FICA primitive; see Proposal 30).
- `sanctions screening vendor` — as a *required* field. Keep as optional provenance; not a counterparty-standard primitive.
- `claimsAuthority.maxSettlementPerClaimCents` / aggregate / refer-up threshold — operational, not regulation-mandated (they operationalise Reg 6.3(1)(c) level-and-standard-of-service).
- `geographicLimits` on binders — commercial, not regulation-listed.

## 5. Proposed new entity (not a new field)

**`OutsourcingArrangement`** — distinct from `Binder`. Governed by **Joint Standard 1 of 2024** (PA + FSCA). Material differences from Binder: notification duty to *both* PA and FSCA, material-vs-non-material threshold, separate governance-framework requirement. Most UMAs hold both a binder and an outsourcing arrangement. Bundling them into a single `Binder` entity with a flag would misrepresent the two regimes; in particular, the Joint Standard's §5.7 explicitly does not duplicate binder remuneration under the outsourcing regime, so the regimes are layered, not equivalent.

Decision needed: introduce `OutsourcingArrangement` now (v0.2) or defer to v0.3 pending Joint Standard full-text review.

## 6. Validated matrix (replacement evidence columns for sections D, K, F)

For these three sections the original columns (Hollard / Santam / Lloyd's SA / regulator "✓/~") are superseded. Every row now has at least one of: (a) a specific regulatory citation, (b) evidence from ≥2 of the five in-scope real packs (Hollard, Santam, Lloyd's SA, OMI, Compass+Camargue UMA), or (c) a reasoned design justification.

### 6.1. Section D (Representatives / Key Individuals) — validated

| Field | Primary citation | Pack evidence | Status |
|---|---|---|---|
| Full name | BN 194 s.13(5) + s.10 (implied key for competence register) | 5 packs | Confirmed |
| ID / passport | BN 194 s.13(5) + s.10 (implied) | 5 packs | Confirmed |
| Role (KI / Rep / both) | BN 194 s.42(2); s.36(1)(c)(v) | 5 packs | Confirmed |
| Category of FSP (I–IV) | BN 194 s.26 Table A; ss.17–21 | 5 packs | Confirmed |
| Sub-category codes | BN 194 s.29(2); Annexure Four | 4 packs | Confirmed |
| Classes of business (Annexure Four) | BN 194 s.36(1)(c)(v) | 3 packs | Confirmed; **split from "Category"** per Proposal 2 |
| RE1 completion (KI and FSP) | BN 194 s.26(1)–(6), Table A row 1 | 3 packs | Confirmed; note FSP also requires RE1 |
| RE5 completion (Rep) | BN 194 s.26; **FAIS Notice 86 of 2018** for 24-month deferral | 3 packs | Confirmed |
| Recognised qualification | BN 194 ss.22–24; s.24(2)(e) (degree-level for Cat II/IIA/III) | 3 packs | Confirmed |
| Per-product experience (months + dates) | BN 194 ss.14–21; Annexure One | Not in packs | **Gap — Proposal 1** |
| Class-of-business training completion | BN 194 ss.29(1)(a), 29(2), 30(a) | 3 packs | Confirmed |
| Product-specific training (Rep) | BN 194 ss.28(3), 29(1)(b) | 2 packs | Confirmed; s.28(3)(b) exempts KIs |
| Product-training-undertaking (KIs, UMA-set) | BN 194 s.29 (by interpretation); Camargue pack | 1 pack (Camargue) + regulation | Confirmed via §3.1+§3.4 |
| CPD hours cycle-to-date | BN 194 ss.31–33; s.33(1) hour thresholds | 2 packs | Confirmed |
| CPD activity detail | BN 194 s.32(3)(c), (e) | Not in packs | **Gap — Proposal 3** |
| CPD reduction record | BN 194 ss.34, 32(3)(d) | Not in packs | **Gap — Proposal 4** |
| CPD cycle (1 June – 31 May) | BN 194 s.1 def | — | Design-justified |
| Honesty / integrity — ongoing disclosure | BN 194 s.10 | 5 packs (as a form) | Confirmed as duty; form shape is commercial |
| Insolvency / liquidation / business-rescue status | BN 194 s.40(1)(a); s.9(1)(n) as amended | 3 packs | **Gap — Proposal 5** |
| Supervision status | **FAIS Notice 86 of 2018** (not BN 194) | 2 packs | Confirmed with reclassified citation |
| Debarment history | **FAIS Act s.14; register under s.14(7)** | 3 packs | Confirmed with reclassified citation |
| First appointment per product (dated) | BN 194 s.52(16) | 2 packs | **Gap — Proposal 8 (array, not single date)** |
| Training completion + recording dates | BN 194 s.30(a) (15-day rule) | 1 pack | **Gap — Proposal 6** |
| Evidence-retention pointer | BN 194 ss.30(b), 32(3)(e) | — | Design-justified — Proposal 7 |

### 6.2. Section K (Binder) — validated

| Field | Primary citation | Pack evidence | Status |
|---|---|---|---|
| `functionsGranted` (enter/vary/wording/benefits/premiums/excesses/claims) | Insurance Act s.49A / s.48A; Reg 6.1 def. | UMA-internal (not in broker packs) | Confirmed |
| `holderKind` (NMI / UMA / AFSP) | Reg 6.2(1) | Matrix J enum | Confirmed; **add administrative-FSP value** |
| Classes of business | Reg 6.3(1)(c) | Internal | Confirmed |
| Monetary limits per class | Reg 6.3(1)(c); Reg 6.2 NMI discretion-limit | Internal | Confirmed |
| Underwriting guidelines reference (doc hash) | Reg 6.3(1)(i); 6.2A(2) | Internal | Confirmed |
| Binder-fee structure exists | Reg 6.3(1)(f) (Rand value or calculation basis in agreement) | Internal | Confirmed |
| Review frequency (≥ annual) | Reg 6.3(1)(j); 2017 regs annual-minimum | Internal | Confirmed |
| Association rule — **prohibition** | Reg 6.2(2), 6.2(3) | Compass (cross-UMA conflict question, oblique) | Rewrite as prohibition — Proposal 24 |
| **Pre-entry** 30-day FSCA notification | Reg 6.6(1) | — | **Rename + semantics flip — Proposal 20** |
| 60-day pre-termination notification to Authority | Reg 6.6 | — | **Gap — Proposal 21** |
| Binder-fee cap compliance attestation | Reg 3.21 + 6.4 | — | Confirmed |
| Policyholder disclosure of NMI binder fee | Reg 6.4(5); Reg 3.21 | — | **Gap — Proposal 18** |
| Profit-participation rule (NMI must be false) | Reg 6.4(3)/(4); Reg 3.22 | — | **Gap — Proposal 19** |
| Holder fit-and-proper / governance | Reg 6.3(1)(d); 6.2A | — | **Gap — Proposal 9** |
| Holder PI cover (warranty) | Reg 6.3(1)(q) | — | **Gap — Proposal 10** |
| Data-feed cadence (daily ST / monthly LT) | Reg 6.3(1)(p) | — | **Gap — Proposal 11** |
| Termination period ≥ 90 days | Reg 6.3(1)(s) | — | **Gap — Proposal 12** |
| BCP / curatorship contingency | Reg 6.3(1)(t) | — | **Gap — Proposal 13** |
| Dispute-resolution process | Reg 6.3(1)(r) | — | **Gap — Proposal 14** |
| IP-ownership clause | Reg 6.3(1)(m) | — | **Gap — Proposal 15** |
| Confidentiality / data-security clause | Reg 6.3(1)(l) | — | **Gap — Proposal 16** |
| Transformation / BBBEE procurement measures (LT) | LT Reg 6.3(1) "transformation measures" | — | **Gap — Proposal 17 (scope confirm needed for ST)** |
| UMA multi-insurer-consent attestation | Reg 6.2(5) | — | **Gap — Proposal 22** |
| Claims-authority caps (per-claim / aggregate / refer-up) | Operational, not regulation-mandated | 1 UMA pack (Camargue implicit) | Design-justified (operationalises 6.3(1)(c)) |
| Geographic limits | Commercial | — | Design-justified |

### 6.3. Section F (FICA / KYC) — validated

| Field | Primary citation | Pack evidence | Status |
|---|---|---|---|
| Accountable-institution status + Schedule 1 item (8 vs 12) | FIC Act Schedule 1 Items 8, 12 (post 29 Nov 2022 wording) | 2 packs | **Add item-number — Proposal 26** |
| Client risk rating applied | FIC Act s.42 (RMCP); GN7 ch.4 | 2 packs | Confirmed |
| Sanctions screening result + last-run date | FIC Act s.26A–26C; GN7 §191–198 | 2 packs | Confirmed |
| Sanctions list version (UNSC list snapshot / date) | s.26A; GN7 §194–195 | — | **Gap — Proposal 29** |
| DPIP screening (Sched 3A) + risk outcome | FIC Act s.21F/21G/21H; PCC 51 §1.3, §1.8 | 2 packs (as "PEP") | **Split / rename — Proposal 25** |
| FPPO screening (Sched 3B) + risk outcome | FIC Act s.21F/21G/21H; PCC 51 §1.3, §1.7 | 2 packs (as "PEP") | **Split / rename — Proposal 25** |
| Immediate family / close associate flag | s.21G; PCC 51 §2.7 | — | **Gap — Proposal 25** |
| Source of funds evidence | s.21C; s.21H(b); GN7 §127, §140–145 | 2 packs | Confirmed |
| Beneficial-owner verification evidence (per BO) | s.21B; GN7 §1408, §1453 | — | **Gap — Proposal 27** |
| EDD-applied flag + reason | ss.21F, 21G, 21H; PCC 51 §2.14 | — | **Gap — Proposal 28** |
| Risk-driven CDD refresh date + next trigger | s.21C; GN7 §127–130 | — | **Replace "last FICA review" — Proposal 30** |
| ~~Date of last FICA review~~ | — | — | **Drop (not a FICA primitive) — Proposal 30** |

## 7. Remaining Phase 0 gaps (unverified primary sources)

Before locking the above into schema changes, the following still need primary-text verification:

1. **FAIS Notice 86 of 2018** full text — to confirm supervision regime, 6-year-from-DOFA cap, 24-month RE5 deadline wording.
2. **FAIS Act s.14 current amended text** — to lock the debarment citation.
3. **GLA Act 22 of 2022** — to verify the DPIP→DPEP / FPPO→FPEP rename, and Schedule 3C (Prominent Influential Persons) text. Current Phase 0 citations use DPIP/FPPO terminology from PCC 51 (2021), which pre-dates the rename.
4. **Gazette of 29 November 2022** (Schedule 1 amendments to FIC Act) — to lock the final wording of Items 8 and 12. Phase 0 used Treasury's consultation document, which contains the proposed text.
5. **FIC Revised Guidance Note 7A (Sep 2025)** — likely carries post-GLA language and supersedes parts of GN 7.
6. **GN R1256 of 15 December 2017** — to confirm no binder provisions exist there distinct from R1437/R1438.
7. **Joint Standard 1 of 2024** full text (PA/FSCA Outsourcing) — to lock the `OutsourcingArrangement` proposal.
8. **Original GG 41321 scan of BN 194 (15 December 2017)** — current citations use the Masthead consolidated-to-BN-707-of-2020 republication. Internally consistent but third-party-hosted.
9. **Bryte core commercial-lines intermediary agreement** — public sources only surfaced the narrow Oneplan-Bryte sub-channel. Request directly.
10. **OMI Intermediary Agreement + OMART broker onboarding + any binder template** — all gated behind MyOMInsure portal. Request directly.
11. **Leppard, SHA, Mirabilis, Etana, CIA, Genric** broker packs — all gated. Request directly.
12. **Santam and Hollard updated 2025 packs** — original desk check in section-A matrix should be re-validated against the latest versions before v1.0.

## 8. Schema change proposals (numbered, no edits made this pass)

The proposals referenced above are consolidated here. Not implemented — surfacing for review per instruction.

**BN 194 (Section D):** 1. Per-product experience record; 2. Split Category / sub-category / class-of-business; 3. CPD activity detail; 4. CPD reduction record; 5. Insolvency/liquidation/business-rescue status; 6. Training completion + recording dates; 7. Evidence-retention pointer + retention-expiry; 8. Per-product first-authorisation date array.

**Insurance Regs Part 6 (Section K):** 9. Holder fit-and-proper/governance; 10. Holder PI cover; 11. Data-feed cadence; 12. Termination period ≥ 90 days + validator; 13. BCP/curatorship contingency; 14. Dispute-resolution process; 15. IP-ownership clause; 16. Confidentiality/data-security clause; 17. Transformation/BBBEE measures; 18. Policyholder disclosure of NMI binder fee; 19. Profit-participation by holderKind (validator); 20. Rename to `fscaPreEntryNotification` with pre-entry semantics; 21. 60-day pre-termination notification to Authority; 22. UMA multi-insurer-consent attestation + list; 23. Insurer's right-of-direct-policyholder-communication attestation; 24. `sameBusinessAssociationExists` MUST-be-false + enum extension.

**FIC Act + guidance (Section F):** 25. Split PEP into DPIP / FPPO / family-or-associate (rename to DPEP/FPEP subject to GLA primary-source check); 26. Schedule 1 item number; 27. Beneficial-owner verification evidence; 28. EDD-applied flag + reason; 29. TFS list version ID; 30. Drop "last FICA review" in favour of risk-driven CDD refresh + next trigger.

**Pack-driven (Sections A–M):** 31. FSP role in relationship enum; 32. Prior-terminations / prior-applications disclosure triad; 33. Credit-agency type + guarantee block; 34. PSP status (Income Tax Act s.23(k)); 35. Prospective-volume forecast (optional); 36. Other-insurer % split + top-3 insurers placed with; 37. UMA party + UMA processor KI fields on appointments; 38. List of insurers-of-record per UMA facility; 39. Product-specific training undertaking attestation; 40. Previous trading names / previous agencies history; 41. PI policy scope (directors-only vs all-staff); 42. Marketing-consent on client base; 43. Banker-change history (prior 2 years); 44. FIA membership number.

**SAUMA Code:** 45. Insurer-disclosure-at-binding attestation; 46. Management-contract-cancellation notification undertaking; 47. Scope-limitation attestation; 48. TCF six-outcomes attestation.

**Entity proposal:** 49. New `OutsourcingArrangement` entity (distinct from `Binder`), governed by Joint Standard 1 of 2024 — pending primary-source verification.

## 9. Sources and provenance

**Primary text reached and cited:**

- BN 194 of 2017 consolidated to BN 707 of 26 June 2020 (Masthead mirror — internally consistent amendment markers verified)
- Long-Term Insurance Regulations Part 3C (Regs 3.20–3.22) and Part 6 (Regs 6.1–6.6) via source.acts.co.za
- Short-Term Insurance Regulations Part 6 via source.acts.co.za
- Insurance Act 18 of 2017 (gov.za)
- FIC Act 38 of 2001 original gazette (gov.za)
- FIC Guidance Note 7 — October 2017 (fic.gov.za)
- FIC PCC 51 — December 2021, DPIP/FPPO guidance (fic.gov.za)
- National Treasury Schedule 1 Consultation Document (treasury.gov.za)
- FIC PCC 53 (RMCPs); FIC TFS Manual October 2023

**Broker packs analysed (new this pass):**

- Old Mutual Insure: Agency Application Form (8 sections); PSP Affidavit; FAIS COI Policy; Regulatory Disclosure — all on oldmutual.co.za
- Bryte: FAIS Disclosure; Forms page; Oneplan-Bryte sub-channel registration (broker.oneplan.co.za); core commercial pack not publicly available
- Compass Insurance Broker Application Form (compass.co.za/pdf/)
- Camargue Underwriting Managers Broker Application Form 2021 (camargueum.co.za)
- SAUMA Code of Conduct (HICSA mirror)

**Packs carried forward from original matrix (unchanged this pass):** Hollard, Santam, Lloyd's SA.

**Known-gated packs (requested for future passes):** OMI Intermediary Agreement, OMART, Bryte core, Leppard, SHA, Mirabilis, Etana, CIA, Genric.

---

## 10. Primary-source update — 2026-04-17 (second pass)

A follow-up research sweep on the eight chaseable gaps from §7 above. Five are now resolved against primary text; three remain gated; one is retracted as non-existent. Three items in §§2, 3 and 6 are corrected below based on primary wording.

### 10.1. Retractions and corrections

**(a) Proposal #4 citation — correction.** §3.1 and §6.1 cite s.32(3)(d) for the permitted list of CPD-reduction reasons. Primary text places the reasons at **BN 194 s.34(1)(a)–(c)** (maternity/paternity/adoption leave; long-term illness or disability; caring for a family member with same). s.32(3)(d) is the *recordkeeping obligation* — the FSP must "record the dates of, reasons for and retain supporting evidence for any decision of the FSP to reduce CPD requirements in accordance with section 34". Proposal #4 citation should read: "reasons — BN 194 s.34(1)(a)–(c); recordkeeping — s.32(3)(d)".

**(b) Schedule 1 Item 8 carve-outs — retraction.** §3.3 and §6.3 characterise Item 8 as applying to long-term / life brokers in-scope classes (Life Annuities / Individual Investments / Income Drawdown). This came from Treasury's pre-gazette Consultation Document. The final gazetted wording (**GG 47596, GN 2800, 29 November 2022**, effective 19 December 2022) is:

> "A person who carries on a 'life insurance business' as defined in the Insurance Act, 2017 (Act 18 of 2017), but excludes reinsurance business as defined in that Act."

Only reinsurance is carved out. There are no product-class carve-outs. Proposal #26 citation should read: "Items 8 and 12 per GG 47596, GN 2800, 29 Nov 2022, effective 19 December 2022".

**(c) "GN R1256" reference — retraction.** §2.1 of Phase 0 references "GN R1256 of 15 December 2017 (Insurance Act Regulations)". No such instrument was located in primary indices, SAFLII, LawLibrary, Justice or Treasury. The 15 December 2017 insurance-regulation cluster is:

- **GG 41329 / GN 1433** — ST PPRs
- **GG 41321 / GN 1407** — LT PPRs
- **GG 41334 / GN 1437 and GN 1438** — binder-regs amendments to R.1492 (LT) and R.1493 (ST)

**GG 41388 (18 January 2018)** carries the **Insurance Act 18/2017 itself**. Additionally, s.72 of the Insurance Act is the **repeal** section, not a regulation-making power — Prudential and Conduct Standards flow from Insurance Act s.70 and FSR Act 9/2017 Chapter 7.

Retract the "R1256" reference and read §2.1 as: "Binder arrangements live in Part 6 of GN R1492 (LT) and GN R1493 (ST), both as amended by GN R1437/R1438 (GG 41334, 15 December 2017). Remuneration caps are in Part 3C (Regs 3.19–3.22)."

### 10.2. Primary-verified citations (new this pass)

**FAIS Act 37/2002 s.14 (debarment)** — verified via FAIS Ombud republication of the Sabinet Netlaw consolidation (print date 25 June 2018), incorporating the substitution by FSR Act 9/2017 s.290 effective 1 April 2018. Citation pattern: "FAIS Act 37/2002 s.14 as substituted by FSR Act 9/2017 s.290 w.e.f. 1 April 2018".

Operative subsections:
- s.14(1)(a) — mandatory debarment duty where the FSP is satisfied the person has contravened FAIS in a material manner or no longer meets s.13(2)(a) fit-and-proper requirements.
- s.14(5) — six-month commencement window after a person ceases to be a representative.
- s.14(7) verbatim: "that register must be published on the web site of the Authority, or by means of any other appropriate public media."
- s.14(9) — re-authorisation bar per s.13(1)(b)(ii).
- Review channel — FSR Act Ch.15 (s.14(3)(c)(ii)–(iii)); the right of review is not stated in s.14 itself.

**General Laws (AML/CFT) Amendment Act 22/2022** — verified via GG 47815 (29 December 2022). Operative sections commenced 31 December 2022 per Proclamation 109, GG 47805.

- s.25 amends FIC Act s.21F: retitled "Foreign politically exposed person" (convention: FPEP).
- s.26 amends FIC Act s.21G: retitled "Domestic politically exposed person and prominent influential person" (DPEP + PIP as separate categories).
- s.27 amends FIC Act s.21H: applies to immediate family members and known close associates of FPEPs, DPEPs, and PIPs.
- s.53 inserts **Schedule 3C — Prominent Influential Person**: "an individual who holds, or has held at any time in the preceding 12 months, the position of — chairperson of the board of directors; chairperson of the audit committee; executive officer; or chief financial officer, of a company … if the company provides goods or services to an organ of state and the annual transactional value … exceeds an amount determined by the Minister by notice in the Gazette."

**PIP is a new, separate category**, not a rename of DPIP. DPIP → DPEP (same subject, renamed). PIP is a third category covering private-sector executives of state-contracting companies above a ministerial threshold. Proposal #25 must model DPEP + FPEP + PIP as three distinct screenings plus the family/associate flag.

**FIC Act Schedule 1 amendments** — verified via GG 47596, GN 2800, 29 November 2022, effective 19 December 2022. See §10.1(b) above for Item 8 verbatim. Item 12 verbatim:

> "A person who carries on the business of a financial services provider requiring authorisation in terms of the Financial Advisory and Intermediary Services Act, 2002 (Act 37 of 2002), to provide advice or intermediary services in respect of the investment of any financial product (but excluding a non-life insurance policy, reinsurance business as defined in the Insurance Act, 2017 (Act 18 of 2017) and the business of a medical scheme as defined in section 1(1) of the Medical Schemes Act, 1998 (Act 131 of 1998))."

Item 12's exclusions are non-life insurance, reinsurance, and medical schemes — not "Insurance Act class descriptors" as Phase 0 §3.3 characterised.

**Joint Standard 1 of 2024 (PA + FSCA — Outsourcing by Insurers)** — verified via primary PDF on resbank.co.za. Effective 1 December 2024. Repeals Prudential Standard GOI 5 (JS s.12). Legislative basis: FSR Act 9/2017 s.107 read with ss.105, 106, 108(1)(k).

Key content:
- s.2 — "material function" definition; no stand-alone definition of "outsourcing" (takes FSR Act / Insurance Act assigned meaning).
- s.3.2 — applies only to outsourcing of material functions.
- s.5.7(b) verbatim: "not result in any function or activity in respect of which commission or a binder fee is payable being remunerated again." **This is an anti-double-dipping rule, not a wholesale binder carve-out.** A UMA can hold both a binder (Reg 6) and a material outsourcing (JS 1/2024); the same activity cannot be paid twice.
- s.5.8 — non-delegation: "An insurer retains responsibility and accountability for all regulatory obligations relating to a function or activity, whether or not such function or activity is outsourced."
- s.7.2 — senior-management and control-functions are automatic material-function carveins.
- s.7.5(d) — service-provider key persons must meet Prudential Standard GOI 4 fit-and-proper.
- s.8.1 — 30-day pre-entry notice to the Authorities.
- s.9.1 — 20-item mandatory contents of an outsourcing agreement (parallel but broader than Reg 6.3(1) for binders): duration, service level, risk controls, remuneration, reporting, monitoring, reviews, data-access, confidentiality, sub-contracting, IP, BCP, inspection access for insurer and Authorities, termination triggers, indemnity, warranties/insurance, dispute resolution, run-off.
- s.10.6 — 7-day post-termination notification.
- s.11.3 — pre-existing arrangements have 24 months or on renewal/renegotiation, whichever first.

**Proposal #49 (`OutsourcingArrangement` entity) is justified by actual content**, not merely by the Standard's existence. Distinct contractual-content list, distinct notification regime, distinct materiality gate, distinct F&P flow-through, distinct repeal lineage. s.5.7(b) *presupposes* `OutsourcingArrangement` and `Binder` are separately modelled — the anti-double-dipping rule cannot be stated otherwise. Proposal #49 recommended to **v0.2**.

### 10.3. Still-outstanding primary sources

- **FAIS Notice 86/2018** — FSCA URL still 404. 2-year RE5 deadline, 6-year DOFA cap, and written supervision-agreement requirement remain secondary-sourced (Skillfully, Moonstone). Need Sabinet / Greg's Gazette paid retrieval or direct request to FSCA Legal.
- **FIC Revised Guidance Note 7A (1 September 2025)** — fic.gov.za blocks the research environment at TCP level. Secondary sources consistent on effective date and DPEP/FPEP/PIP terminology; specific insurance-sector paragraphs not primary-verified.
- **Original GG 41321 scan of BN 194** — not reachable from public sources. Masthead and Moonstone/Sabinet consolidations both incorporate BN 707/2020. **BN 194 s.40(1)(a)(i) was substituted by BN 707/2020**; pre-26-June-2020 wording is not in either consolidation.

Items (2), (3), (4), (7) resolved this pass. Item (6) retracted (see §10.1(c)). Items (9)–(12) (gated packs) remain direct-request only.
