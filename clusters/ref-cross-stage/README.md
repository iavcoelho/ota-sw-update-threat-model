# Cross-stage reference architectures

This folder holds the threat model of the update pipeline as a whole, built from the two studies whose main contribution covers several stages at once, and the page that compares the five stages with each other. It is the material behind Subsection 3.6 of the article. [Back to the repository overview](../../README.md).

## Scope

**Covered.** The complete path of an over-the-air (OTA) update, from the code of a supplier to the image on an electronic control unit (ECU, one of the computers of a vehicle): how the roles of the backend are separated, how a package stays protected from its source to the vehicle, what happens when one or several entities are compromised, and how security is managed over the lifecycle. This folder holds only what no single stage owns in full.

**Not covered.** The detail of each stage is in its own folder: [production and release](../a1-production-release/README.md) (A1), [backend and distribution](../a2-backend-distribution/README.md) (A2), [delivery path](../a3-delivery-path/README.md) (A3), [device identity, authorization and attestation](../a4-device-identity-attestation/README.md) (A4), and [installation, activation and recovery](../a5-installation-recovery/README.md) (A5). This is the only folder that refers to entries of other folders.

## Studies

Both studies are primary, and there is no secondary study. They also appear as secondary studies in some stages, listed in the [list of studies](../../studies.md).

| Study | Role | What it brings |
| --- | --- | --- |
| [S37](synthesis.md#s37) | Primary | Thirteen security requirements and a threat assessment, entity by entity, for a reference architecture with separated roles |
| [S15](synthesis.md#s15) | Primary | A process based on the standard ISO/SAE 21434 and the regulation UN R155, applied to a prototype on a vendor platform |

## Key figures

| Item | Total | Detail |
| --- | --- | --- |
| [Requirements](requirements.md) | 11 | 8 reported by a study, 3 inferred. 10 have a mitigation, at least in part; [REF-R07](requirements.md#ref-r07) has none |
| [Assets](system-model.md#assets) | 12 | [AS12](system-model.md#as12) has no threat |
| [Trust boundaries](system-model.md#trust-boundaries) | 7 | |
| Other elements of the [system model](system-model.md) | | 7 external dependencies, 11 trust levels, 6 entry points, 4 exit points |
| [Data-flow diagram](diagrams.md) | | 21 elements and 21 flows |
| [Threats](threats.md) | 15 | 1 mitigated ([T14](threats.md#t14)), 13 partially mitigated, 1 not mitigated ([T13](threats.md#t13)) |
| [Mitigations](mitigations.md) | 30 | 17 prevent, 8 detect, 3 recover, 2 are process frameworks |

For the five stages together, [cross-stage.md](cross-stage.md) counts 92 requirements, 84 threats and 100 mitigations. The entries of this folder are not part of these totals, because they restate parts of the stages.

## Main findings

**From the two studies**

- [S37](../../studies.md#s37) is an architecture with a threat assessment. [S15](../../studies.md#s15) applies a process for the whole lifecycle to a vendor platform.
- In [S37](../../studies.md#s37), a compromised producer entity can still block updates, and older ECUs that cannot verify software stay exposed.
- The separation of roles has an exception. A compromised key service, together with physical access, can lead to malicious software on an ECU without a check of its own ([T1](threats.md#t1), [T13](threats.md#t13)).
- Attacks known from update frameworks, such as rollback and freeze, are barely covered ([T6](threats.md#t6)), and the time in which protections are lowered for an installation is not modeled by either study ([T9](threats.md#t9)).

**Across the stages**

- Of 84 threats, 9 are mitigated, 57 partially mitigated and 18 not mitigated.
- Tampering is the most frequent category (46 threats) and repudiation the least frequent (9).
- Revocation rarely reaches the device, and no requirement defines the safe state of a vehicle after a failed update.

## Files

The model follows the four steps of the OWASP threat modeling process: describe the system, find the threats, choose countermeasures, and assess the result.

| File | Content | OWASP step |
| --- | --- | --- |
| [cross-stage.md](cross-stage.md) | Comparison of the five stages: shared requirements, hand-over points, coverage matrices and repeated gaps | 4 |
| [synthesis.md](synthesis.md) | What each study proposes, assumes and evaluates, and how the names of the studies map to the generic terms | |
| [requirements.md](requirements.md) | The 11 cross-stage requirements, and a trace of the requirements of [S37](../../studies.md#s37) | |
| [system-model.md](system-model.md) | External dependencies, trust levels, entry and exit points, assets, trust boundaries | 1 |
| [diagrams.md](diagrams.md) | Data-flow diagram of the pipeline, STRIDE map of the stages, and the chain of barriers | 1 |
| [threats.md](threats.md) | The 15 threats, how each study treats them, and STRIDE for every element | 2 |
| [attack-defense-trees.md](attack-defense-trees.md) | Three trees of attacker goals, steps and defenses | 2 and 3 |
| [mitigations.md](mitigations.md) | The 30 mitigations and the status of each threat | 3 |
| [gaps.md](gaps.md) | Comparison of the studies, gaps and limits | 4 |

## How to read the files

Requirements are numbered [REF-R01](requirements.md#ref-r01) to [REF-R11](requirements.md#ref-r11). All other identifiers are local to this folder, so [T4](threats.md#t4) here is not [T4](threats.md#t4) of a stage. An identifier with a stage in front, such as [A1-T4](../a1-production-release/threats.md#t4), belongs to that stage. The prefixes, the attacker capabilities and the STRIDE letters are explained in the [repository overview](../../README.md#how-to-read-the-identifiers). To follow one threat, start at its row in [threats.md](threats.md), and use its status link to reach what answers it and what remains.

The label [review inference] marks what this review concluded and no study states.
