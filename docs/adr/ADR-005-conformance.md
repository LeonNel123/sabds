# ADR-005: Conformance and certification

**Status:** Accepted
**Date:** 2026-04-17
**Deciders:** SABDS custodian

## Context

A data standard is only useful if implementations can demonstrate they conform to it. The question is how much process to wrap around that demonstration. Options range from:

1. **Nothing.** "Say you conform." No verification.
2. **Self-certification with public test reports.** Implementers run the conformance suite themselves, publish results.
3. **Third-party audited conformance.** A neutral party runs the suite and signs the report.
4. **Paid certification programme.** SABDS custodian charges for a conformance mark.

## Decision

**v1.0: Self-certification with public test reports and a public conformance mark granted by evidence.**

Specifically:

1. **Conformance suite is open-source and versioned.** Apache-2.0 licensed. Lives in the main SABDS git repo under `/conformance/`. Every SABDS version has a matching conformance suite release.
2. **Implementers run the suite against their implementation and publish the machine-readable result** to a public URL of their choosing. The result is a signed JSON document listing which conformance tests passed, which failed, and which were skipped with reason.
3. **A public SABDS conformance registry** (hosted by the custodian) lists all known implementations and links to their published conformance reports. Implementers submit a pull request to add themselves.
4. **The conformance mark** is granted automatically when a submitted report shows 100% pass on the mandatory test suite. The mark is a badge (SVG + JSON) containing the implementation name, version, conformance suite version, and date.
5. **No fees, ever.** Not for running the suite, not for listing, not for using the mark.
6. **Third-party audit is permitted but not required.** An implementer may engage any party to re-run the suite and publish their own report. These are listed alongside the implementer's self-report on the registry.

**Paid certification is deferred indefinitely.** Not a v2.0 goal, not a v3.0 goal. Reopening this decision requires evidence that self-certification has failed.

## Rationale

Paid certification programmes (option 4) kill open standards. The moment conformance costs money, small implementers are locked out and the standard becomes a gated community. ACORD's trajectory illustrates the failure mode. SABDS is explicitly designed to avoid this.

Third-party mandatory audit (option 3) has real value for high-stakes implementations (a bank signing customer attestations, for example) but forcing it on every implementer creates a gatekeeping bottleneck. Making it available but optional preserves the value for those who need it without creating a tollbooth.

Pure "say you conform" (option 1) is too weak for regulatory data where signature verification matters. Counterparties need to know that the other party's implementation actually follows the spec.

Self-certification with published evidence (option 2) is the correct balance. It:
- Costs implementers nothing
- Produces auditable evidence
- Works for solo developers and multinationals equally
- Trusts implementers to be honest while giving the community tools to verify

## What the conformance suite actually tests

The suite is organised into three tiers:

1. **Schema validation.** Does the implementation produce and accept JSON that validates against the SABDS JSON Schemas? 100% pass required for core-compliant mark.
2. **Protocol behaviour.** Do the OpenAPI endpoints respond correctly? Do AsyncAPI events fire on the specified triggers? Do deprecation headers emit per spec? 100% pass required for protocol-compliant mark.
3. **Credential verification.** Does the implementation correctly verify SD-JWT VCs produced by reference issuers, including valid, expired, revoked, tampered, and wrong-issuer cases? 100% pass required for credential-compliant mark.

An implementation may claim any subset of these three marks. A broker onboarding SaaS will typically claim all three; a pure verifier library may claim only credential-compliant.

## Consequences

**Positive:**
- Zero cost barrier to conformance.
- Evidence is public and machine-readable.
- Custodian is not in the business of selling certifications.
- Community can independently challenge claimed conformance.

**Negative:**
- No revenue stream from certification. We are fine with this; SABDS is infrastructure, not a product.
- Bad-faith actors could publish false reports. Mitigated by the registry requiring the report to be verifiable against the open suite at the claimed version, and by the community's ability to re-run the suite against a public endpoint.

**Follow-up work required:**
- Publish the v1.0 conformance suite with at least 500 test vectors across the three tiers.
- Publish the conformance report JSON schema.
- Stand up the public registry with PR-based submission workflow.
- Publish reference implementations (TypeScript and Python) that are 100% conformant so implementers have a target.

## Alternatives considered

- **Pay-to-play certification.** Rejected on principle.
- **Mandatory third-party audit.** Rejected — gatekeeping.
- **Crypto-anchored conformance proofs.** Overkill; the signature on the report plus the public test suite is sufficient.
- **Time-limited conformance marks.** Rejected for v1.0 — each conformance mark is tied to a specific SABDS version and the implementer is responsible for re-running on version upgrades. The mark does not "expire" independently.
