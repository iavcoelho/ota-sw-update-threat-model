# Mitigations

This file lists the 15 mitigations that the primary studies propose for the production and release stage (research question RQ4), the threats they answer, and what is left open for each threat. [Back to the stage overview](README.md).

**Abbreviations.** HSM: hardware security module, a device that keeps keys and never releases them. KMS: key management service. SBOM: software bill of materials, the list of components inside a piece of software. "Gossip" means that log auditors compare what each of them was shown.

## How to read the table

**Type.** **Prevents**: stops the threat from succeeding. **Detects**: reveals it. **Recovers**: responds after it was detected. Five mitigations prevent ([M1](#m1), [M8](#m8), [M9](#m9), [M13](#m13), [M14](#m14)), seven detect ([M2](#m2) to [M6](#m6), [M11](#m11), [M15](#m15)) and three recover ([M7](#m7), [M10](#m10), [M12](#m12)). A mitigation that detects or recovers does not stop the threat by itself. M10 is a special case: it only supports an investigation.

**Protects** is the security property at stake.

**Studies** names the primary studies a mitigation comes from. Each row is one mechanism, and only primary studies can contribute one.

## Mitigation list

| ID | Mitigation | Type | Protects | Threats addressed | Requirements met | Studies |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="m1"></a>M1 | HSM- or KMS-protected key storage, with restricted access (recommended by [S10](../../studies.md#s10)) | Prevents | Confidentiality | [T4](threats.md#t4) | [A1-R01](requirements.md#a1-r01) | S10 |
| <a id="m2"></a>M2 | Transparency log of signed release statements with a signed proof of inclusion, plus monitoring of the log for statements under the publisher's identity and notification of the publisher (the client check that makes the proof effective runs on the device) | Detects | Non-repudiation | [T6](threats.md#t6) (every logged signing leaves a record; clients can reject unlogged releases); [T4](threats.md#t4), [T7](threats.md#t7), [T8](threats.md#t8), [T9](threats.md#t9) (detected, not prevented) | [A1-R05](requirements.md#a1-r05), [A1-R06](requirements.md#a1-r06), [A1-R07](requirements.md#a1-r07), [A1-R08](requirements.md#a1-r08) | [S09](../../studies.md#s09) |
| <a id="m3"></a>M3 | Independent auditors with gossip (centralized log) or consensus (ledger variant) | Detects | Integrity | [T10](threats.md#t10); [T9](threats.md#t9) only if the log also equivocates | [A1-R08](requirements.md#a1-r08) | [S09](../../studies.md#s09) |
| <a id="m4"></a>M4 | Follow-up check that a promised inclusion appeared in the log (recommended by [S09](../../studies.md#s09)) | Detects | Integrity | [T10](threats.md#t10) | [A1-R06](requirements.md#a1-r06) | S09 |
| <a id="m5"></a>M5 | Independent third-party vulnerability assessment with a signed result | Detects | Integrity | [T2](threats.md#t2) | [A1-R10](requirements.md#a1-r10) | [S03](../../studies.md#s03) |
| <a id="m6"></a>M6 | Polling of the status of assessment-result certificates, which the assessor revokes when reassessment finds a new vulnerability, with notification of the responsible parties | Detects | Integrity | [T2](threats.md#t2), [T11](threats.md#t11) | [A1-R04](requirements.md#a1-r04) (assessment certificates), [A1-R11](requirements.md#a1-r11) | [S03](../../studies.md#s03) |
| <a id="m7"></a>M7 | Pre-agreed per-package response policy set by the release owner (the response itself runs on the device) | Recovers | Integrity | [T2](threats.md#t2), [T11](threats.md#t11) | [A1-R11](requirements.md#a1-r11) | [S03](../../studies.md#s03) |
| <a id="m8"></a>M8 | Automatic release gate: validates the signed assessment result and its certificate status, checks that the assessed status is the same as when deployment was approved, and blocks release if any check fails (the checks come from [S03](../../studies.md#s03); the automatic block is this review's extension, because S03 leaves the final decision to a human) | Prevents | Integrity | [T2](threats.md#t2); [T13](threats.md#t13) (partial: a changed assessment result, not a replaced package); [T11](threats.md#t11) (only vulnerabilities known before release); [T4](threats.md#t4) (assessment-service key only, once its certificate is revoked) | [A1-R03](requirements.md#a1-r03), [A1-R12](requirements.md#a1-r12) | S03 |
| <a id="m9"></a>M9 | Signing key held in the pipeline's secret store and available only to the signing step, never in source code or build logs | Prevents | Confidentiality | [T4](threats.md#t4) (partial: [S10](../../studies.md#s10) places compromise of the runner and secret store out of scope) | [A1-R02](requirements.md#a1-r02) | S10 |
| <a id="m10"></a>M10 | Artifacts bound to commit and build identifiers | Recovers | Non-repudiation | [T1](threats.md#t1), [T3](threats.md#t3) (supports investigation only: neither prevents nor detects) | [A1-R09](requirements.md#a1-r09) (commit binding only) | [S10](../../studies.md#s10) |
| <a id="m11"></a>M11 | SBOM stored with each release on a consortium ledger | Detects | Integrity | [T11](threats.md#t11) (finds affected releases faster); [T2](threats.md#t2) (after the fact) | [A1-R15](requirements.md#a1-r15) | [S14](../../studies.md#s14) |
| <a id="m12"></a>M12 | Revocation of the affected firmware and rotation of the publisher's signing key once a stolen-key release is detected (the transitional key-replacement update does not recover from theft, because a stolen key can sign it too) | Recovers | Authentication | [T4](threats.md#t4), [T8](threats.md#t8) | [A1-R04](requirements.md#a1-r04) (publisher signing keys), [A1-R13](requirements.md#a1-r13) | [S09](../../studies.md#s09), [S10](../../studies.md#s10) |
| <a id="m13"></a>M13 | On-chain allowlist of authorized signer and publisher accounts; requests from unlisted accounts are rejected automatically | Prevents | Authorization | [T7](threats.md#t7) (an unapproved server cannot record an update); [T5](threats.md#t5), [T15](threats.md#t15) (partial: an allowlisted insider can still sign) | [A1-R17](requirements.md#a1-r17) | [S12](../../studies.md#s12) |
| <a id="m14"></a>M14 | Registration gate that checks the integrity and completeness of image, manifest and SBOM before storage | Prevents | Integrity | [T14](threats.md#t14) | [A1-R18](requirements.md#a1-r18) | [S14](../../studies.md#s14) |
| <a id="m15"></a>M15 | Signed release manifest carrying version, target and hash | Detects | Integrity | [T14](threats.md#t14) (partial: binds the metadata to the artifact; the check against it runs outside this stage) | [A1-R14](requirements.md#a1-r14) | [S09](../../studies.md#s09), [S10](../../studies.md#s10) |

No mitigation meets [A1-R16](requirements.md#a1-r16), the compatibility check: [S05](../../studies.md#s05) states the obligation and claims that its verification confirms compatibility, but describes no mechanism that decides it.

## Coverage at a glance

**P** prevents, **D** detects, **R** recovers. A lowercase letter means that the mitigation covers only part of the threat, under the condition given in the list above. **(i)** means that it only supports an investigation. [Diagram 3](diagrams.md#diagram-3-which-mitigation-answers-which-threat) shows the same links.

| Threat | [M1](#m1) | [M2](#m2) | [M3](#m3) | [M4](#m4) | [M5](#m5) | [M6](#m6) | [M7](#m7) | [M8](#m8) | [M9](#m9) | [M10](#m10) | [M11](#m11) | [M12](#m12) | [M13](#m13) | [M14](#m14) | [M15](#m15) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [T1](threats.md#t1) |  |  |  |  |  |  |  |  |  | (i) |  |  |  |  |  |
| [T2](threats.md#t2) |  |  |  |  | D | D | R | P |  |  | D |  |  |  |  |
| [T3](threats.md#t3) |  |  |  |  |  |  |  |  |  | (i) |  |  |  |  |  |
| [T4](threats.md#t4) | P | D |  |  |  |  |  | p | p |  |  | R |  |  |  |
| [T5](threats.md#t5) |  |  |  |  |  |  |  |  |  |  |  |  | p |  |  |
| [T6](threats.md#t6) |  | D |  |  |  |  |  |  |  |  |  |  |  |  |  |
| [T7](threats.md#t7) |  | D |  |  |  |  |  |  |  |  |  |  | P |  |  |
| [T8](threats.md#t8) |  | D |  |  |  |  |  |  |  |  |  | R |  |  |  |
| [T9](threats.md#t9) |  | D | d |  |  |  |  |  |  |  |  |  |  |  |  |
| [T10](threats.md#t10) |  |  | D | D |  |  |  |  |  |  |  |  |  |  |  |
| [T11](threats.md#t11) |  |  |  |  |  | D | R | p |  |  | D |  |  |  |  |
| [T12](threats.md#t12) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| [T13](threats.md#t13) |  |  |  |  |  |  |  | p |  |  |  |  |  |  |  |
| [T14](threats.md#t14) |  |  |  |  |  |  |  |  |  |  |  |  |  | P | d |
| [T15](threats.md#t15) |  |  |  |  |  |  |  |  |  |  |  |  | p |  |  |

## Status of each threat

The status rests only on the mitigations above:

- **Mitigated**: every attack path of the threat is covered.
- **Partially mitigated**: some paths are covered, or the threat is only detected or recovered from.
- **Not mitigated**: nothing prevents, detects or recovers from it. Support for an investigation does not count.

No threat of this stage is fully mitigated. Twelve are partially mitigated and three are not mitigated ([T1](threats.md#t1), [T3](threats.md#t3), [T12](threats.md#t12)). [T6](threats.md#t6), [T8](threats.md#t8), [T9](threats.md#t9) and [T10](threats.md#t10) have no preventing mitigation at all: they are only detected or recovered from.

| Threat | Mitigations | Status | What remains |
| --- | --- | --- | --- |
| <a id="t1-treatment"></a>T1 | [M10](#m10) (investigation only) | Not mitigated | [S10](../../studies.md#s10) recommends protected branches but does not build them |
| <a id="t2-treatment"></a>T2 | [M5](#m5), [M6](#m6), [M7](#m7), [M8](#m8), [M11](#m11) | Partially mitigated | Vulnerabilities unknown at release remain. [S03](../../studies.md#s03) hands the assessment to an independent assessor |
| <a id="t3-treatment"></a>T3 | [M10](#m10) (investigation only) | Not mitigated | [S10](../../studies.md#s10) scopes pipeline compromise out of its threat model and only recommends reproducible builds and provenance |
| <a id="t4-treatment"></a>T4 | [M1](#m1), [M2](#m2), [M8](#m8), [M9](#m9), [M12](#m12) | Partially mitigated | A key stolen from the runner or secret store is not prevented; M1 is recommended only. [S10](../../studies.md#s10) places compromise of the runner and of the secret store out of scope |
| <a id="t5-treatment"></a>T5 | [M13](#m13) | Partially mitigated | An allowlisted insider can still sign |
| <a id="t6-treatment"></a>T6 | [M2](#m2) | Partially mitigated | Clients that skip the inclusion check accept unlogged releases |
| <a id="t7-treatment"></a>T7 | [M2](#m2), [M13](#m13) | Partially mitigated | Detected, not prevented, when the signer is allowlisted or the allowlist is not used, and detected only if devices refuse releases without a proof of inclusion |
| <a id="t8-treatment"></a>T8 | [M2](#m2), [M12](#m12) | Partially mitigated | The window until detection remains, and detection needs devices that refuse releases without a proof of inclusion |
| <a id="t9-treatment"></a>T9 | [M2](#m2), [M3](#m3) | Partially mitigated | Remains if the log also equivocates and no auditor exists, or if devices do not check the proof of inclusion |
| <a id="t10-treatment"></a>T10 | [M3](#m3), [M4](#m4) | Partially mitigated | The gateway through which a ledger is queried remains a single point of trust ([S09](../../studies.md#s09) §III-C). |
| <a id="t11-treatment"></a>T11 | [M6](#m6), [M7](#m7), [M8](#m8), [M11](#m11) | Partially mitigated | The window between disclosure and a patched package remains |
| <a id="t12-treatment"></a>T12 | None | Not mitigated | [S09](../../studies.md#s09) argues that a ledger lets any party monitor independently, but tests nothing, leaves monitor robustness to future work and does not protect the alert |
| <a id="t13-treatment"></a>T13 | [M8](#m8) | Partially mitigated | A package replaced after approval is not caught in this stage, only by the device's own check; the automatic block is not in [S03](../../studies.md#s03) |
| <a id="t14-treatment"></a>T14 | [M14](#m14), [M15](#m15) | Partially mitigated | Compatibility between supplier modules has no mechanism ([A1-R16](requirements.md#a1-r16)); who runs the registration gate is not specified ([S14](../../studies.md#s14)) |
| <a id="t15-treatment"></a>T15 | [M13](#m13) | Partially mitigated | Individual accountability is left to off-chain identity governance ([S12](../../studies.md#s12) §5.4) |
