# Proposal triage — Phase 0 → v0.2

**Status:** Draft, 2026-04-17
**Branch:** `scope/phase-0-validation`
**Scope:** Triage of the 48 field proposals and 1 entity proposal (49 items total) surfaced in the Phase 0 validation results (`empirical-scope-check.md` §8), revised in light of the primary-source update (`empirical-scope-check.md` §10).

> **Post-v0.2.0 status (2026-04-18):** This document records the *triage decision* for each proposal at Phase 0. For the *delivered* status of each item against the v0.2.0 release, see `docs/releases/v0.2.md`. The v0.2 target items were all landed during the v0.2 release cycle; Defer v1.0 items that depend on entities or conformance-suite work remain deferred.

## Dispositions

- **v0.2** — land in the next minor release. Additive under Charter §6.2 (or free-to-rename pre-1.0). Has a primary-source citation or a load-bearing design justification.
- **Defer v1.0** — land before v1.0 freeze but not in v0.2. Either depends on an entity that doesn't exist yet (Person, UMA, OutsourcingArrangement), depends on a decision that isn't taken yet (Person URN salt algorithm), or has a regulatory citation that still needs primary verification.
- **Defer v2.0+** — needs cryptographic infrastructure beyond core JSON Schema (selective disclosure, zero-knowledge proofs).
- **Reject (core)** — commercial-but-not-regulatory AND not universal. Belongs in a future insurer-specific or UMA-specific extension registry, not the core schema.

## Principles applied

1. **Primary citation in hand** is the default gate for v0.2. Secondary-only citations push to Defer v1.0 pending primary verification.
2. **Depends-on-missing-entity** (Person / UMA / OutsourcingArrangement) pushes to Defer v1.0 unless the field can live on an existing entity as a sub-structure (e.g. BO-verification evidence inside `broker.ownership.beneficialOwners`).
3. **Additive under Charter §6.2** is preferred over rename-in-place even pre-1.0, so v1.x backwards-compat promises are easier to honour later. Where a rename is unavoidable (e.g. #20, #30), add the new field first and retire the mis-named one in the same release.
4. **Universality across SA broker-insurer-UMA relationships** is the core-vs-extension test. A field that is specific to one insurer's operating model (OMI's credit-agency guarantee block, for example) is an extension, not core.

## Triage table

