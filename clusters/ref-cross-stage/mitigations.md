# Mitigations

This file lists the 30 mitigations that [S37](../../studies.md#s37) and [S15](../../studies.md#s15) propose for the update pipeline as a whole (research question RQ4), the threats they answer, and what is left open for each threat. [Back to the overview of this folder](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. OTA master: the in-vehicle unit that receives updates over the air and hands them to other controllers. TEE: trusted execution environment, an isolated part of a processor. ISO/SAE 21434: the standard for cybersecurity engineering of vehicles. UN R155: the United Nations regulation on vehicle cybersecurity.

## How to read the table

**Type.** **Prevents**: stops the threat from succeeding. **Detects**: reveals it. **Recovers**: restores a good state afterwards. Of the 30, 17 prevent, 8 detect and 3 recover. The other two ([M29](#m29), [M30](#m30)) are process frameworks: they satisfy requirements but protect no single property. A mitigation that detects or recovers does not stop the attack by itself.

**Protects** is the security property at stake, taken from the STRIDE category of the threat.

Each row is one mechanism. [M7](#m7), which [S37](../../studies.md#s37) describes with warnings only, is typed as preventing because this review adds the automatic block. Two items of [S15](../../studies.md#s15) are not in the list, because they are not controls against a threat: the features of its vendor platform and its network flood test.

The numbers R1 to R13, P1 to P6, R and C1 to C3 after [S37](../../studies.md#s37) are the numbers that the study gives to its own requirements and threat entries.

## Mitigation list

| ID | Mitigation | Type | Protects | Threats addressed | Requirements satisfied |
| --- | --- | --- | --- | --- | --- |
| <a id="m1"></a>M1 | Single update package built in layers: each producer entity encrypts and signs its own output, session keys are wrapped asymmetrically, and the vehicle validates the package as a whole and then layer by layer. The passive repository holds only ciphertext | Prevents | Integrity; confidentiality | [T1](threats.md#t1), [T5](threats.md#t5), [T15](threats.md#t15); [T6](threats.md#t6) (in part) | [REF-R03](requirements.md#ref-r03), [REF-R11](requirements.md#ref-r11) |
| <a id="m2"></a>M2 | Separation of duties and least privilege across isolated producer entities, each with its own keys | Prevents | Authorization | [T1](threats.md#t1), [T2](threats.md#t2) | [REF-R03](requirements.md#ref-r03) |
| <a id="m3"></a>M3 | Intrusion detection and prevention over backend entities and in-vehicle agents, with switchover to a redundant entity on detection (the reaction is what makes the detection effective) | Detects | Availability | [T1](threats.md#t1), [T3](threats.md#t3), [T10](threats.md#t10) (backend) | [REF-R02](requirements.md#ref-r02) |
| <a id="m4"></a>M4 | Vehicle security module (TEE) that holds the vehicle-unique key, with keys bound by policy to trusted applications and authenticated function calls | Prevents | Authorization | [T7](threats.md#t7), [T8](threats.md#t8), [T15](threats.md#t15) | [REF-R03](requirements.md#ref-r03) |
| <a id="m5"></a>M5 | Secure boot of the in-vehicle agents and of the vehicle security module, so that manipulation is detected | Detects | Integrity | [T7](threats.md#t7), [T8](threats.md#t8) | [REF-R03](requirements.md#ref-r03) |
| <a id="m6"></a>M6 | Second validation of the decrypted software at the end node, under a key different from the earlier one, enforced by the secure boot and signed software of the ECU | Prevents | Integrity | [T1](threats.md#t1) and [T3](threats.md#t3) (leaked keys), [T2](threats.md#t2), [T7](threats.md#t7), [T8](threats.md#t8) | [REF-R03](requirements.md#ref-r03), [REF-R09](requirements.md#ref-r09) |
| <a id="m7"></a>M7 | Signed software list, with a comparison of the package against it on the vehicle before installation, and automatic block on a deviation (the block is an extension made by this review) | Prevents | Integrity | [T1](threats.md#t1), [T2](threats.md#t2) | [REF-R03](requirements.md#ref-r03), [REF-R10](requirements.md#ref-r10) |
| <a id="m8"></a>M8 | Full software readout of the vehicle after installation, compared with the expected result | Detects | Integrity | [T1](threats.md#t1), [T2](threats.md#t2) | [REF-R06](requirements.md#ref-r06) |
| <a id="m9"></a>M9 | Further updates issued from a redundant system that is not compromised, after a deviation is detected | Recovers | Availability | [T1](threats.md#t1), [T2](threats.md#t2) | [REF-R02](requirements.md#ref-r02) |
| <a id="m10"></a>M10 | Generation and storage of keys in hardware security modules, with access restricted to authorized users | Prevents | Confidentiality | [T3](threats.md#t3) | None |
| <a id="m11"></a>M11 | Validation of intermediate certificates against a specific root, and of the vehicle's public encryption key against the root certificate authority, with its expiry and revocation status | Prevents | Authentication | [T3](threats.md#t3), [T8](threats.md#t8), [T14](threats.md#t14) | [REF-R01](requirements.md#ref-r01) (in part) |
| <a id="m12"></a>M12 | Validity times on key material and update packages, with session keys tied to the validity of the package, and replaceable algorithms | Prevents | Authorization | [T3](threats.md#t3), [T6](threats.md#t6) | [REF-R01](requirements.md#ref-r01) |
| <a id="m13"></a>M13 | Revocation of compromised keys and of compromised tools, so that mutual authentication fails for them | Recovers | Authentication | [T3](threats.md#t3), [T5](threats.md#t5), [T8](threats.md#t8), [T14](threats.md#t14) | None |
| <a id="m14"></a>M14 | Installation reports and security events signed with keys held in the TEE, and stored securely with time and source | Detects | Non-repudiation | [T11](threats.md#t11) | [REF-R06](requirements.md#ref-r06) |
| <a id="m15"></a>M15 | Check of the vehicle state before installation (version validation, parking mode with a secure offline state) | Prevents | Authorization | [T9](threats.md#t9) | [REF-R04](requirements.md#ref-r04) (entry state only) |
| <a id="m16"></a>M16 | Separation of the download role from the installation role: the installer validates signatures before it executes anything that the downloader stored (download agent and installation agent; OTA master and its target) | Prevents | Integrity | [T5](threats.md#t5), [T7](threats.md#t7) | [REF-R09](requirements.md#ref-r09) |
| <a id="m17"></a>M17 | Update framework with separated signing roles, metadata of the image repository signed with offline keys, and separate repositories for images and instructions | Prevents | Authorization | [T1](threats.md#t1), [T3](threats.md#t3) | [REF-R03](requirements.md#ref-r03) |
| <a id="m18"></a>M18 | Time source and time-stamped, signed metadata in the update framework, so that a device sees stale metadata | Detects | Availability | [T6](threats.md#t6) (freeze) | None |
| <a id="m19"></a>M19 | Protection of hardware from tampering, for example inside a protected enclosure | Prevents | Integrity | [T12](threats.md#t12) | None |
| <a id="m20"></a>M20 | Detection of unauthorized access to elements that could be tampered with | Detects | Integrity | [T12](threats.md#t12) | None |
| <a id="m21"></a>M21 | Protection of communication ports against overload | Prevents | Availability | [T10](threats.md#t10) | None |
| <a id="m22"></a>M22 | Detection of a denial-of-service attack on the update service | Detects | Availability | [T10](threats.md#t10) | None |
| <a id="m23"></a>M23 | Recovery from a denial-of-service attack, with rollback capability named as an example | Recovers | Availability | [T10](threats.md#t10) | None |
| <a id="m24"></a>M24 | Secure communication channels for the update, such as HTTPS | Prevents | Confidentiality; integrity | [T6](threats.md#t6) | [REF-R01](requirements.md#ref-r01) |
| <a id="m25"></a>M25 | Mutual authentication between producer entities, and of external tools towards the vehicle | Prevents | Authentication | [T5](threats.md#t5), [T14](threats.md#t14) | [REF-R01](requirements.md#ref-r01) |
| <a id="m26"></a>M26 | Check that update requests are authentic before they are queued, and validation of the signed download URL by the download agent | Prevents | Authentication | [T14](threats.md#t14) | [REF-R01](requirements.md#ref-r01) |
| <a id="m27"></a>M27 | Restricted access to the codebase at suppliers and at the automaker | Prevents | Authorization | [T4](threats.md#t4), [T15](threats.md#t15) (source code) | [REF-R11](requirements.md#ref-r11) |
| <a id="m28"></a>M28 | Code review and validation processes established through the supply chain and inside the automaker | Detects | Integrity | [T4](threats.md#t4) | [REF-R05](requirements.md#ref-r05) |
| <a id="m29"></a>M29 | Logical concept of seven layers adapted from UN R155 Annex 5, assigning controls to each layer | Process framework | No single property | All, as an organizing frame | [REF-R08](requirements.md#ref-r08) |
| <a id="m30"></a>M30 | Lifecycle of ISO/SAE 21434: relevance check, risk analysis with a threat-analysis tool and STRIDE, goals and claims, verification and validation along a V-model, and a trace from threat to requirement to test | Process framework | No single property | All, as a process | [REF-R05](requirements.md#ref-r05) |

## Sources and limits

**Stage counterpart** names a requirement of a stage that covers the same ground. It does not say that the mitigation satisfies that requirement.

| Mitigation | Source | Stage counterpart | Not covered |
| --- | --- | --- | --- |
| [M1](#m1) | [S37](../../studies.md#s37) §IV, Fig. 2, §IV-A | None | The algorithms are not specified. It falls back on end-node checks when the key service is compromised. No control of replay or rollback. |
| [M2](#m2) | [S37](../../studies.md#s37) R5, R6, §IV | [A2-R03](../a2-backend-distribution/requirements.md#a2-r03) | The isolation technology is not chosen. On-premises entities are exposed to insiders. |
| [M3](#m3) | [S37](../../studies.md#s37) R4, R9, P1 to P6 | None | Detection and trigger are not specified. Blocking inside the vehicle "might be possible" (§IV-C.2). |
| [M4](#m4) | [S37](../../studies.md#s37) R3, R13, §IV-A, C2, C3 | [A4-R02](../a4-device-identity-attestation/requirements.md#a4-r02) | Physical compromise of the TEE (C3). The authentication tag is given only as an example. Side channels are not considered. |
| [M5](#m5) | [S37](../../studies.md#s37) R8, §IV-B C1, C3 | None | Rests on the hardware trust anchor ([ED3](system-model.md#ed3)). It detects, so a manipulated agent can still block updates. |
| [M6](#m6) | [S37](../../studies.md#s37) R8, R12, §IV-C | [A4-R23](../a4-device-identity-attestation/requirements.md#a4-r23) | Only "supported end nodes"; legacy ECUs are excluded ([T13](threats.md#t13)). No mechanism is shown. |
| [M7](#m7) | [S37](../../studies.md#s37) P2, P5, §IV-C | None | Does not help when the version-control service that signs the list is itself compromised. If the download-instruction, installation-instruction and key services are all lost, [S37](../../studies.md#s37) assumes that the list is no longer enforced. |
| [M8](#m8) | [S37](../../studies.md#s37) P5, §IV-C | [A4-R01](../a4-device-identity-attestation/requirements.md#a4-r01) | Detection after the fact. The vehicle reports the readout itself. |
| [M9](#m9) | [S37](../../studies.md#s37) R4, §IV-C.1 | None | Moves forward only: no rollback is described ([S37](../../studies.md#s37) R7 mentions abort, rollback and retry). |
| [M10](#m10) | [S37](../../studies.md#s37) R3 | [A1-R01](../a1-production-release/requirements.md#a1-r01) | Insiders with authorized access are not stopped. |
| [M11](#m11) | [S37](../../studies.md#s37) R12 (which names OCSP or CRL, two ways to publish revocations), R13a (which names no mechanism) | [A4-R25](../a4-device-identity-attestation/requirements.md#a4-r25) | [S37](../../studies.md#s37) does not say how end nodes learn of a revocation. The certificate authority is trusted ([ED1](system-model.md#ed1)). |
| [M12](#m12) | [S37](../../studies.md#s37) R11, R13b | None | [S37](../../studies.md#s37) declines to recommend algorithms. There is no version rule on the device, so rollback within the validity time is not stopped. |
| [M13](#m13) | [S37](../../studies.md#s37) R12, P3, §IV-B C1 | [A1-R04](../a1-production-release/requirements.md#a1-r04) | Detection of the compromise is assumed. [S37](../../studies.md#s37) does not say how or when a revocation reaches the vehicle, and revoking a certificate does not stop a leaked diagnostic key from being used on the bus. |
| [M14](#m14) | [S37](../../studies.md#s37) R10, §IV-A, §I | [A5-R10](../a5-installation-recovery/requirements.md#a5-r10), [A5-R12](../a5-installation-recovery/requirements.md#a5-r12) | The vehicle reports them itself. No tamper-evident storage is described. |
| [M15](#m15) | [S37](../../studies.md#s37) §I | [A5-R07](../a5-installation-recovery/requirements.md#a5-r07) | No mechanism, no authentication of the state, no limit on scope or duration, no confirmed restore. The window is not analyzed. |
| [M16](#m16) | [S37](../../studies.md#s37) C1, C2; [S15](../../studies.md#s15) §1.1 | None | [S37](../../studies.md#s37) allows both agents in one ECU (C1), which weakens the separation. [S15](../../studies.md#s15) says that a target may verify only partially (§1.3.2). |
| [M17](#m17) | [S15](../../studies.md#s15) §1.3.2, §5 | [A2-R03](../a2-backend-distribution/requirements.md#a2-r03) | The key mode is not stated. Only an application on the primary ECU was updated. |
| [M18](#m18) | [S15](../../studies.md#s15) §1.3.2, §8 | [A2-R09](../a2-backend-distribution/requirements.md#a2-r09) | Compromise of the time source is not analyzed ([ED6](system-model.md#ed6)). |
| [M19](#m19) | [S15](../../studies.md#s15) Fig. B.22 | None | No mechanism is named, only examples. |
| [M20](#m20) | [S15](../../studies.md#s15) Fig. B.22 | None | No mechanism is named. |
| [M21](#m21) | [S15](../../studies.md#s15) Fig. B.22 | None | No mechanism is named. |
| [M22](#m22) | [S15](../../studies.md#s15) Figs. B.22, C.23 | None | No mechanism is named. |
| [M23](#m23) | [S15](../../studies.md#s15) Fig. C.23 | [A5-R01](../a5-installation-recovery/requirements.md#a5-r01), [A5-R06](../a5-installation-recovery/requirements.md#a5-r06) (rollback only, not denial of service) | Appears only in the requirement for the penetration test. Recovery of an installation belongs to the stage on [installation, activation and recovery](../a5-installation-recovery/README.md). |
| [M24](#m24) | [S15](../../studies.md#s15) Fig. C.23 | [A3-R01](../a3-delivery-path/requirements.md#a3-r01), [A3-R02](../a3-delivery-path/requirements.md#a3-r02) | No mechanism or configuration. |
| [M25](#m25) | [S37](../../studies.md#s37) P3, C1, R1 | [A3-R02](../a3-delivery-path/requirements.md#a3-r02) | Depends on the certificate authority ([ED1](system-model.md#ed1)) and on revocation ([M13](#m13)). |
| [M26](#m26) | [S37](../../studies.md#s37) P6, C1 | None | The method of authentication is not specified. |
| [M27](#m27) | [S37](../../studies.md#s37) entry R, R5 | None | A supplier insider with legitimate access is not stopped. |
| [M28](#m28) | [S37](../../studies.md#s37) entry R, R2 | None | [S37](../../studies.md#s37) itself names a limited potential for code review at suppliers (entry R). |
| [M29](#m29) | [S15](../../studies.md#s15) §4.2, Fig. 12 | None | No selection of controls for each layer. |
| [M30](#m30) | [S15](../../studies.md#s15) §§4 to 8 | None | The threat list is generic: the 20 threats it publishes contain no rollback, mix-and-match or key compromise. Mitigations are requirement text, and verification is one test. |

## Status of each threat

The status is based only on the mitigations above. **Mitigated**: every attack path in the threat row is covered, at least by design. **Partially mitigated**: some paths are covered, or the threat is only detected or recovered from. **Not mitigated**: nothing prevents, detects or recovers from it. The last column says what the mitigations leave open.

| Threat | Mitigations | Status | What remains |
| --- | --- | --- | --- |
| <a id="t1-treatment"></a> T1 | [M1](#m1), [M2](#m2), [M3](#m3), [M6](#m6), [M7](#m7), [M8](#m8), [M9](#m9), [M17](#m17) | Partially mitigated | A compromised entity can still block updates. The other entities stop malicious software, except when the key service is compromised: its leaked keys then work for an attacker with physical access, and only the end-node check stops an image ([S37](../../studies.md#s37) P4). |
| <a id="t2-treatment"></a> T2 | [M2](#m2), [M6](#m6), [M7](#m7), [M8](#m8), [M9](#m9) | Partially mitigated | Falls back on end-node checks. ECUs without them are exposed ([T13](threats.md#t13)). |
| <a id="t3-treatment"></a> T3 | [M3](#m3), [M6](#m6), [M10](#m10), [M11](#m11), [M12](#m12), [M13](#m13), [M17](#m17) | Partially mitigated | An authorized insider with key access is not stopped, and [S37](../../studies.md#s37) does not say how or when a revocation reaches the vehicle. |
| <a id="t4-treatment"></a> T4 | [M27](#m27), [M28](#m28) | Partially mitigated | Procedural controls only. |
| <a id="t5-treatment"></a> T5 | [M1](#m1), [M13](#m13), [M16](#m16), [M25](#m25) | Partially mitigated | Malicious files are not executed, but blocking an update remains possible ([S37](../../studies.md#s37) C1). A compromised tool is revoked once it is found. |
| <a id="t6-treatment"></a> T6 | [M1](#m1), [M12](#m12), [M18](#m18), [M24](#m24) | Partially mitigated | [S37](../../studies.md#s37) has no downgrade rule and no replay analysis, so replay and rollback within the validity time are not mitigated. |
| <a id="t7-treatment"></a> T7 | [M4](#m4), [M5](#m5), [M6](#m6), [M16](#m16) | Partially mitigated | Blocking of updates "might be possible" even with the security module intact. |
| <a id="t8-treatment"></a> T8 | [M4](#m4), [M5](#m5), [M6](#m6), [M11](#m11), [M13](#m13) | Partially mitigated | Physical compromise of the security module gives keys that are valid for one vehicle. Side channels are not considered. |
| <a id="t9-treatment"></a> T9 | [M15](#m15) | Partially mitigated | The mitigation is stated as a need, without a mechanism, and the window is not modeled. |
| <a id="t10-treatment"></a> T10 | [M3](#m3), [M21](#m21), [M22](#m22), [M23](#m23) | Partially mitigated | Three of the four mitigations are requirement text. Jamming and blocking inside the vehicle remain, and the vehicle stays unpatched. |
| <a id="t11-treatment"></a> T11 | [M14](#m14) | Partially mitigated | The vehicle reports for itself, and no tamper-evident storage is described. |
| <a id="t12-treatment"></a> T12 | [M19](#m19), [M20](#m20) | Partially mitigated | Requirement text: no mechanism is named. |
| <a id="t13-treatment"></a> T13 | None | Not mitigated | [S37](../../studies.md#s37) accepts this risk (§IV-C: legacy systems are "always at risk"). Legacy ECUs stay exposed once backend entities or keys fall. |
| <a id="t14-treatment"></a> T14 | [M11](#m11), [M13](#m13), [M25](#m25), [M26](#m26) | Mitigated | Depends on the certificate authority ([ED1](system-model.md#ed1)) and on revocation reaching the vehicle. |
| <a id="t15-treatment"></a> T15 | [M1](#m1), [M4](#m4), [M27](#m27) | Partially mitigated | Source code is protected only by restricted access. |

In total, 13 threats are partially mitigated, one is mitigated ([T14](threats.md#t14)) and one is not mitigated ([T13](threats.md#t13)).

## Requirement that no mitigation satisfies

[REF-R07](requirements.md#ref-r07) (right target, compatible, and no change to certified systems) comes from the regulation as [S15](../../studies.md#s15) summarizes it, and neither study gives a mechanism for it. The stages carry the technical part ([A1-R16](../a1-production-release/requirements.md#a1-r16), [A2-R17](../a2-backend-distribution/requirements.md#a2-r17)). See [gaps.md](gaps.md).
