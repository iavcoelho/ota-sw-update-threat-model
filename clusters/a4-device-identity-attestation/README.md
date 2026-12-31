# Device-side identity, authorization and attestation

This folder holds the complete threat model of one stage of an over-the-air (OTA) update: how a device proves who it is, who decides that it may receive or install an update, and how it proves which software it runs. It is the material behind Subsection 3.4 of the article. [Back to the repository overview](../../README.md).

## Scope

**Covered.** The identity and credentials of a device or controller and how they are provisioned, renewed and revoked; the authorization to receive an update or the key that decrypts it; the check of the update's origin by the device, or by a trust anchor in the vehicle on its behalf; the attestation of the software that runs, including its use to release the vehicle to drive; and the consent of the owner. Attestation means evidence, bound to a protected key, of which software a device runs.

**Not covered.** Building and signing an update belongs to the stage on [software production and release](../a1-production-release/README.md), and the protection of the backend in general to the stage on the [backend](../a2-backend-distribution/README.md). Transport, including an impersonated update server, belongs to the stage on the [delivery path](../a3-delivery-path/README.md). Installation, the protection against older versions at installation, and recovery belong to the stage on [installation, activation and recovery](../a5-installation-recovery/README.md).

## Studies

Thirteen primary studies drive the requirements, assets, threats and mitigations. Eleven secondary studies, whose main contribution lies in another stage, only support what the primary studies establish.

| Study | Role | What it brings to this stage |
| --- | --- | --- |
| [S04](synthesis.md#s04) | Primary | A blockchain between cloud and vehicle, with hashes of firmware versions on the chain |
| [S13](synthesis.md#s13) | Primary | Owner consent and a class for critical updates, with purely symmetric protection |
| [S16](synthesis.md#s16) | Primary | A trust score computed by the server for each transaction |
| [S17](synthesis.md#s17) | Primary | Device identity from a hardware property (PUF), with a blockchain |
| [S18](synthesis.md#s18) | Primary | A key per controller and per update, independent of the gateway on the update path |
| [S19](synthesis.md#s19) | Primary | Decentralized identifiers and revocable credentials on a ledger |
| [S21](synthesis.md#s21) | Primary | A certificate bound to the bus timing of a controller, with the gateway as key authority |
| [S25](synthesis.md#s25) | Primary | Attestation of every controller before the vehicle may drive |
| [S26](synthesis.md#s26) | Primary | A security chip in the vehicle that verifies on behalf of the controllers |
| [S28](synthesis.md#s28) | Primary | Signature check on the device and revocation of a group key on a ledger, with executed attacks |
| [S32](synthesis.md#s32) | Primary | Admission to tiers by possession of a shared key |
| [S38](synthesis.md#s38) | Primary | Isolated execution environments on the server and on the controller |
| [S43](synthesis.md#s43) | Primary | A registry of the manufacturer that blocks sessions and regions |
| [S05](synthesis.md#s05) | Secondary | Verification of a signed hash tree on a controller |
| [S08](synthesis.md#s08) | Secondary | Signature check at the telematics unit |
| [S11](synthesis.md#s11) | Secondary | Signature, proof and version check against a ledger |
| [S12](synthesis.md#s12) | Secondary | Signature of an anonymous group of developers |
| [S24](synthesis.md#s24) | Secondary | Combined signature and encryption, checked again in the vehicle |
| [S27](synthesis.md#s27) | Secondary | Certificate per vehicle and attestation of the gateway |
| [S30](synthesis.md#s30) | Secondary | Check of a verification node's signature |
| [S33](synthesis.md#s33) | Secondary | Key release only to vehicles on an eligibility list |
| [S36](synthesis.md#s36) | Secondary | Signature checked by a smart contract, hash by the owner |
| [S37](synthesis.md#s37) | Secondary | Requirements on verification at the end node and on protected keys |
| [S42](synthesis.md#s42) | Secondary | A group key shared by the controllers of a bus |

Full references are in the [list of studies](../../studies.md).

## Key figures

| Item | Total | Detail |
| --- | --- | --- |
| Studies | 24 | 13 primary, 11 secondary |
| [Requirements](requirements.md) | 27 | 17 reported by a primary study, 5 reported with an inferred part, 5 inferred. 4 are satisfied by no mitigation: [A4-R03](requirements.md#a4-r03), [A4-R20](requirements.md#a4-r20), [A4-R25](requirements.md#a4-r25), [A4-R27](requirements.md#a4-r27) |
| [Assets](system-model.md#assets) | 18 | 2 without a threat: [AS04](system-model.md#as04), [AS14](system-model.md#as14) |
| [Trust boundaries](system-model.md#trust-boundaries) | 7 | |
| Other elements of the [system model](system-model.md) | | 6 external dependencies, 9 trust levels, 13 entry points (plus [EP1.1](system-model.md#ep1-1)), 7 exit points |
| [Data-flow diagram](diagrams.md) | | 16 elements and 18 flows ([F1](diagrams.md#f1) to [F18](diagrams.md#f18)) |
| [Threats](threats.md) | 19 | 3 mitigated in at least one design ([T1](threats.md#t1), [T3](threats.md#t3), [T17](threats.md#t17)), 13 partially mitigated, 3 not mitigated ([T13](threats.md#t13), [T14](threats.md#t14), [T19](threats.md#t19)) |
| [Mitigations](mitigations.md) | 35 | 31 prevent, 3 detect, 1 recovers |

## Main findings

- Only [S25](../../studies.md#s25) ties the evidence of a device to its loaded software and to the drive state, and it does so at boot time only.
- The designs place the decision in very different parts: an anchor in the vehicle, an isolated part of the device, a server, or a ledger. Each placement leaves something that the device cannot detect ([diagram 2](diagrams.md#diagram-2-where-the-decision-sits-and-what-the-device-must-trust)).
- No primary study describes a device or anchor that checks, when it verifies an update, whether a signing key or credential it relies on has been revoked ([A4-R25](requirements.md#a4-r25)). None says what happens when the authorization service is unreachable ([A4-R20](requirements.md#a4-r20)).

## Files

The model follows the four steps of the OWASP threat modeling process: describe the system, find the threats, choose countermeasures, and assess the result.

| File | Content | OWASP step |
| --- | --- | --- |
| [synthesis.md](synthesis.md) | What each study proposes, assumes and evaluates | |
| [requirements.md](requirements.md) | The 27 security requirements and their basis | |
| [system-model.md](system-model.md) | External dependencies, trust levels, entry and exit points, assets, trust boundaries | 1 |
| [diagrams.md](diagrams.md) | Data-flow diagram, four placements of the decision, coverage of the threats | 1 and 3 |
| [threats.md](threats.md) | The 19 threats, how each study treats them, and STRIDE for every element | 2 |
| [attack-defense-trees.md](attack-defense-trees.md) | Four trees of attacker goals, steps and defenses | 2 and 3 |
| [mitigations.md](mitigations.md) | The 35 mitigations and the status of each threat | 3 |
| [gaps.md](gaps.md) | Comparison of the designs, gaps and limits | 4 |

## How to read the files

Requirements are numbered [A4-R01](requirements.md#a4-r01) to [A4-R27](requirements.md#a4-r27) here, and R01 to R27 in the article. All other identifiers are local to this stage, so [T4](threats.md#t4) here is not T4 of another stage. The prefixes, the attacker capabilities and the STRIDE letters are explained in the [repository overview](../../README.md#how-to-read-the-identifiers). To follow one threat, start at its row in [threats.md](threats.md), and use its status link to reach what answers it and what remains.

The label [review inference] marks what this review concluded and no study states.