| # | Proposal | Citation | Target entity | Disposition | Rationale |
|---|---|---|---|---|---|
| 1 | Per-product experience record | BN 194 ss.14–21, Annexure One; s.16 (5-yr lapsing) | Person | **Defer v1.0** | Needs Person entity |
| 2 | Split Category / sub-category / class-of-business | BN 194 s.26 Table A; s.29(2); Annexure Four | Broker + Person | **v0.2** | Additive on broker.json `fspRegistration.authorisedCategories`; corrects conflation |
| 3 | CPD activity detail | BN 194 s.32(3)(c), (e) | Person | **Defer v1.0** | Needs Person entity |
| 4 | CPD reduction record | BN 194 s.34(1)(a)–(c) (reasons); s.32(3)(d) (recordkeeping) | Person | **Defer v1.0** | Needs Person entity. Citation corrected per §10.1(a) of scope check. |
| 5 | Insolvency / liquidation / business-rescue status for Reps | BN 194 s.40(1)(a)(i)–(iii); s.40(1)(a)(i) substituted by BN 707/2020 | Person | **Defer v1.0** | Needs Person entity |
| 6 | Training completion + recording dates (15-day rule) | BN 194 s.30(a) | Person | **Defer v1.0** | Needs Person entity |
| 7 | Evidence-retention pointer + retention-expiry | BN 194 ss.30(b), 32(3)(e) | common.json type | **Defer v1.0** | Define a shared `EvidenceReference` type in common.json once Person lands |
| 8 | Per-product first-authorisation date (array) | BN 194 s.52(16) | Person | **Defer v1.0** | Needs Person entity |
| 9 | Holder fit-and-proper / governance attestation | Insurance Regs Part 6 Reg 6.3(1)(d); 6.2A | Binder | **v0.2** | Additive |
| 10 | Holder PI cover warranty | Insurance Regs Reg 6.3(1)(q) | Binder | **v0.2** | Additive |
| 11 | Data-feed cadence (daily ST / monthly LT funeral/assistance) | Insurance Regs Reg 6.3(1)(p) | Binder | **v0.2** | Additive |
| 12 | Termination period ≥ 90 days + validator | Insurance Regs Reg 6.3(1)(s) | Binder | **v0.2** | Additive; JSON Schema `minimum: 90` on existing `terminationNoticePeriodDays` idea |
| 13 | BCP / curatorship contingency | Insurance Regs Reg 6.3(1)(t) | Binder | **v0.2** | Additive |
| 14 | Dispute-resolution process | Insurance Regs Reg 6.3(1)(r) | Binder | **v0.2** | Additive |
| 15 | IP-ownership clause | Insurance Regs Reg 6.3(1)(m) | Binder | **v0.2** | Additive |
| 16 | Confidentiality / data-security clause | Insurance Regs Reg 6.3(1)(l) | Binder | **v0.2** | Additive |
| 17 | Transformation / BBBEE procurement measures | LT Regs Reg 6.3(1) "transformation measures" sub-para; ST confirm needed | Binder | **Defer v1.0** | Need ST-side primary-text confirmation before making it universal across ST and LT |
| 18 | Policyholder disclosure of NMI binder fee | Insurance Regs Reg 6.4(5); Reg 3.21 | Binder | **v0.2** | Additive; mandatory for NMI holders |
| 19 | Profit-participation rule by `holderKind` (validator) | Insurance Regs Reg 6.4(3)/(4); Reg 3.22 | Binder | **v0.2** | JSON Schema `if/then` on existing `profitShareArrangementExists` |
| 20 | `fscaPreEntryNotification` (rename `fscaNotification.thirtyDayNotification*`) | Insurance Regs Reg 6.6(1) | Binder | **v0.2** | Add new field; retire mis-named field (pre-1.0, so free; still prefer add-then-remove in one release) |
| 21 | 60-day pre-termination notification | Insurance Regs Reg 6.6 | Binder | **v0.2** | Additive |
| 22 | UMA multi-insurer-consent attestation + list | Insurance Regs Reg 6.2(5) | Binder (holderKind = UMA) | **v0.2** | Additive; depends on UMA entity (confirmed distinct, pending ADR-006) |
| 23 | Insurer's right of direct policyholder communication | Insurance Regs Reg 6.3 (prohibition-on-exclusion) | Binder | **v0.2** | Additive |
| 24 | `sameBusinessAssociationExists` MUST-be-false + enum extension | Insurance Regs Reg 6.2(2), 6.2(3) | Binder | **v0.2** | Critical — disclosure alone does not satisfy the regulation |
| 25 | Split PEP → DPEP + FPEP + PIP + family/associate | FIC Act ss.21F/21G/21H as amended by GLA 22/2022 ss.25–27; Schedule 3C inserted by GLA 22/2022 s.53 | Broker kycStatus; BO; Directors | **v0.2** | Primary-verified this pass. **PIP is a new third category** (state-contracting-company executives) — not a rename. |
| 26 | Schedule 1 item number (Item 8 vs Item 12) | FIC Act Schedule 1 Items 8, 12 per GG 47596, GN 2800, 29 Nov 2022, eff. 19 Dec 2022 | Broker kycStatus | **v0.2** | Additive. Item 8 carves only reinsurance (Phase 0 correction — see scope check §10.1(b)) |
| 27 | Beneficial-owner verification evidence (per BO) | FIC Act s.21B; FIC GN 7 §1408, §1453 | Broker.ownership.beneficialOwners | **v0.2** | Sub-field on existing array; does not require Person |
| 28 | EDD-applied flag + reason | FIC Act ss.21F, 21G, 21H; FIC PCC 51 §2.14 | Broker kycStatus | **v0.2** | Additive |
| 29 | TFS sanctions list version / list-date | FIC Act s.26A; FIC GN 7 §194–195 | Broker kycStatus.sanctionsScreening | **v0.2** | Additive |
| 30 | Risk-driven CDD refresh + next trigger; drop `lastReviewDate` | FIC Act s.21C; FIC GN 7 §127–130 | Broker kycStatus | **v0.2** | Add new fields + remove old (pre-1.0, free) |
| 31 | FSP role in relationship enum | OMI pack (document routing); no regulatory citation | Appointment | **Defer v1.0** | Partially redundant with existing `relationshipType`; consolidate or keep both — needs design decision |
| 32 | Prior-terminations / prior-applications triad | OMI, Compass, Camargue packs; no regulatory citation | — | **Reject (core)** | Commercial DD; insurer-specific. Extension. |
| 33 | Credit-agency type + guarantee block | OMI pack only; no regulatory citation | — | **Reject (core)** | OMI-specific. Extension. |
| 34 | PSP status (Income Tax Act s.23(k) / Fourth Schedule) | Income Tax Act 58/1962 s.23(k); Fourth Schedule para 11A | — | **Defer v1.0** | SA-universal tax treatment, but needs a confirmed use-case for cross-counterparty sharing rather than internal payroll. Question for v0.3 scope. |
| 35 | Prospective-volume forecast | OMI pack only; no regulatory citation | — | **Reject (core)** | Commercial; insurer-specific. Extension. |
| 36 | Other-insurer % split + top-3 insurers | OMI, Compass, Camargue packs; no regulatory citation | — | **Reject (core)** | Commercially sensitive (book composition); ADR-004-adjacent. Extension. |
| 37 | UMA party + UMA processor KI on appointments | Compass three-party pack; aligned with UMA-is-distinct-entity | Appointment | **v0.2** | Uses `tripartiteParties` pattern already in appointment.json |
| 38 | List of insurers-of-record per UMA facility | Camargue pack; Insurance Regs Reg 6.2(5) (multi-insurer with consent) | UMA (future) | **Defer v1.0** | Depends on UMA entity / ADR-006 |
| 39 | Product-specific training undertaking (UMA-set) | BN 194 s.29(1)(b) + Camargue pack | Appointment + Person | **Defer v1.0** | Needs Person entity |
| 40 | Previous trading names / previous agencies history | Compass, Camargue packs; no regulatory citation | — | **Reject (core)** | Commercial DD; extension. |
| 41 | PI policy scope (directors-only vs all-staff) | Compass pack; FSCA BN 123/2009 (PI min); BN 194 implied | Broker.professionalIndemnity items | **v0.2** | Additive; regulatory-adjacent |
| 42 | Marketing-consent on client base | OMI pack; no regulatory citation | — | **Reject (core)** | Commercial; insurer-specific direct-mail. Extension. |
| 43 | Banker-change history (prior 2 years) | Compass pack; no regulatory citation | — | **Reject (core)** | Commercial AML/credit fact; extension. |
| 44 | FIA membership number | OMI + multiple packs; no regulatory citation (FIA is voluntary trade body) | — | **Reject (core)** | Not universal; extension. |
| 45 | Insurer-disclosure-at-binding attestation (UMA) | SAUMA Code item 3 | UMA (future) | **Defer v1.0** | Depends on UMA entity |
| 46 | Management-contract-cancellation notification undertaking (UMA) | SAUMA Code item 4 | UMA (future) | **Defer v1.0** | Depends on UMA entity |
| 47 | Scope-limitation attestation (UMA) | SAUMA Code item 11 | UMA (future) | **Defer v1.0** | Depends on UMA entity |
| 48 | TCF six-outcomes compliance attestation | SAUMA Code item 12; PPR broader applicability | Broker + UMA (future) | **v0.2** | Additive on broker.operationalCapabilities; extend to UMA when landed |
| 49 | **New entity: `OutsourcingArrangement`** | Joint Standard 1/2024 ss.2, 3.2, 5.7(b), 5.8, 7.2, 7.5(d), 8.1, 9.1, 10.6, 11, 12 (primary-verified) | new entity | **v0.2** | Justified by content (distinct contractual list, notification regime, materiality gate, F&P flow-through, repeal lineage); s.5.7(b) presupposes Binder and OutsourcingArrangement are siblings |

