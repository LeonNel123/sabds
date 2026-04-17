# SABDS — South African Broker Data Standard

**Status:** v0.1 Draft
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
| ADRs | v0.1 Complete | 5 published; more to follow as design progresses |
| Empirical scope check | v0.1 Draft | Desk-based; needs Phase 0 validation against 3 more real packs |
| `common.json` schema | v0.1 Valid | Passes JSON Schema 2020-12 meta-validation |
| `broker.json` schema | v0.1 Valid | Validates realistic test documents |
| `appointment.json` schema | v0.1 Valid | |
| `binder.json` schema | v0.1 Valid | |
| `person.json` schema | v0.1 Valid | KI/Rep/director/BO; BN 194, FAIS Notice 86/2018, FAIS Act s.14 fields; PersonUrn per ADR-008 |
| `insurer.json` schema | Not started | |
| `uma.json` schema | v0.1 Valid | Distinct entity per ADR-006; SAUMA attestations, non-association (Reg 6.2(3)), multi-insurer consent (Reg 6.2(5)) |
| `credential.json` schema | Not started | SD-JWT VC envelope + SABDS-specific claim types |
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
8. Ship the v0.1 conformance suite (minimum 100 test vectors)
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
