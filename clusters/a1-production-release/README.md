# A1: Software production and release

This folder holds the full threat model of the first stage of an over-the-air (OTA) update: how the software is built, signed, recorded, assessed and released. It supports Subsection 3.1 of the article. [Back to the overview of all stages](../../README.md).

## What the stage covers

The stage runs from a change in the source code to the publication of a signed, logged and assessed release. It also includes the checks of the release's assessment status after publication, because a component may turn out to be vulnerable later.

Out of scope are the transport of the update, the checks made by the device, and the installation. They belong to other stages. Where a control of this stage works only if the device takes part, the files say so.

## Main findings

- **No threat is fully mitigated.** Of the 15 threats, 12 are partially mitigated and three have no mitigation in the primary studies: manipulation of source code ([T1](threats.md#t1)), compromise of the build environment ([T3](threats.md#t3)) and failure of the monitoring channel ([T12](threats.md#t12)).
- **What happens before signing is trusted.** All six primary studies trust the release authority. None protects the source code or the build: [S03](../../studies.md#s03) requires approved build tools and [S10](../../studies.md#s10) recommends further measures, but neither builds them.
- **A stolen key is made visible, not harmless.** A public log of every signing can reveal the misuse of a stolen key ([S09](../../studies.md#s09)). This needs devices that refuse releases missing from the log.

## Key figures

| Item | Count |
| --- | --- |
| Studies | 6 primary, 16 secondary (10 of them used) |
| [Requirements](requirements.md) | 18, of which 17 have at least one mitigation |
| [Assets](system-model.md#assets) | 11, of which 10 are targeted by a threat |
| [Trust boundaries](system-model.md#trust-boundaries) | 6, of which one only marks the edge of the stage |
| [Other parts of the system model](system-model.md) | 5 external dependencies, 10 trust levels, 8 entry points (one with a variant), 6 exit points |
| [Data-flow diagram](diagrams.md) | 6 external entities, 6 processes, 6 data stores, 23 data flows |
| [Threats](threats.md) | 15: 14 actions of an attacker and one window of exposure ([T11](threats.md#t11)) |
| [Mitigations](mitigations.md) | 15: 5 prevent, 7 detect, 3 recover (one of these, [M10](mitigations.md#m10), only supports an investigation) |
| Status of the threats | 0 mitigated, 12 partially mitigated, 3 not mitigated |

## Studies

A primary study has its main contribution in this stage, and only primary studies drive the requirements, assets, threats and mitigations. A secondary study belongs mainly to another stage and only supports what a primary one establishes. The full references are in the [list of studies](../../studies.md).

**Primary**

| Study | What it contributes to this stage |
| --- | --- |
| [S03](../../studies.md#s03) | Independent assessment of every package, repeated after release |
| [S05](../../studies.md#s05) | One signed root over the modules of many suppliers |
| [S09](../../studies.md#s09) | Public log of every signing, with monitoring |
| [S10](../../studies.md#s10) | Signing inside an automated build pipeline |
| [S12](../../studies.md#s12) | Anonymous signing by a group of developers, with an allowlist on a ledger |
| [S14](../../studies.md#s14) | List of components stored with every release, and a check before storage |

**Secondary, used in the synthesis:** [S01](../../studies.md#s01), [S06](../../studies.md#s06), [S08](../../studies.md#s08), [S11](../../studies.md#s11), [S16](../../studies.md#s16), [S23](../../studies.md#s23), [S30](../../studies.md#s30), [S35](../../studies.md#s35), [S37](../../studies.md#s37), [S38](../../studies.md#s38).

**Secondary, not used:** [S02](../../studies.md#s02), [S04](../../studies.md#s04), [S15](../../studies.md#s15), [S17](../../studies.md#s17), [S19](../../studies.md#s19), [S28](../../studies.md#s28). Nothing in this stage rests on them.

## Files

| File | Content |
| --- | --- |
| [synthesis.md](synthesis.md) | What each study proposes, assumes and evaluates |
| [requirements.md](requirements.md) | The 18 requirements, with their sources |
| [system-model.md](system-model.md) | External dependencies, trust levels, entry and exit points, assets, trust boundaries |
| [threats.md](threats.md) | The 15 threats with attack path, preconditions and consequence, and STRIDE per element |
| [mitigations.md](mitigations.md) | The 15 mitigations, a coverage table, and the status of each threat |
| [gaps.md](gaps.md) | Comparison of the studies, gaps, and limits of the model |
| [diagrams.md](diagrams.md) | Data-flow diagram, sequence of a release, and coverage map |
| [attack-defense-trees.md](attack-defense-trees.md) | Four trees: how an attacker reaches a goal, and what stands in the way |

## How to read the files

- To check a claim of the article, look up the identifier (for example [T8](threats.md#t8) or [A1-R05](requirements.md#a1-r05)) in the file above. Every identifier links to its definition, and every claim names its study and section (§).
- The article writes requirements without the prefix: R05 there is [A1-R05](requirements.md#a1-r05) here.
- Identifiers are local to this stage, apart from those of the studies.
- STRIDE is a list of six kinds of threat: spoofing, tampering, repudiation, information disclosure, denial of service and elevation of privilege.
- The label (review inference) marks what this review concluded and no study states.
