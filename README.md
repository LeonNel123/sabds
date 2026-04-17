# SABDS — South African Broker Data Standard

**Status:** v0.2 Draft (released 2026-04-17; see `docs/releases/v0.2.md`)
**Licence:** Specification CC-BY-4.0. Reference code Apache-2.0.

An open, JSON-native data standard for describing the identity, regulatory status, authorisations, and commercial relationships of South African insurance intermediaries — brokers, UMAs, and the insurers they contract with.

## Why

Every broker-to-insurer/UMA relationship in South Africa today involves the same onboarding pack, re-collected independently by each counterparty. A single broker writing across ten insurers and twenty UMAs submits the same set of documents thirty times. SABDS defines that set once, structurally and cryptographically, so it can be shared many times and verified in milliseconds.

## What this repository contains

```
/
├── README.md                                       This file
├── docs/
│   ├── PRD.md                                      Product requirements — why we're doing this
│   ├── adr/                                        Architecture Decision Records
│   │   ├── ADR-001-proof-format.md                 SD-JWT VC over W3C Data Integrity
│   │   ├── ADR-002-identifiers.md                  URN + did:web dual identifier model
│   │   ├── ADR-003-signing-key-custody.md          Cloud KMS as default, HSM permitted
│   │   ├── ADR-004-confidential-commercial-terms.md Excluded from core
│   │   └── ADR-005-conformance.md                  Free self-certification, no fees
│   └── scope/
│       └── empirical-scope-check.md                Field-by-field audit of real SA onboarding packs
├── schemas/                                        JSON Schema 2020-12 definitions
│   ├── common.json                                 Shared types (URN, DID, dates, money, addresses)
│   ├── broker.json                                 Root Broker entity
│   ├── appointment.json                            Broker ↔ Insurer commercial relationship
│   └── binder.json                                 Delegated underwriting authority
└── governance/
    └── CHARTER.md                                  How the standard is governed
```

## Status by component

| Component | Status | Notes |
|---|---|---|
| PRD | v0.1 Complete | Ready for stakeholder review |
| ADRs | v0.1 Complete | 8 published (ADR-001 through ADR-008) |
| Empirical scope check | v0.1 + Phase 0 results | Primary-source validated against BN 194, Insurance Regs Part 6, FIC Act + GN 7 + PCC 51, FAIS Act s.14, GLA Act 22/2022, GG 47596, JS 1/2024 |
| Proposal triage v0.2 | Draft | 27 v0.2 / 14 Defer v1.0 / 8 Reject (core) |
| `common.json` schema | v0.2 Valid | 26 shared `$defs` including PersonUrn, LloydsCoverholderExtension, and the FSP shared surface |
| `broker.json` schema | v0.2 Valid | Validates realistic test documents |
| `appointment.json` schema | v0.2 Valid | |
| `binder.json` schema | v0.2 Valid | |
| `person.json` schema | v0.2 Valid | KI/Rep/director/BO; BN 194, FAIS Notice 86/2018, FAIS Act s.14 fields; PersonUrn per ADR-008 |
| `uma.json` schema | v0.2 Valid | Distinct entity per ADR-006; SAUMA attestations, non-association (Reg 6.2(3)), multi-insurer consent (Reg 6.2(5)) |
| `outsourcing.json` schema | v0.2 Valid | JS 1/2024 per ADR-007; 20-item mandatory contents (s.9.1), dual PA+FSCA notifications (s.8.1), materiality gate (s.7.2), GOI 4 F&P flow-through, anti-double-dipping vs Binder (s.5.7(b)) |
| `insurer.json` schema | v0.2 Valid | Insurance Act 18/2017 licence, Schedule 2 Table 1 classes, PA prudential attestation, cell-captive host, group structure |
| `credential.json` schema | v0.2 Valid | VC Data Model 2.0 envelope per ADR-001 with vct for SD-JWT VC; catalogue of 35 SABDS-specific credential types |
| OpenAPI 3.1 description | Not started | |
| AsyncAPI 3.0 description | Not started | |
| Reference TypeScript types | Not started | |
| Reference Python types | Not started | |
| Conformance suite | Not started | |
| Governance charter | v1.0 | In force |

## Next steps

Immediate (weeks 1–4):
1. Stand up the public git repository and publication workflow
2. Complete the remaining root-level schemas (Person, Insurer, Credential)
3. Draft the OpenAPI 3.1 description against the existing schemas
4. Validate empirical scope check against 3 more real onboarding packs
5. Publish the RFC template

Short-term (months 2–5):
6. Ship the reference TypeScript implementation
7. Ship the reference Python implementation
8. Ship the v0.2 conformance suite (minimum 100 test vectors)
9. Migrate our own operated UMAs and insurers to SABDS
10. Publish v1.0 release candidate

Medium-term (months 6–15):
11. Publish case studies from internal adoption
12. Engage FIA, SAIA, SAUMA with a working reference implementation in hand
13. Recruit one external implementer
14. Issue v1.0 release once two independent conformant implementations exist

## How to contribute

This repository will accept pull requests once it is public. Contributors must:
1. Read the governance charter (`governance/CHARTER.md`).
2. Sign the Contributor Licence Agreement (to be published).
3. For material changes, follow the RFC process (Section 5 of the charter).

## Licence

- Specification and documentation: **CC-BY-4.0**
- Reference code and tooling: **Apache-2.0**

You may freely use, redistribute, modify, and build products on top of SABDS. Attribution is required.

## Name and trademarks

"SABDS" and the South African Broker Data Standard logo are trademarks of [to be named initial custodian]. A fork may not use these trademarks; see Section 10 of the charter.
