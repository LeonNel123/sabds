# ADR-006: UMA entity modelling

**Status:** Accepted
**Date:** 2026-04-17
**Deciders:** SABDS custodian

## Context

An Underwriting Management Agency (UMA) is a specialist intermediary that has been granted binder and/or outsourcing authority by an insurer to perform delegated underwriting functions on the insurer's behalf — quoting and accepting risks, determining premiums and wordings within agreed parameters, settling or rejecting claims, and managing a niche book of business. The UMA does not carry insurance risk; the licensed insurer behind it does. UMAs are regulated as FSPs under FAIS and as binder holders under Part 6 of the LT and ST Insurance Regulations (GN R1492 and GN R1493, as amended by GN R1437 and GN R1438 of 15 December 2017). Most UMAs are members of SAUMA and bound by its Code of Conduct.

ADR-002 already allocated `urn:sabds:uma:ZA:fsp:{fspNumber}` as a distinct URN namespace, separate from `urn:sabds:broker:...` and `urn:sabds:insurer:...`. The v0.1 README status table, however, hedged: *"Probably a Broker subtype, not separate."* This ADR resolves the inconsistency.

A UMA and a Broker are both FSPs and therefore share a substantial surface of regulatory facts (FSP number, category, authorised classes, KIs and Reps, PI cover, FICA/KYC status, banking, BEE, financial stability, operational attestations, legal-entity identity). They also differ regulatorily in ways that cannot be expressed as a per-record role-flag:

- **Reg 6.2(1)** names "underwriting manager" as a distinct binder-holder category, separate from "non-mandated intermediary" and "administrative FSP".
- **Reg 6.2(3)** applies a UMA-specific non-association rule (a UMA may not conduct business with a mandated or non-mandated intermediary that is an associate, in relation to the same policy).
- **Reg 6.2(5)** applies a UMA-only multi-insurer rule: a UMA cannot be binder holder for multiple insurers in respect of the same class of policies unless all relevant insurers have agreed in writing.
- **Reg 6.4(3)/(4) read with Reg 3.22** permits profit-participation arrangements for UMAs and AFSPs and prohibits them for non-mandated intermediaries (absent narrow cell-structure carve-outs).
- **SAUMA Code of Conduct** (items 3, 4, 11, 12) imposes UMA-specific duties — insurer disclosure at binding, management-contract cancellation notification, scope-limitation to contract-permitted activity, TCF outcomes — that have no broker analogue.

All five distinctions are properties of the *entity* or of the *relationship shaped by the entity's type*, not of an arbitrary per-record role. Encoding them as a discriminator on a single `Broker` schema would push regulatory enforcement into cross-field conditional logic that JSON Schema handles poorly and that implementers routinely misread.

## Decision

1. **UMA is a distinct entity in SABDS.** `urn:sabds:uma:ZA:fsp:{fspNumber}` is its canonical URN (as already allocated in ADR-002). `uma.json` will be a first-class root schema alongside `broker.json`, `insurer.json` and `person.json`.

2. **Shared FSP fields are extracted to `common.json#/$defs` as reusable types.** Both `broker.json` and `uma.json` reference them via relative `$ref`. The initial set of shared types to lift is: `LegalEntity`, `FspRegistration`, `Ownership`, `ProfessionalIndemnityItem`, `KycStatus`, `FinancialStability`, `BankAccount`, `BeeStatus`, `OperationalCapabilities`, `RepresentativeEntry`. The same shared types will serve `insurer.json` when it lands.

3. **Entity type and binder-holder role are orthogonal.** `binder.json#holderKind` records the regulatory role played on a specific binder (`underwriting-manager`, `non-mandated-intermediary`, `administrative-fsp` per Reg 6.2(1)); `binder.json#holderUrn` names the entity. A conformance rule ties them: where `holderKind = underwriting-manager`, `holderUrn` must start with `urn:sabds:uma:`; where `holderKind = non-mandated-intermediary` or `administrative-fsp`, `holderUrn` must start with `urn:sabds:broker:` (or `urn:sabds:uma:` in the rare case a UMA holds a second-line NMI binder, confirmed on a case-by-case basis). This constraint is a conformance-suite invariant, not a JSON Schema rule.

4. **`binder.json#holderKind` enum expands** to include `administrative-fsp` (Reg 6.2(1)(c)). The current enum `["underwriting-manager", "non-mandated-intermediary"]` misses AFSPs and is an open-enum addition under Charter §6.2.

5. **Appointment is unchanged for the broker-UMA case.** The three-party broker-UMA-insurer relationship is already representable via `appointment.json#tripartiteParties`. No new entity for broker-UMA placement.

