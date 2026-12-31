# Requirements

This file lists the 11 cross-stage security requirements (research question RQ1), each with the study sections it was derived from, its counterparts in the stages, and the mitigations that satisfy it. It ends with a trace of the requirements of [S37](../../studies.md#s37) through all stages. [Back to the overview of this folder](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. IDS/IPS: intrusion detection and prevention system. HSM: hardware security module, a protected device for keys. TEE: trusted execution environment, an isolated part of a processor. UN R155 and UN R156: the United Nations regulations on vehicle cybersecurity and on vehicle software updates.

## How to read the list

These requirements hold what no single stage owns in full. The requirements that belong to one stage are in the folder of that stage and are not repeated here. Where a stage carries a part of a requirement, the column **In the stages** links to it. How the requirements of all stages fit together is shown in [cross-stage.md](cross-stage.md#requirements-that-span-stages).

The words MUST and SHOULD mark what is mandatory and what is recommended. The **basis** says how each requirement relates to the two studies:

- **Reported**: a study states this property.
- **Inferred**: this review derived it from what the studies name or leave open. No study states it in this form.

Eight requirements are reported and three are inferred ([REF-R04](#ref-r04), [REF-R08](#ref-r08), [REF-R10](#ref-r10)). **Satisfied by** names the [mitigations](mitigations.md) that satisfy the requirement, or a part of it. All of these mitigations are designs, so none of them was shown to work. [REF-R07](#ref-r07) is satisfied by none.

The numbers R1 to R13, P1 to P6, R and C1 to C3 after [S37](../../studies.md#s37) are the numbers that the study gives to its own requirements and threat entries.

## Requirement list

| ID | Short name | Requirement | Basis | In the stages | Satisfied by |
| --- | --- | --- | --- | --- | --- |
| <a id="ref-r01"></a>REF-R01 | Authenticated and encrypted communication | Backend entities and in-vehicle entities directly related to the update framework MUST authenticate each other and encrypt their communication following best practice. Algorithms and key lifetimes SHOULD be chosen so that they can be replaced, for example with a validity time on key material and room for quantum-resistant algorithms. Session keys MUST NOT remain valid beyond the validity time of the update package they protect. | Reported: [S37](../../studies.md#s37) R1, R11, R13b; [S15](../../studies.md#s15) Fig. C.23 (secure communication channels) | [A3-R01](../a3-delivery-path/requirements.md#a3-r01), [A3-R02](../a3-delivery-path/requirements.md#a3-r02) (delivery hops); [A1-R04](../a1-production-release/requirements.md#a1-r04) (revocable signing keys) | [M12](mitigations.md#m12), [M24](mitigations.md#m24), [M25](mitigations.md#m25), [M26](mitigations.md#m26); [M11](mitigations.md#m11) (in part) |
| <a id="ref-r02"></a>REF-R02 | Detection with a defined reaction | Anomalies and known attacks on backend entities and on the in-vehicle update agents MUST be detected, and a detection MUST trigger a defined reaction that keeps the update service available. | Reported: [S37](../../studies.md#s37) R4, R7, R9 | [A2-R10](../a2-backend-distribution/requirements.md#a2-r10) and [A5-R06](../a5-installation-recovery/requirements.md#a5-r06) (parts only) | [M3](mitigations.md#m3), [M9](mitigations.md#m9) |
| <a id="ref-r03"></a>REF-R03 | No single point of compromise | Compromise of any single entity, backend or in-vehicle, MUST NOT by itself allow malicious software to be installed. | Reported: [S37](../../studies.md#s37) §IV-C, R5, R6, R8, R12; [S15](../../studies.md#s15) §1.3.2 (delegation of roles, asserted) | [A4-R23](../a4-device-identity-attestation/requirements.md#a4-r23) (check at the end node); [A2-R03](../a2-backend-distribution/requirements.md#a2-r03) (separate signing roles) | [M1](mitigations.md#m1), [M2](mitigations.md#m2), [M4](mitigations.md#m4), [M5](mitigations.md#m5), [M6](mitigations.md#m6), [M7](mitigations.md#m7), [M17](mitigations.md#m17) |
| <a id="ref-r04"></a>REF-R04 | Limited window of lowered protection | Where installation needs firewalls or IDS/IPS lowered or an ECU in programming mode, the reduced protection MUST be limited in scope and duration, entered only in a vehicle state that is secure and offline, and restored afterwards with confirmation. | Inferred: [S37](../../studies.md#s37) §I, P4 | [A5-R07](../a5-installation-recovery/requirements.md#a5-r07) (preconditions of installation) | [M15](mitigations.md#m15) (entry state only) |
| <a id="ref-r05"></a>REF-R05 | Security over the lifecycle | Security MUST be engineered over the lifecycle: item definition, risk analysis, goals and claims, a cybersecurity concept, and verification and validation, with traceability from threat to requirement to test. Retained or shared risks MUST be recorded as claims and monitored. | Reported: [S15](../../studies.md#s15) §§4.1, 4.2.3, 8; [S37](../../studies.md#s37) R2 | [A1-R10](../a1-production-release/requirements.md#a1-r10) (independent assessment, a part) | [M28](mitigations.md#m28), [M30](mitigations.md#m30) |
| <a id="ref-r06"></a>REF-R06 | Trustworthy software identification | Software identification and interdependencies MUST be unique and readable through a standard interface. Unauthorized alteration of software identification MUST be prevented, and the update process, including the version set before and after, MUST be stored. | Reported: [S15](../../studies.md#s15) §3.3 (UN R156, as [S15](../../studies.md#s15) summarizes it); [S37](../../studies.md#s37) states before and after installation | [A5-R12](../a5-installation-recovery/requirements.md#a5-r12) (logs) | [M8](mitigations.md#m8), [M14](mitigations.md#m14) |
| <a id="ref-r07"></a>REF-R07 | Right target, compatible, and no change to certified systems | Updates MUST be addressed to identified target vehicles and configurations and MUST be checked for compatibility with the vehicle configuration. Updates MUST NOT alter certified safety-relevant systems. Changes relevant to approval MUST be recorded against the software identification. | Reported: [S15](../../studies.md#s15) §3.3 | [A1-R16](../a1-production-release/requirements.md#a1-r16), [A2-R17](../a2-backend-distribution/requirements.md#a2-r17) (the technical part); the threat of a faulty update is [A5-T4](../a5-installation-recovery/threats.md#t4) | None |
| <a id="ref-r08"></a>REF-R08 | Visible coverage of the regulation's layers | Coverage of the seven UN R155 layers (back-end servers, vehicle communication channels, update procedures, unintended human actions, external connectivity, vehicle data and code, hardening) by security controls SHOULD be visible, so that gaps can be identified. | Inferred: [S15](../../studies.md#s15) §4.2, Fig. 12 | None | [M29](mitigations.md#m29) |
| <a id="ref-r09"></a>REF-R09 | Updatable framework that leaves the ECUs intact | The framework itself MUST be updatable when requirements change, and SHOULD work without changing every ECU, leaving each ECU's own secure boot and signature checks intact and in use. Downloading SHOULD be isolated from the ECUs being updated. | Reported: [S37](../../studies.md#s37) §§III, IV; [S15](../../studies.md#s15) §1.1 | [A1-R13](../a1-production-release/requirements.md#a1-r13) (replacing the publisher's verification key, on the release side only) | [M6](mitigations.md#m6), [M16](mitigations.md#m16) |
| <a id="ref-r10"></a>REF-R10 | Automatic block on a deviation | A deviation between the update package and the signed software list MUST block the installation automatically. | Inferred: [S37](../../studies.md#s37) P2, P5, §IV-C | None | [M7](mitigations.md#m7) (the block is an extension made by this review) |
| <a id="ref-r11"></a>REF-R11 | Package readable only by its vehicle | An update package MUST be readable only by the vehicle it is made for, and the parties that store or distribute it MUST NOT be able to read it. Source code MUST be accessible only on a need-to-know basis. | Reported: [S37](../../studies.md#s37) §II, §IV, R5, entry R | [A2-R12](../a2-backend-distribution/requirements.md#a2-r12) (storage); [A3-R01](../a3-delivery-path/requirements.md#a3-r01), [A3-R04](../a3-delivery-path/requirements.md#a3-r04) (delivery path) | [M1](mitigations.md#m1), [M27](mitigations.md#m27) |

## Notes and limits

### REF-R01: Authenticated and encrypted communication

[S37](../../studies.md#s37) R1 and R11 say that the in-vehicle case and future maintainability "shall be considered". R11 declines to recommend algorithms, and R13b is the only freshness rule of [S37](../../studies.md#s37). No stage requires replaceable algorithms.

### REF-R02: Detection with a defined reaction

The stages carry only parts of it: [A2-R10](../a2-backend-distribution/requirements.md#a2-r10) asks for a fallback source on the distribution path, and [A5-R06](../a5-installation-recovery/requirements.md#a5-r06) for an automatic revert after a failed health check. No stage asks for intrusion detection, or for redundancy of the backend entities. The mechanism here is [M3](mitigations.md#m3).

### REF-R03: No single point of compromise

[S37](../../studies.md#s37) meets this with separate entities that hold separate keys, and with a final check at the end node ([M2](mitigations.md#m2), [M6](mitigations.md#m6)). It argues this for one entity at a time, and with several entities compromised it falls back on the protection of the end node ([T2](threats.md#t2)). The two studies admit two exceptions: the root key of the update framework ([S15](../../studies.md#s15) §1.3.2), and legacy ECUs that are reached with keys from a compromised key service ([S37](../../studies.md#s37) P4).

### REF-R04: Limited window of lowered protection

[S37](../../studies.md#s37) names the need and the state of the vehicle. It states neither a limit on the scope nor a restore step.

### REF-R05: Security over the lifecycle

[S37](../../studies.md#s37) R2 adds guidelines for secure development and positive, negative, vulnerability, fuzz and penetration testing. Both sources describe processes.

### REF-R06: Trustworthy software identification

[S15](../../studies.md#s15) gives the regulation second-hand and states no mechanism.

### REF-R07: Right target, compatible, and no change to certified systems

[S15](../../studies.md#s15) cites the summary of UN R156 by a consultancy for the first two sentences. The recording of updates that matter for approval is a separate sentence there.

### REF-R08: Visible coverage of the regulation's layers

[S15](../../studies.md#s15) uses the layers to organize its concept, and says that covering every area is not its objective (§4.2). It shows no selection of controls for each layer.

### REF-R10: Automatic block on a deviation

[S37](../../studies.md#s37) asks for a comparison with the signed list on the vehicle (P2) and answers deviations with "warning messages" (§IV-C). Its "allow or block" step (P5) is a different check, in which producer entities compare the list itself with an approved baseline. This review holds that the vehicle should block where it can decide.

### REF-R11: Package readable only by its vehicle

[S37](../../studies.md#s37) encrypts at the source, so that storage and distribution handle ciphertext only. For source code it asks only for limited access.

## <a id="trace"></a>Trace of the requirements of S37

[S37](../../studies.md#s37) states 13 general requirements that touch every stage. The table shows where this model carries each of them. The stages were derived from their own primary studies, so they carry related content that mostly does not cite [S37](../../studies.md#s37).

| Requirement of [S37](../../studies.md#s37) | Carried by |
| --- | --- |
| R1 Infrastructure and communication | [REF-R01](#ref-r01); part in [A3-R02](../a3-delivery-path/requirements.md#a3-r02) (mutual authentication on delivery hops) |
| R2 Code review, testing and validation | [REF-R05](#ref-r05); part in [A1-R10](../a1-production-release/requirements.md#a1-r10) (independent vulnerability assessment before deployment) |
| R3 Secure storage in an HSM | Part in [A1-R01](../a1-production-release/requirements.md#a1-r01) (signing keys only, as a recommendation; the requirement does not cite [S37](../../studies.md#s37)); [M10](mitigations.md#m10) for the rest |
| R4 Redundancy | [REF-R02](#ref-r02) for the backend entities; part in [A2-R10](../a2-backend-distribution/requirements.md#a2-r10) (fallback source on the distribution path) |
| R5 Least privilege | [REF-R03](#ref-r03); [REF-R11](#ref-r11) for source code |
| R6 Separation of duties | [REF-R03](#ref-r03); part in [A2-R03](../a2-backend-distribution/requirements.md#a2-r03) (separately keyed signing roles, as a recommendation; does not cite [S37](../../studies.md#s37)) |
| R7 State awareness | [REF-R02](#ref-r02); part in [A5-R06](../a5-installation-recovery/requirements.md#a5-r06) (automatic revert after a failed health check) |
| R8 Secure boot | Stated by no requirement. [REF-R03](#ref-r03) rests on it ([M5](mitigations.md#m5), [M6](mitigations.md#m6)), and [A4-R23](../a4-device-identity-attestation/requirements.md#a4-r23) covers the check of the origin on the device, not secure boot |
| R9 IDS/IPS | [REF-R02](#ref-r02); [A3-R10](../a3-delivery-path/requirements.md#a3-r10) covers only the logging of verification failures |
| R10 Fault tracing and forensics | Part in [A5-R12](../a5-installation-recovery/requirements.md#a5-r12) (installation and recovery events; does not cite [S37](../../studies.md#s37)). Time, source and other security events are stated by no requirement |
| R11 Secure algorithms | [REF-R01](#ref-r01) |
| R12 Authenticity of software (two validations with different keys, and certificate checks) | Part in [A4-R23](../a4-device-identity-attestation/requirements.md#a4-r23) (supported by [S37](../../studies.md#s37) §III), the check on the device. The second validation under a different key and the certificate checks are stated by no requirement ([M6](mitigations.md#m6), [M11](mitigations.md#m11)) |
| R13 Keys in the TEE (a), session-key validity tied to the package (b), authenticated calls (c) | [A4-R02](../a4-device-identity-attestation/requirements.md#a4-r02) for a and c (supported by [S37](../../studies.md#s37) §III); [REF-R01](#ref-r01) for b. The revocation check of the vehicle's public key in a is stated by no requirement ([M11](mitigations.md#m11)) |

Three properties are therefore covered by a mitigation of this model but by no requirement of it: secure boot of the components that install updates ([M5](mitigations.md#m5)), the second validation under a different key ([M6](mitigations.md#m6)), and the check of certificates and public keys for origin, validity period and revocation ([M11](mitigations.md#m11)).
