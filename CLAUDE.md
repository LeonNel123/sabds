# CLAUDE.md — Working on SABDS

This file is your persistent context for this repository. Read it at the
start of every session. If any instruction conflicts with it, surface the
conflict rather than silently choosing.

## Ground truth about this repo

SABDS (South African Broker Data Standard) is a **specification
repository**, not an application. It contains:

- JSON Schema 2020-12 definitions in `schemas/`
- Architecture Decision Records in `docs/adr/`
- The PRD, empirical scope check, and governance charter as Markdown

There is no build system, no test runner, no `package.json`, and no
reference implementation in this repo yet. Do not invent npm scripts,
test commands, or CI configuration that are not present. Future phases
will add TypeScript/Python reference implementations, OpenAPI 3.1 and
AsyncAPI 3.0 descriptions, and a conformance suite — none of these exist
today.

## What SABDS is

An open, JSON-native data standard that describes the identity, regulatory
status, authorisations, and commercial relationships of South African
insurance intermediaries — brokers, UMAs, and the insurers they contract
with. It exists so that onboarding, verification, and ongoing due
diligence between these parties can be done once, shared many times, and
cryptographically verified on every use.

## What SABDS is not

- Not a policy, claims, or premium data system (Astute/STRIDE territory)
- Not a product catalogue or rates engine
- Not an AML/sanctions screening service
- Not a regulator
- Not dependent on industry-wide consensus for its legitimacy
- Not a successor to or compatible with ACORD

## Strategic posture

We are the authors and custodians of this standard. We will adopt it
ourselves in the UMAs and insurers we operate, from day one. External
adoption is upside, not a prerequisite. The standard has to be defensibly
designed for a world where no one else ever implements it — and
defensibly open for a world where many do.

## Binding principles

These come from PRD Section 4 and the accepted ADRs. Violating any of
them is not a stylistic issue; it breaks the standard's contract with
implementers. Any proposed feature that violates them requires an
explicit exception with rationale surfaced to me, not a silent workaround.

1. **Open by default.** CC-BY-4.0 spec, Apache-2.0 reference code. No
   membership gates, no licence fees, no audit clauses, ever.
2. **JSON-first.** JSON Schema 2020-12 is the canonical source. No XML,
   SOAP, DTDs, ACORD patterns (even indirectly), or JSON-LD as
   canonical. OpenAPI/AsyncAPI artefacts are generated **from** the JSON
   schemas, never the reverse.
3. **API-first, event-aware.** OpenAPI 3.1+ for sync, AsyncAPI 3.0 for
   events. The spec defines shapes and contracts, not transports.
4. **Cryptographically verifiable by default.** Every material regulatory
   claim is a W3C VC 2.0. Proof format is SD-JWT VC (ADR-001). W3C Data
   Integrity is permitted only at boundaries for counterparty interop.
   Do not introduce JSON-LD contexts or RDF canonicalisation into the
   canonical schema.
5. **Dual identifier model** (ADR-002). Every entity has both a URN
   (human-readable, regulatory-aligned) and a `did:web` (cryptographic
   controller). URN patterns are fixed — see `common.json#/$defs/SabdsUrn`
   and the table in ADR-002. Blockchain-anchored DID methods are rejected.
6. **Documents are referenced by hash, never embedded.** Use
   `common.json#/$defs/DocumentHash`: `{algorithm, value, retrievalUri?}`.
   SABDS carries hashes, not PDFs.
7. **Confidential commercial terms excluded from core** (ADR-004).
   Commission percentages, binder fees, and similar are represented by
   commitment hashes only in future v2.x. Do not add fields for their
   raw values to the core schemas.
8. **Minimal core, extensible periphery.** A field joins core only if
   universal across every SA broker-to-insurer/UMA relationship.
   Insurer- or vendor-specific fields belong in extensions.
9. **Boring where possible.** ISO 8601 UTC for dates (trailing `Z`),
   integer ZAR cents for money, ISO 3166-1 alpha-2 for countries, BCP 47
   for locales. Never invent where a standard exists.
10. **Backward compatibility is sacred within a major version**
    (Charter §6.2). Permitted without major bump: adding optional fields,
    adding enum values to open enums, adding credential types, marking
    deprecated. Prohibited: removing fields, changing types, making
    optional fields required, narrowing enums, changing identifier or
    proof formats.

## Non-negotiable document protections

- **Never modify files under `/governance/`** without explicit approval.
  Charter changes require the formal amendment process defined in
  Charter §8, not unilateral edits.
- **ADRs in `/docs/adr/` are append-only.** If an ADR is superseded,
  write a new ADR that references it. Never rewrite the body of an
  existing ADR. Add a "Revisions" section at the bottom for corrections.
- **PRD changes require a commit message starting with `prd:`** so they
  are easy to audit later.

## Schema conventions

