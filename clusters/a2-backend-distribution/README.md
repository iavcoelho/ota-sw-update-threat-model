# Backend, repository and distribution infrastructure

This folder holds the complete threat model of the second stage of an over-the-air (OTA) update: what happens between the release of an update and its delivery to the vehicle or device. It is the material behind Subsection 3.2 of the article. [Back to the repository overview](../../README.md).

## Scope

**Covered.** Upload to the repository, release approval, the ledger that anchors a reference value, the distributors and storage nodes that serve images, notification and freshness, and the backend's own keys and records.

**Not covered.** Building the firmware belongs to the stage on [software production and release](../a1-production-release/README.md), except where an on-site gateway both builds and redistributes it. The security of each transport hop belongs to the stage on the [delivery path](../a3-delivery-path/README.md). What the device checks belongs to the stage on [device-side identity, authorization and attestation](../a4-device-identity-attestation/README.md), and installation to the stage on [installation, activation and recovery](../a5-installation-recovery/README.md). One device-side check is kept here, the check of an image against the backend's reference ([M4](mitigations.md#m4)), because it is what makes the backend's signature or ledger entry effective.

## Studies

Ten primary studies drive the requirements, assets, threats and mitigations. Six secondary studies, whose main contribution lies in another stage, only support what the primary studies establish.

| Study | Role | What it brings to this stage |
| --- | --- | --- |
| [S02](synthesis.md#s02) | Primary | Radio broadcast of the update, with a public ledger and decentralized storage |
| [S06](synthesis.md#s06) | Primary | An on-site gateway that builds and redistributes firmware |
| [S07](synthesis.md#s07) | Primary | Mesh distribution with a freshness check |
| [S11](synthesis.md#s11) | Primary | Approval by a quorum of validators, and several delivery paths |
| [S20](synthesis.md#s20) | Primary | A vendor-run membership server with peer-to-peer distribution |
| [S22](synthesis.md#s22) | Primary | A ledger run by the vehicle maker as a second source of the hash |
| [S23](synthesis.md#s23) | Primary | Distribution by untrusted brokers, with signed proof of delivery |
| [S30](synthesis.md#s30) | Primary | A single release-endorsing node, encrypted chunks and delegated publishing |
| [S35](synthesis.md#s35) | Primary | Split signing roles, with third-party stations that cache images |
| [S40](synthesis.md#s40) | Primary | A backend that signs, encrypts and distributes to the vehicle |
| [S09](synthesis.md#s09) | Secondary | A public log of releases that detects a misused key |
| [S12](synthesis.md#s12) | Secondary | A ledger record signed by an anonymous group of developers |
| [S29](synthesis.md#s29) | Secondary | A gateway that checks the version before relaying |
| [S31](synthesis.md#s31) | Secondary | Consensus among edge nodes |
| [S36](synthesis.md#s36) | Secondary | Signed update messages on a public ledger |
| [S43](synthesis.md#s43) | Secondary | Clusters of ledger nodes that replace failing members |

Full references are in the [list of studies](../../studies.md).

## Key figures

| Item | Total | Detail |
| --- | --- | --- |
| Studies | 16 | 10 primary, 6 secondary |
| [Requirements](requirements.md) | 17 | 16 have at least one mitigation, [A2-R11](requirements.md#a2-r11) has none |
| [Assets](system-model.md#assets) | 10 | No threat targets [AS10](system-model.md#as10) |
| [Trust boundaries](system-model.md#trust-boundaries) | 8 |  |
| Other elements of the [system model](system-model.md) |  | 7 external dependencies, 10 trust levels, 10 entry points ([EP1](system-model.md#ep1) has two parts), 6 exit points |
| [Data-flow diagram](diagrams.md) |  | 15 elements, 6 of them data stores, and 14 flows |
| [Threats](threats.md) | 19 | 4 mitigated on paper, 12 partially mitigated, 3 not mitigated |
| [STRIDE table](threats.md#stride-for-every-element) | 107 cells that apply | 38 have no threat that a primary study grounds |
| [Mitigations](mitigations.md) | 19 | 15 prevent, 4 detect, none recovers |
| Mitigations with an attack run against them | 2 | [M4](mitigations.md#m4) and [M14](mitigations.md#m14) |
| [Attack-defense trees](attack-defense-trees.md) | 5 | They cover all threats and mitigations |

## Main findings

- In four designs ([S40](../../studies.md#s40), [S07](../../studies.md#s07), [S20](../../studies.md#s20), [S30](../../studies.md#s30)), one backend entity signs or endorses what devices check and also serves the image or points to it. Its compromise is enough to install arbitrary software ([T1](threats.md#t1)).
- The compromise of several backend roles at once ([T2](threats.md#t2)) is excluded by assumption in [S35](../../studies.md#s35) and [S22](../../studies.md#s22), and no study analyzes a compromised identity authority ([T15](threats.md#t15)).
- A ledger does not remove the need to trust the backend when the backend writes to it. Only [S11](../../studies.md#s11) spreads the authority to publish over a quorum of validators, and only as a design with an unspecified threshold and unspecified admission.
- Constrained devices read the ledger through an intermediary ([T10](threats.md#t10)). [S11](../../studies.md#s11) designs a partial defense and leaves the source of the block header trusted.

## Files

The model follows the four steps of the OWASP threat modeling process: describe the system, find the threats, choose countermeasures, and assess the result.

| File | Content | OWASP step |
| --- | --- | --- |
| [synthesis.md](synthesis.md) | What each study proposes, assumes and evaluates |  |
| [requirements.md](requirements.md) | The 17 security requirements and their sources |  |
| [system-model.md](system-model.md) | External dependencies, trust levels, entry and exit points, assets, trust boundaries | 1 |
| [diagrams.md](diagrams.md) | Data-flow diagram, as an overview and four detail views | 1 |
| [threats.md](threats.md) | The 19 threats, how the studies treat them, and STRIDE for every element | 2 |
| [attack-defense-trees.md](attack-defense-trees.md) | Five trees of attacker goals, steps and defenses | 2 and 3 |
| [mitigations.md](mitigations.md) | The 19 mitigations and the status of each threat | 3 |
| [gaps.md](gaps.md) | Comparison of the designs, gaps and limits | 4 |

## How to read the files

Requirements are numbered [A2-R01](requirements.md#a2-r01) to [A2-R17](requirements.md#a2-r17) here, and R01 to R17 in the article. All other identifiers are local to this stage, so [T4](threats.md#t4) here is not [T4](threats.md#t4) of another stage. The prefixes, the attacker capabilities and the STRIDE letters are explained in the [repository overview](../../README.md#how-to-read-the-identifiers). To follow one threat, start at its row in [threats.md](threats.md), and use its status link to reach what answers it and what remains.

The label [review inference] marks what this review concluded and no study states.