6. **Non-association and multi-insurer-consent facts are relational.** Reg 6.2(3) non-association is checked across broker records, UMA records and binder records; Reg 6.2(5) multi-insurer consent is checked across multiple binder records held by the same UMA URN. Neither can be enforced by JSON Schema alone — both belong in the conformance suite and are listed as such in the Phase 0 proposal triage (items #22, #24).

## Rationale

**Option 1: Two independent root schemas with full inline duplication.** Rejected — ~70% duplication between `broker.json` and `uma.json` creates drift risk and makes every shared-field change a two-place edit.

**Option 2: Common ancestor schema via `allOf` inheritance.** Rejected — JSON Schema 2020-12 composition via `allOf` is technically workable but consistently misread by implementers. The "inheritance" mental model imported from OOP doesn't translate cleanly; errors surface as confusing validation messages; and the inheritance chain fights `additionalProperties: false` in awkward ways.

**Option 3: UMA as a discriminator on `Broker`.** Rejected — the five regulatory distinctions above are entity-level and structural. Encoding them as conditional rules on a single schema pushes validation into JSON Schema's `if/then/else`, which is workable for one condition but collapses at five. More importantly, the URN namespace (ADR-002) and the SAUMA governance treatment already assume these are separate entities; a discriminator approach would fight both.

**Option 4 (chosen): Distinct root schemas plus shared `$defs` in `common.json`.** Idiomatic JSON Schema. DRY for the ~70% shared surface. Preserves the entity-level mental model the regulator uses. Lines up with the URN namespace design ADR-002 already committed to. Pays off again when `insurer.json` lands.

## Consequences

**Positive:**
- Regulatory distinctions (Reg 6.2(3), 6.2(5), 6.4(3)/(4), SAUMA Code) have a dedicated entity to live on.
- Shared fields live in one place; a change to, for example, the PI-cover shape happens once.
- Mental model matches industry and regulator: UMAs, brokers, and insurers are three different kinds of thing.
- `insurer.json` and `person.json` can follow the same shared-`$defs` pattern when they land.

**Negative:**
- `broker.json` requires a refactor to replace inline shapes with `$ref` to `common.json`. The refactor is mechanical but must preserve existing validation behaviour exactly; a side-by-side test-vector check is recommended before and after.
- Cross-entity invariants (holderKind ↔ holderUrn namespace match; non-association; multi-insurer consent) are not enforceable by JSON Schema alone and must be carried in the conformance suite (ADR-005). The burden on that suite grows.
- Implementers must understand that entity type and binder-holder role are orthogonal and that a single legal entity is one SABDS entity type at a time (though its binder records may carry different roles).

**Follow-up work required:**

1. Extract shared `$defs` into `common.json`: `LegalEntity`, `FspRegistration`, `Ownership`, `ProfessionalIndemnityItem`, `KycStatus`, `FinancialStability`, `BankAccount`, `BeeStatus`, `OperationalCapabilities`, `RepresentativeEntry`.
2. Refactor `broker.json` to `$ref` each extracted type. Meta-validate and spot-check against realistic test documents.
3. Draft `uma.json` — reuses the shared `$defs` and adds UMA-specific fields: insurer-of-record list, niche class-of-business specialisation, cell-captive reference, SAUMA-code attestations (triage items #45–#48), multi-insurer-consent attestation (triage #22), non-association attestation (triage #24).
4. Expand `binder.json#holderKind` enum to include `administrative-fsp`.
5. README status-table fix: change "Probably a Broker subtype, not separate" to "Distinct entity, see ADR-006".
6. Conformance-suite entry: holderKind ↔ holderUrn namespace match rule.
7. When `insurer.json` is written, apply the same shared-`$defs` pattern.

## Alternatives considered

- **Pure OO inheritance via `allOf` + meta-properties.** See Option 2 above; rejected on implementer-ergonomics grounds.
- **UMA as a boolean flag on Broker.** See Option 3; rejected on regulatory-fidelity grounds.
- **UMA as a role on each Binder only, with no UMA-entity concept at all.** Rejected — loses the ability to record UMA-entity-level facts (SAUMA membership, niche specialisation, cell-captive structure, UMA-scoped non-association history) outside the context of a specific binder.
- **Defer `uma.json` until `insurer.json` is written and then extract shared `$defs` at that point.** Rejected — Phase 0 surfaced 8 UMA-relevant proposals (triage #22, #24, #38, #45, #46, #47, partial #2, partial #48) that need a home, and the v0.2 work cannot proceed cleanly without settling this question first.

## References

- ADR-002 (dual identifier model; URN table allocates `uma` namespace)
- ADR-005 (conformance suite — home for cross-entity invariants)
- Insurance Regulations Part 6 (LT Regs 6.1–6.6; ST Regs 6.1–6.6, both GN R1492/R1493 as amended by GN R1437/R1438, 15 December 2017)
- Insurance Regulations Part 3C Regs 3.20–3.22 (remuneration and profit-participation)
- FAIS Act 37 of 2002 and BN 194 of 2017 (FSP fit-and-proper for both broker and UMA)
- SAUMA Code of Conduct
- `docs/scope/empirical-scope-check.md` §10.2 (primary-verified regulations)
- `docs/scope/proposal-triage-v0.2.md` items #2, #22, #24, #38, #45–#48