- Every root schema declares `"$schema": "https://json-schema.org/draft/2020-12/schema"`
  and an `"$id"` under `https://schemas.sabds.org/v0.2/` (bumped from `v0.1` at the v0.2 release; see `docs/releases/v0.2.md`).
- Objects use `"additionalProperties": false` by default. New fields are
  added explicitly; free-form extension points are opt-in, not default.
- Cross-schema references use relative paths:
  `{ "$ref": "./common.json#/$defs/SomeType" }`.
- Shared types live in `common.json#/$defs` — check there before
  defining a new type inline. Typical reuses: `SabdsUrn`, `Did`,
  `FspNumber`, `IsoDate`, `IsoDateTime`, `ZarAmountCents`, `DocumentHash`,
  `Address`, `ContactDetails`, `PartyReference`, `CredentialReference`.
- Patterns on identifiers are load-bearing (CIPC, VAT, FSP, E.164, SHA
  digests). Do not loosen them without an ADR.

## Validating schemas

The only runnable verification today is JSON Schema validation against
the 2020-12 meta-schema and against example documents. No script is
registered for this yet. When validating manually, use any JSON Schema
2020-12 validator (`ajv`, `jsonschema`, `check-jsonschema`) pointed at
files under `schemas/`. Because schemas cross-reference each other via
relative `$ref`, configure the validator with the `schemas/` directory
as its reference root — pointing at a single file in isolation will
fail `$ref` resolution.

## How to work in this repo

- **Read before writing.** Before modifying anything, read the PRD, the
  relevant ADRs, and any schemas or scope docs that touch the change.
- **Raise inconsistencies, don't silently reconcile them.** If the PRD
  says X and a schema says Y, surface it for me to decide. Don't pick
  one and move on.
- **Validate schemas before committing.** Every schema must pass JSON
  Schema 2020-12 meta-validation.
- **Cite regulatory sources.** If a schema field derives from a
  regulation, reference the specific Board Notice, Act section, or
  Regulation. Don't wave at "FICA" or "FAIS" — cite the clause.
- **Branch for non-trivial work.** Named branches for scope work, schema
  additions, or new ADRs. Small fixes can go on main.
- **Commit messages use conventional commits.** `feat(schema):`,
  `fix(adr):`, `docs(prd):`, `prd:`, `chore:`, etc.

## Design reflexes to trust

- When tempted to add a field: ask whether it's universal across every
  broker-insurer-UMA relationship in SA. If not, it probably belongs in
  an extension, not core.
- When tempted to represent a document inline: don't. Use a document
  hash reference.
- When tempted to represent commercial terms (rates, fees, commissions):
  don't. Core captures existence and compliance attestations only.
- When tempted to model a relationship as state on one entity: it's
  probably a relationship entity (like Appointment or Binder).
- When tempted to invent an identifier: use the URN + DID dual scheme
  from ADR-002.
- When in doubt about a regulatory fact: say so and ask, don't guess.

## Change process

Material changes to schemas, API endpoint names, identifier formats,
proof formats, or the charter require an RFC per Charter §5 — draft →
21-day public comment → committee review → decision → 14-day final
comment → merge. Material changes also require a reference
implementation before committee review (§5.3: "we do not accept
design-by-speculation"). Typo fixes and documentation improvements are
normal PRs.

## What we've already decided (read the file, don't re-derive)

| Decision | Where |
|---|---|
| Why this standard exists | `docs/PRD.md` §1–3 |
| Proof format is SD-JWT VC | `docs/adr/ADR-001-proof-format.md` |
| URN + did:web dual identifiers | `docs/adr/ADR-002-identifiers.md` |
| Cloud KMS default for signing keys | `docs/adr/ADR-003-signing-key-custody.md` |
| Commercial terms excluded from core | `docs/adr/ADR-004-confidential-commercial-terms.md` |
| Free self-certification, no paid tier | `docs/adr/ADR-005-conformance.md` |
| Custodianship model | `governance/CHARTER.md` |
| Fields evidence base | `docs/scope/empirical-scope-check.md` |

## Session continuity

Before starting substantive work, check:

- `README.md` "Status by component" table — source of truth for what
  exists and what doesn't
- Current git branch and any uncommitted changes
- Open RFCs under `docs/rfcs/` (if present)
- Any `TODO.md` or open issues at the repo root

Known open design questions not yet resolved in an ADR:
- Person URN identity model (one-Person-across-FSPs vs per-FSP).
  Discussed but ADR-006 not yet written.
- Resolution of commercial-terms field placement drift between ADR-004
  and `broker.json` (to be fixed in a forthcoming commit).

## Licence split

Specification and documentation (everything currently in this repo) is
CC-BY-4.0. Reference code and tooling, when added, will be Apache-2.0.
Do not put code under `docs/` or `schemas/`, and do not commit spec
text into a future `reference/` code directory.

## When you're unsure

Prefer asking me one clarifying question to making three assumptions.
The cost of a question is a turn; the cost of an assumption baked into
v1.0 is a major-version bump.