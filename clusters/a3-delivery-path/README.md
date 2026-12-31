# A3: Delivery path and intermediaries

This folder holds the complete threat model for the delivery path, the stage in which an update travels from the release side to the device that installs it. The article summarizes this stage in its Subsection 3.3; the files here show all of it, and where each part comes from. [Back to the repository overview](../../README.md).

## What the stage covers

The stage starts when the package, its metadata and its announcement leave the release side. It ends when they reach the device that consumes them: an electronic control unit (ECU) of a vehicle, or an Internet of Things (IoT) device. In between are message brokers, proxies, storage, public ledgers, vehicle or site gateways, and the in-vehicle bus.

**Outside this stage:** the production and signing of the update, the operation of the backend and its repositories, how a device proves its identity and state, and the installation. The other [stages](../../README.md) cover them.

**The question behind the stage** is whom the device has to trust. An intermediary can substitute or withhold an update without breaking any cryptography, whenever the device relies on it for the reference value against which it checks the image.

## Studies

Eight primary studies drive the requirements, assets, threats and mitigations of this stage. Ten secondary studies, whose main contribution lies in another stage, support them.

| Primary study | What it proposes for the delivery path |
| --- | --- |
| [S01](../../studies.md#s01) | Encryption from the manufacturer to the ECU bootloader |
| [S24](../../studies.md#s24) | Signcryption, with proxy re-encryption for each vehicle |
| [S29](../../studies.md#s29) | Encrypted content-addressed storage and a gateway that decrypts and checks |
| [S33](../../studies.md#s33) | Attribute-based access control, with the key released after an eligibility check |
| [S34](../../studies.md#s34) | Notifications through a message broker, with a tree of hashes as a second check |
| [S36](../../studies.md#s36) | Signed update records and key release on a public ledger, against payment |
| [S41](../../studies.md#s41) | End-to-end channel between publisher and device, through a curious broker |
| [S42](../../studies.md#s42) | Key distribution, encryption and sequence numbers on the in-vehicle bus |

Secondary studies: [S02](../../studies.md#s02), [S07](../../studies.md#s07), [S10](../../studies.md#s10), [S18](../../studies.md#s18), [S21](../../studies.md#s21), [S22](../../studies.md#s22), [S26](../../studies.md#s26), [S27](../../studies.md#s27), [S39](../../studies.md#s39) and [S40](../../studies.md#s40).

## Key figures

| Item | Number |
| --- | --- |
| Requirements | 18; 5 of them are met by no mitigation |
| External dependencies, trust levels | 9, 8 |
| Entry points, exit points | 7, 5 |
| Assets, trust boundaries | 10, 4 |
| Threats | 19: 2 mitigated, 13 partially mitigated, 4 not mitigated |
| Mitigations | 22: 15 prevent, 6 detect, 1 recovers |
| STRIDE cells without a grounded threat | 9 |

"Mitigated" states coverage by design, not a test.

## Main findings

- **In three of the eight primary designs ([S29](../../studies.md#s29), [S34](../../studies.md#s34), [S36](../../studies.md#s36)), the deciding check of the image runs on a relay, not on the device.** [S24](../../studies.md#s24) and [S41](../../studies.md#s41) check an origin signature on the device, [S01](../../studies.md#s01) does not specify its check, and [S33](../../studies.md#s33) and [S42](../../studies.md#s42) have none for the image.
- **Four threats have no effective mitigation in a primary study:** the exposure of a long-lived key ([T5](threats.md#t5)), the exhaustion of resources ([T13](threats.md#t13)), a shared key compromised through one device ([T14](threats.md#t14)), and the disclosure of metadata to intermediaries ([T18](threats.md#t18)).
- **Downgrades are checked only at a relay** in the primary studies ([T9](threats.md#t9)).

## Files

| File | Content | Research question |
| --- | --- | --- |
| [synthesis.md](synthesis.md) | What each study proposes, assumes and evaluates | |
| [requirements.md](requirements.md) | The 18 requirements, with sources and counter-examples | RQ1 |
| [system-model.md](system-model.md) | External dependencies, trust levels, entry and exit points, assets, trust boundaries, and three trust patterns | RQ2 |
| [threats.md](threats.md) | The 19 threats, how each study treats them, and STRIDE per element | RQ3 |
| [mitigations.md](mitigations.md) | The 22 mitigations, and what remains open for each threat | RQ4 |
| [gaps.md](gaps.md) | Side-by-side comparison of the 18 studies, gaps, and limits of the model | RQ5 |
| [diagrams.md](diagrams.md) | Data-flow diagram in four views, and the exposure map | RQ2 to RQ4 |
| [attack-defense-trees.md](attack-defense-trees.md) | How attacks combine into goals, and what stands in the way | RQ3, RQ4 |

## How to read the files

- **To check a claim of the article**, look up its identifier: requirements (A3-R), assets (AS), boundaries (TB), threats (T) and mitigations (M) each have an anchor and link to one another.
- **To see where a statement comes from**, follow the study identifier (S). Section, table and figure numbers refer to the study itself.
- **"Supported by"** introduces secondary studies, which never drive a row on their own.
- **[review inference]** marks what this review concluded and no study states.
- Names that a study gives to its own components appear only in [synthesis.md](synthesis.md).
- The threats are classified by attacker capability and STRIDE category.

Identifiers are local to this stage: [T4](threats.md#t4) here is not T4 of another stage.
