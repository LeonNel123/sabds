# ADR-003: Signing key custody

**Status:** Accepted
**Date:** 2026-04-17
**Deciders:** SABDS custodian

## Context

Every SABDS credential is a signed object. The signing keys that produce these credentials are the most security-sensitive asset in the entire system. A compromised issuer key lets an attacker forge credentials that look indistinguishable from legitimate ones; a lost key renders all previously-issued credentials unverifiable.

Four distinct key-custody regimes to choose from:

1. **Cloud KMS** (AWS KMS, GCP KMS, Azure Key Vault) — keys held in provider-managed HSMs, signing done via API.
2. **On-premise HSM** (YubiHSM, Thales, AWS CloudHSM with customer keys) — dedicated hardware, physical control.
3. **Threshold signing / MPC** (e.g. tss-lib, ZenGo-X variants) — key material never exists whole, split across parties.
4. **Software keys in application memory** — no.

The decision must cover both our platform's own issuance (e.g. when we act as attester-of-last-resort for FSP register lookups) and the guidance we publish for third-party issuers.

## Decision

**Canonical recommendation: Cloud KMS with customer-managed keys, with every signing operation logged to an append-only audit trail.**

**Mandatory for our own platform:** AWS KMS or GCP KMS with the key policy set to deny export, deny destruction without a 30-day waiting period, and require logging to CloudTrail / Cloud Audit Logs.

**Permitted for high-stakes issuers (FSCA, SARS when they come online):** on-premise HSM with equivalent audit properties.

**Required for every issuer regardless of custody model:**
1. Separate keys per credential type (one key for PI cover credentials, a different key for RE5 completion credentials, etc.). This limits blast radius.
2. Key rotation policy with overlap period, documented in the issuer's `.well-known/sabds.json` manifest.
3. A revocation endpoint the issuer publishes so any credential can be revoked independently of key rotation.
4. Offline backup of public keys and DID Document versions — because we need to be able to prove what a key *was* even after rotation, for historical credential verification.

**Rejected for v1.0:** threshold signing / MPC. Revisit at v2.0 if a credible SA-market need emerges.

## Rationale

Cloud KMS is the right default because:

1. **Operational reality.** The small-to-mid-tier UMAs and insurers we serve do not have HSM operations teams. Cloud KMS gives HSM-grade key protection with API-grade operational simplicity.
2. **Audit trail is native.** CloudTrail / Cloud Audit Logs record every key use, which satisfies POPIA and FSCA audit expectations without additional engineering.
3. **Compliance posture.** Major SA financial institutions already trust AWS Cape Town and GCP Johannesburg regions for production workloads. We are not asking anyone to cross a new trust threshold.
4. **Recovery story.** Key material loss via operator error is a real risk with on-prem HSMs. Cloud KMS with deny-destruction policies and waiting periods makes this failure mode vanishingly unlikely.

Threshold signing is rejected at v1.0 not because it is bad — it is excellent technology — but because it adds implementation complexity at a stage where we need to ship. The current W3C VC 2.0 and SD-JWT VC ecosystems do not have strong MPC tooling, and introducing it would force us to either use proprietary libraries or build our own. Neither is acceptable for a v1.0 standard.

## Consequences

**Positive:**
- Every issuer can implement SABDS with tooling they already understand.
- Audit and forensics are standard cloud-provider features, not bespoke engineering.
- Clear guidance prevents the "we just stored the key in an env var" failure mode.

**Negative:**
- Hard dependency on cloud providers for the reference deployment. Mitigated by documenting equivalent on-prem setups.
- Per-key-per-credential-type policy increases KMS cost. Actual cost is trivial at expected volumes.

**Follow-up work required:**
- Publish reference Terraform / CDK modules for AWS KMS and GCP KMS issuer setups.
- Publish the `.well-known/sabds.json` manifest schema including key rotation metadata.
- Publish an issuer hardening checklist as part of the conformance suite.

## Alternatives considered

- **Pure software keys.** Rejected outright. Non-starter for a regulatory data standard.
- **On-prem HSM as default.** Rejected for operational reasons above.
- **MPC as default.** Rejected for tooling-maturity reasons above.
- **Hardware security keys (YubiKey) as default issuer custody.** Considered; rejected because automated issuance requires programmatic key access and YubiKey is ergonomically designed for human-present authentication.