## Summary counts

- **v0.2:** 27 items — 1 entity (#49) + 26 fields (#2, 9, 10, 11, 12, 13, 14, 15, 16, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 37, 41, 48).
- **Defer v1.0:** 14 items — #1, 3, 4, 5, 6, 7, 8, 17, 31, 34, 38, 39, 45, 46, 47. Most gated on Person entity (9 items), UMA entity (4 items), ST-side regulation confirmation (1), or design-decision (2).
- **Defer v2.0+:** 0 items in this triage. (The `confidentialTermsCommitment` placeholder landed in the prior pass and is aimed at v2.x; out of scope here.)
- **Reject (core):** 8 items — #32, 33, 35, 36, 40, 42, 43, 44. All commercial-not-regulatory and insurer- or pack-specific. Each is a candidate for a future insurer-specific extension registry, not the core schema.

**Cumulative: 27 + 14 + 0 + 8 = 49.**

## Dependencies for v0.2 landing

Before any v0.2 schema commits:

1. **ADR-006 — UMA entity modelling** (confirmed distinct from Broker). Unlocks proposal #22 partially, #38, #45, #46, #47 (though those are Defer v1.0 by this triage, ADR-006 is still a prerequisite for the Defer-v1.0 work). Also unlocks Binder.holderUrn typing.
2. **ADR-007 — Outsourcing entity** — decision doc for Proposal #49. Scope, fields, relation to Binder.
3. **Audit clarification #3 — Person URN salted-hash algorithm** — remains unresolved. Blocks all Person-dependent Defer-v1.0 work (9 items).

## Followable actions outside the schema

- **Direct requests for gated material** (not v0.2 but blocks later verification work):
  - FSCA Legal for the FAIS Notice 86 of 2018 PDF
  - FIC for insurance-sector paragraphs of Revised GN 7A
  - Sabinet / Greg's Gazette for the original GG 41321 scan of BN 194 (to recover pre-BN-707/2020 s.40(1)(a)(i) wording)
  - OMI, Bryte, Leppard, SHA, Mirabilis, Etana, CIA, Genric directly for their gated broker packs
