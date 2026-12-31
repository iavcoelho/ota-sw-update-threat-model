# Requirements

This file lists the 18 security requirements of the production and release stage (research question RQ1), each with the study sections it was derived from and the mitigations that meet it. [Back to the stage overview](README.md).

**Abbreviations.** CI/CD: continuous integration and continuous delivery, the automated chain that builds and publishes software. SBOM: software bill of materials, the list of components inside a piece of software. OEM: original equipment manufacturer, here the vehicle maker.

## How to read the list

MUST marks what is mandatory and SHOULD what is recommended. Only the six primary studies drive a requirement. A secondary study may support one, and then the source cell says so. **Met by** names the [mitigations](mitigations.md) that satisfy the requirement.

Seventeen requirements have at least one mitigation. One has none: [A1-R16](#a1-r16), the compatibility of modules from different suppliers.

## Requirement list

| ID | Requirement | Source and remarks | Met by |
| --- | --- | --- | --- |
| <a id="a1-r01"></a>A1-R01 | Signing keys SHOULD be stored in hardware-protected storage, with access restricted to authorized processes. | [S10](../../studies.md#s10) §3.2. | [M1](mitigations.md#m1) |
| <a id="a1-r02"></a>A1-R02 | Signing keys MUST NOT appear in source code or build logs, and operators MUST NOT handle the key during signing. Where signing is automated, the key SHOULD be available only during the signing step. | [S10](../../studies.md#s10) §3.5, §3.6, Table 7. | [M9](mitigations.md#m9) |
| <a id="a1-r03"></a>A1-R03 | Any party relying on an assessment result MUST validate the certificate used to sign it and MUST check that it has not been revoked. | [S03](../../studies.md#s03) §III-C, §IV (status checks on assessment-result certificates). S03 describes no such check for the key that signs the release itself; see [the gaps](gaps.md#gaps). | [M8](mitigations.md#m8) |
| <a id="a1-r04"></a>A1-R04 | Compromised signing keys and certificates MUST be revocable. | [S03](../../studies.md#s03) §III-C, §III-E, for the certificate behind an assessment result; [S09](../../studies.md#s09) §III-A, where the publisher may revoke the firmware or rotate keys after detection. | [M6](mitigations.md#m6) (assessment certificates), [M12](mitigations.md#m12) (publisher signing keys) |
| <a id="a1-r05"></a>A1-R05 | Every release-signing event MUST be committed to an append-only, tamper-evident transparency log, run separately from the server that distributes the firmware, which returns a signed proof of inclusion for each statement it records. | [S09](../../studies.md#s09) §III-A steps 1-2. The separation is implied by the architecture of S09 (Fig. 2) and is not stated as a requirement. | [M2](mitigations.md#m2) |
| <a id="a1-r06"></a>A1-R06 | Update clients MUST verify both the release signature and the transparency log's signed proof of inclusion ([A1-R05](#a1-r05)) before accepting an artifact. They SHOULD also confirm later that a promised inclusion actually appeared in the log. | [S09](../../studies.md#s09) §III-A step 4 and §IV. The check itself runs on the device; it is kept here only because it is what makes the log effective. | [M2](mitigations.md#m2), [M4](mitigations.md#m4) |
| <a id="a1-r07"></a>A1-R07 | Responsible parties MUST be notified of newly observed release statements associated with their identities, so that unauthorized activity can be investigated and corrective action initiated. | [S09](../../studies.md#s09) §III. | [M2](mitigations.md#m2) |
| <a id="a1-r08"></a>A1-R08 | The publisher of a release and the devices installing it MUST see the same signed release statements, so that a server cannot show valid firmware to the publisher and different firmware to devices (split view). | [S09](../../studies.md#s09) §II-B. | [M2](mitigations.md#m2), [M3](mitigations.md#m3) |
| <a id="a1-r09"></a>A1-R09 | Builds MUST run only on approved, monitored CI/CD tooling. Artifacts SHOULD be bound to a commit and build identifier. Reproducible builds and provenance attestations (signed statements of how an artifact was built) SHOULD be used. | Approved tooling: [S03](../../studies.md#s03) §III-A. Binding: [S10](../../studies.md#s10) Table 7. Reproducible builds and provenance: S10 §3.2. | [M10](mitigations.md#m10) (binding to a commit only) |
| <a id="a1-r10"></a>A1-R10 | Software MUST receive an independent third-party vulnerability assessment, with the result digitally signed before deployment. | [S03](../../studies.md#s03) §III-B steps 2-4; supported by the validator quorum with malware scanning of [S11](../../studies.md#s11) (secondary). | [M5](mitigations.md#m5) |
| <a id="a1-r11"></a>A1-R11 | The assessment and certificate status of deployed software MUST be re-evaluated continuously. On invalidation the responsible parties MUST be notified, and a pre-agreed mitigation SHOULD be triggered. | [S03](../../studies.md#s03) §III-C. | [M6](mitigations.md#m6), [M7](mitigations.md#m7) |
| <a id="a1-r12"></a>A1-R12 | Deployment MUST be blocked automatically unless the package's latest assessment result is valid and its certificate has not been revoked. | [S03](../../studies.md#s03) §III-B step 5, where the update server validates the signatures of the assessment result, and §III-C and §IV for the certificate status. In S03 a human gives final approval after this automated check; the automatic block goes beyond it. | [M8](mitigations.md#m8) |
| <a id="a1-r13"></a>A1-R13 | The publisher SHOULD be able to replace its verification key through an update authenticated under the existing key. | [S10](../../studies.md#s10) §3.5. A transitional update signed with a stolen key is equally forgeable, so this does not recover from key theft. | [M12](mitigations.md#m12) |
| <a id="a1-r14"></a>A1-R14 | Release metadata (the manifest) MUST be signed and carry version, target and hash. | [S09](../../studies.md#s09) §III; [S10](../../studies.md#s10) §3.3, §4.2.5. | [M15](mitigations.md#m15) |
| <a id="a1-r15"></a>A1-R15 | Each release SHOULD carry an SBOM bound to the image, so that newly disclosed component vulnerabilities can be traced to deployed releases. | [S14](../../studies.md#s14). It feeds [A1-R11](#a1-r11). | [M11](mitigations.md#m11) |
| <a id="a1-r16"></a>A1-R16 | Before release, the release authority MUST check that the modules from different suppliers that make up a release are mutually compatible. | [S05](../../studies.md#s05) §1, §2. S05 states the obligation and claims that its verification also confirms compatibility (§1), but describes no check that decides it. | None |
| <a id="a1-r17"></a>A1-R17 | Only authorized parties MUST be able to sign and publish a release; requests from any other party MUST be rejected automatically. | [S12](../../studies.md#s12) §3.5.1, §5.4. | [M13](mitigations.md#m13) |
| <a id="a1-r18"></a>A1-R18 | Before a release is stored, its image, manifest and SBOM MUST be checked for integrity and completeness. | [S14](../../studies.md#s14) §III-B step 2. | [M14](mitigations.md#m14) |

## What the requirements cover

- **Keys and certificates:** [A1-R01](#a1-r01) to [A1-R04](#a1-r04), [A1-R13](#a1-r13).
- **A public record of every signing:** [A1-R05](#a1-r05) to [A1-R08](#a1-r08).
- **Build and release metadata:** [A1-R09](#a1-r09), [A1-R14](#a1-r14), [A1-R15](#a1-r15).
- **Assessment and release gate:** [A1-R10](#a1-r10) to [A1-R12](#a1-r12), [A1-R16](#a1-r16), [A1-R18](#a1-r18).
- **Who may sign:** [A1-R17](#a1-r17).

Limitations and future work stated by the studies are not requirements. They are in [gaps.md](gaps.md).
