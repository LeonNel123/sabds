# ADR-007: OutsourcingArrangement entity

**Status:** Accepted
**Date:** 2026-04-17
**Deciders:** SABDS custodian

## Context

Short-term and long-term insurers in SA routinely outsource functions to third parties, including to UMAs. Until 30 November 2024, insurer outsourcing was governed by Prudential Standard GOI 5 ("Outsourcing by Insurers"). GOI 5 was repealed and replaced by **Joint Standard 1 of 2024 (PA + FSCA — Outsourcing by Insurers)**, issued under FSR Act 9 of 2017 s. 107 read with ss. 105, 106 and 108(1)(k), effective 1 December 2024. The Joint Standard applies to "outsourcing of material functions" (s. 3.2).

Binder arrangements under Part 6 of the LT and ST Insurance Regulations (GN R1492 and GN R1493, both as amended by GN R1437/R1438 of 15 December 2017) are a separate, older regime. Both coexist: a UMA commonly holds **both** a binder and an outsourcing arrangement with the same insurer. The Joint Standard's s. 5.7(b) — "not result in any function or activity in respect of which commission or a binder fee is payable being remunerated again" — is an **anti-double-dipping rule** that presupposes the two regimes operate in parallel, not a wholesale binder carve-out from outsourcing.

Phase 0 validation (`docs/scope/empirical-scope-check.md` §10.2; `docs/scope/proposal-triage-v0.2.md` item #49) primary-verified the Joint Standard text and recommended `OutsourcingArrangement` as a v0.2 entity on the strength of its actual content. This ADR records that decision.

## Decision

1. **`OutsourcingArrangement` is a distinct SABDS entity** alongside `Broker`, `UMA`, `Insurer`, `Person`, `Appointment`, `Binder` and `Credential`.

2. **URN namespace:** `urn:sabds:outsourcing:{insurerFsp}:{serviceProviderFsp}:{yyyymmdd}` — parallel in structure to the Binder URN format. `outsourcing` is a new namespace token added to `common.json#/$defs/SabdsUrn`.

3. **Scope:** the entity records only arrangements that fall within JS 1/2024 s. 3.2 — "outsourcing of material functions" as defined in s. 2 of the Joint Standard. Incidental supplier relationships and non-material support services are out of scope for SABDS.

4. **Service provider typing:** `serviceProviderUrn` is typed as a `SabdsUrn` and may resolve to a broker URN, a UMA URN, or (in edge cases) an insurer URN. In practice, the typical service provider is a UMA or an administrative FSP. Where the arrangement relates to senior management or control functions per JS 1/2024 s. 7.2 — which automatically classifies these as material — the service provider is usually an established SABDS counterparty the insurer has independent governance over.

5. **Relationship to `Binder`:** orthogonal but coupled. A conformance invariant enforces JS 1/2024 s. 5.7(b): for any (insurer, service provider) pair, remuneration under an `OutsourcingArrangement` may not cover any function for which a binder fee is separately payable under the matching `Binder`. This is a relational rule across records and belongs in the conformance suite (ADR-005), not in JSON Schema itself.

## Rationale

Four concrete content differences make a distinct entity the faithful representation, rather than a discriminator on `Binder`.

1. **Distinct mandatory-contents list.** JS 1/2024 s. 9.1 enumerates a 20-item list of mandatory outsourcing-agreement contents: duration; service level; risk controls; Rand value of remuneration or calculation basis; reporting cadence; monitoring; periodic reviews; data-access (including access to policyholder-monitoring data); confidentiality / privacy / data security; sub-contracting; IP ownership; BCP including SP curatorship / insolvency continuity; inspection access for insurer **and the Authorities**; termination triggers; indemnity / liability; warranties / insurance; dispute resolution; reasonable termination / run-off. Reg 6.3(1) for binders enumerates a similar-length but substantively different list. The two lists overlap on perhaps a quarter of items and diverge on the rest.

2. **Distinct notification regime.**
   - Binder (Reg 6.6(1)): 30-day pre-entry notice to FSCA only.
   - Outsourcing (JS 1/2024 s. 8.1): 30-day pre-entry notice to **both PA and FSCA**.
   - Binder pre-termination: 60 days (Reg 6.6).
   - Outsourcing post-termination: 7 days (JS 1/2024 s. 10.6).

   These cannot be bundled into a single notification field without losing regulatory fidelity.

3. **Distinct materiality gate.** JS 1/2024 s. 7.2 automatically classifies senior management and control functions as material. Binder has no equivalent automatic-classification rule — the binder functions list (Insurance Act ss. 48A/49A) is fixed, and the contract is regulated regardless of materiality.

4. **Distinct fit-and-proper flow-through.** JS 1/2024 s. 7.5(d) requires service-provider key persons to meet **Prudential Standard GOI 4** (Fitness and Propriety of Key Persons of Insurers). Binder holders rely on **FAIS fit-and-proper** (BN 194 of 2017). GOI 4 and BN 194 are related but not identical standards, addressing different regulatory cohorts.

The anti-double-dipping rule in JS 1/2024 s. 5.7(b) by its wording presupposes that Binder and OutsourcingArrangement are separately modelled siblings — "the same function … payable being remunerated again" requires two distinct payable-fee structures to reason about, which a single merged entity would collapse.

## Consequences

**Positive:**
- The parallel Binder + Outsourcing regulatory architecture is faithfully represented in the SABDS data model.
- The s. 5.7(b) anti-double-dipping rule is expressible as a clear cross-record conformance invariant.
- UMAs gain a canonical place to record non-binder-but-material delegated functions — matches the real-world picture in which most UMAs hold both a binder and an outsourcing arrangement.
- The shared-`$defs` strategy from ADR-006 extends naturally: outsourcing service providers are typically UMAs or brokers, so the reusable `LegalEntity` / `FspRegistration` / `Ownership` types in `common.json` apply without further refactor.
- PA + FSCA dual-notification duties have a clean audit trail.

**Negative:**
- Adds a fourth relationship entity (alongside `Appointment`, `Binder`, `Credential`). Mental-model weight grows.
- The anti-double-dipping conformance rule is relational and cross-record — cannot be checked from a single-record validator. The conformance-suite burden grows.
- `serviceProviderUrn` is loosely typed (any `SabdsUrn`). A conformance rule constrains it in practice; implementers may accept URNs that don't make regulatory sense unless the rule runs.
- The post-termination notification timing divergence (60-day binder pre-termination vs. 7-day outsourcing post-termination) is a trap for schema users who don't read carefully — callouts in the schema description fields are needed.

**Follow-up work required:**

1. Add `outsourcing` to the `SabdsUrn` regex in `common.json#/$defs/SabdsUrn`. Open-enum-style addition under Charter §6.2.
2. Draft `outsourcing.json` root schema covering:
   - JS 1/2024 s. 9.1 20-item mandatory-contents list (as structured fields where possible; as document-hash references where the content is free-form).
   - s. 8.1 pre-entry notification dates (PA, FSCA) and s. 10.6 post-termination notification date.
   - s. 7.2 materiality declaration (automatic vs. assessed).
   - s. 7.5(d) GOI 4 fit-and-proper attestation for service-provider key persons.
   - s. 5.8 non-delegation acknowledgement by the insurer.
   - s. 11.3 transitional / renewal date tracking (24-month or on-renewal compliance window).
3. Conformance-suite entries:
   - (a) Anti-double-dipping: across `Binder` ⟷ `OutsourcingArrangement` for the same (insurer, service provider) pair.
   - (b) PA + FSCA dual-notification presence for material outsourcings.
   - (c) Materiality-gate auto-inclusion for senior-management and control-function arrangements per s. 7.2.
4. Update `docs/scope/proposal-triage-v0.2.md` item #49 to mark it as "Accepted via ADR-007".
5. When `uma.json` is drafted under ADR-006 follow-ups, include an outsourcing-history array on the UMA alongside the binder-history array.
6. When the next PRD revision lands, update Section 6 ("High-level data model") to list `OutsourcingArrangement` as a root entity and to reflect UMA as distinct (ADR-006). Commit message prefix `prd:` per CLAUDE.md.

## Alternatives considered

- **Outsourcing as a flag on `Binder`.** Rejected — the content list, notification regime, materiality gate, and F&P flow-through all diverge; a merged entity would misrepresent at least three of the four dimensions.
- **Omit outsourcing from SABDS and treat it as insurer-internal.** Rejected — the service provider is often a UMA (a SABDS counterparty), and the notification and governance regime directly touches SABDS counterparty relationships. Omitting it would leave a regulatory-fact gap exactly where SABDS is designed to close them.
- **Defer to v0.3 pending further verification of JS 1/2024.** Rejected — the Joint Standard's primary text was obtained and verified in the Phase 0 second pass (`empirical-scope-check.md` §10.2); the standard has been in force since 1 December 2024 and its content base is stable.
- **Represent outsourcing as a generic "ServiceAgreement" umbrella.** Rejected — risks scope creep into a general-purpose contract registry, which PRD §15 explicitly lists as out of scope for SABDS.

## References

- ADR-002 (dual-identifier model; URN namespace design)
- ADR-005 (conformance suite; home for cross-entity invariants)
- ADR-006 (UMA as distinct entity; typical outsourcing service provider)
- Joint Standard 1 of 2024 — Outsourcing by Insurers (PA + FSCA), effective 1 December 2024
- FSR Act 9 of 2017 ss. 105, 106, 107, 108(1)(k) (standard-making power)
- Prudential Standard GOI 4 — Fitness and Propriety of Key Persons of Insurers (referenced via JS 1/2024 s. 7.5(d))
- Prudential Standard GOI 5 — Outsourcing by Insurers (repealed by JS 1/2024 s. 12 w.e.f. 1 December 2024)
- Insurance Regulations Part 6 — parallel regime for binders (LT Reg 6.1–6.6; ST Reg 6.1–6.6, both GN R1492/R1493 as amended by GN R1437/R1438, 15 December 2017)
- `docs/scope/empirical-scope-check.md` §10.2 (primary-verified JS 1/2024 content)
- `docs/scope/proposal-triage-v0.2.md` item #49
