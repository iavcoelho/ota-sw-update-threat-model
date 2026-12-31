# Installation, activation and recovery

This folder holds the complete threat model of the last stage of an over-the-air (OTA) update: what happens on the vehicle or device once an update has arrived. It is the material behind Subsection 3.5 of the article. [Back to the repository overview](../../README.md).

## Scope

**Covered.** The installation procedure, the storage of the old and the new image, all-or-nothing installation across several electronic control units (ECUs, the computers of a vehicle), activation and commit, checks after installation, recovery after a failure, protection against older versions at installation, the conditions for installing, and staged rollout to a fleet.

**Not covered.** Who may install, including the consent of the owner and the attestation that releases the vehicle to drive, belongs to the stage on [device-side identity, authorization and attestation](../a4-device-identity-attestation/README.md). How the update reaches the vehicle belongs to the stage on the [delivery path](../a3-delivery-path/README.md).

## Studies

Four primary studies drive the requirements, assets, threats and mitigations. Eight secondary studies, whose main contribution lies in another stage, only support what the primary studies establish. [S37](../../studies.md#s37) is cited for context in the synthesis, and nothing in the model relies on it.

| Study | Role | What it brings to this stage |
| --- | --- | --- |
| [S08](synthesis.md#s08) | Primary | Two-phase commit across the zone controllers of a vehicle |
| [S27](synthesis.md#s27) | Primary | Two partitions with a watchdog revert, a protected version state and preconditions |
| [S31](synthesis.md#s31) | Primary | Staged rollout to a fleet |
| [S39](synthesis.md#s39) | Primary | Update of a single microcontroller with two partitions |
| [S03](synthesis.md#s03) | Secondary | Installation in four steps with named errors |
| [S10](synthesis.md#s10) | Secondary | Tests with an older package and an interrupted download |
| [S11](synthesis.md#s11) | Secondary | Highest authorized version kept on a ledger |
| [S13](synthesis.md#s13) | Secondary | Installation while stationary, with exceptions |
| [S25](synthesis.md#s25) | Secondary | No driving until every controller is attested |
| [S26](synthesis.md#s26) | Secondary | Installation key released only when signed conditions hold |
| [S28](synthesis.md#s28) | Secondary | Bank swap with self-test, and downgrade trials |
| [S29](synthesis.md#s29) | Secondary | Two rotating slots, and one recorded fallback |

Full references are in the [list of studies](../../studies.md).

## Key figures

| Item | Total | Detail |
| --- | --- | --- |
| Studies | 12 | 4 primary, 8 secondary |
| [Requirements](requirements.md) | 12 | 7 reported by a primary study, 5 inferred. 3 met in full on paper, 6 in part, 3 not met |
| [Assets](system-model.md#assets) | 11 | |
| [Trust boundaries](system-model.md#trust-boundaries) | 4 | |
| Other elements of the [system model](system-model.md) | | 7 external dependencies, 8 trust levels, 5 entry points, 2 exit points |
| [Data-flow diagram](diagrams.md) | | 17 elements and 18 flows ([F1](diagrams.md#f1) to [F17](diagrams.md#f17), one of them split into [F9a](diagrams.md#f9a) and [F9b](diagrams.md#f9b)) |
| [Threats](threats.md) | 12 | None fully mitigated, 7 partially mitigated, 5 not mitigated |
| [Mitigations](mitigations.md) | 9 | 6 prevent, 2 detect, 1 recovers. |

## Main findings

- No study cuts power during a write or a switch of the boot selection, or boots a deliberately faulty image to exercise the revert.
- [S08](../../studies.md#s08) is the only primary design for all-or-nothing installation across several controllers. It defines neither a timeout for votes nor the recovery of a failed coordinator.
- No primary study says when the installed-version state advances relative to an automatic revert. The forced revert ([T6](threats.md#t6)) is an inference of this review, not a published attack.

## Files

The model follows the four steps of the OWASP threat modeling process: describe the system, find the threats, choose countermeasures, and assess the result.

| File | Content | OWASP step |
| --- | --- | --- |
| [synthesis.md](synthesis.md) | What each study proposes, assumes and evaluates | |
| [requirements.md](requirements.md) | The 12 security requirements and their basis | |
| [system-model.md](system-model.md) | External dependencies, trust levels, entry and exit points, assets, trust boundaries | 1 |
| [diagrams.md](diagrams.md) | Data-flow diagram, state machine of one target, commit across several targets | 1 |
| [threats.md](threats.md) | The 12 threats, how each study treats them, and STRIDE for every element | 2 |
| [attack-defense-trees.md](attack-defense-trees.md) | Three trees of attacker goals, steps and defenses | 2 and 3 |
| [mitigations.md](mitigations.md) | The nine mitigations and the status of each threat | 3 |
| [gaps.md](gaps.md) | Comparison of the designs, gaps and limits | 4 |

## How to read the files

Requirements are numbered [A5-R01](requirements.md#a5-r01) to [A5-R12](requirements.md#a5-r12) here, and R01 to R12 in the article. All other identifiers are local to this stage, so [T4](threats.md#t4) here is not T4 of another stage. The prefixes, the attacker capabilities and the STRIDE letters are explained in the [repository overview](../../README.md#how-to-read-the-identifiers). To follow one threat, start at its row in [threats.md](threats.md), and use its status link to reach what answers it and what remains.

The label [review inference] marks what this review concluded and no study states.
