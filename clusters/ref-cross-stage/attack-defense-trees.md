# Attack-defense trees

This file shows, as trees, how an attacker may reach three goals across the whole update pipeline, and which proposed defenses stand in the way. The trees add no new content: they arrange the [threats](threats.md) and [mitigations](mitigations.md) of this folder. Each tree is drawn in parts, first the routes and then the details, so that it can be read on the page. [Back to the overview of this folder](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. IDS/IPS: intrusion detection and prevention system. TEE: trusted execution environment, an isolated part of a processor. OTA master: the in-vehicle unit that receives updates over the air and hands them to other controllers.

## Legend

| Drawing | Meaning |
| --- | --- |
| Pink rounded node | An attack step, or the goal of the attacker at the far left. Under a defense, it shows where that defense falls short |
| Darker pink, thick dashed border | An open attack step: no mitigation is drawn against it at that place in the tree |
| Green box | A defense that prevents the attack, or a group of defenses |
| White box, green border | A defense that only **detects** the attack or **recovers** from it. It does not stop the attack by itself |
| Solid arrow | Breaks a node into its parts. **OR**: any part is enough. **AND**: all parts are needed |
| Dotted line with a circle | The right node counters the left one: a defense against an attack, or an attack that defeats a defense |

The identifiers under a label name the threat (T) or the mitigation (M). All of these defenses are only designs in the two studies, and [M18](mitigations.md#m18) is a claim, so a defense in a tree does not mean that it was shown to work. An OR over a group of defenses means that each of them contributes on its own, not that one of them is sufficient.

Many of the steps that defeat a defense are conclusions of this review from the limits that the studies state, in particular the use of a key before its revocation reaches the vehicle. They were not demonstrated.

| Tree | Goal of the attacker | Threats | Mitigations |
| --- | --- | --- | --- |
| [Tree 1](#tree-1-produce-and-sign-an-attacker-chosen-update-as-genuine) | Produce and sign an attacker-chosen update as genuine | [T1](threats.md#t1), [T2](threats.md#t2), [T3](threats.md#t3), [T4](threats.md#t4), [T5](threats.md#t5), [T6](threats.md#t6), [T10](threats.md#t10), [T13](threats.md#t13), [T14](threats.md#t14) | [M1](mitigations.md#m1), [M2](mitigations.md#m2), [M3](mitigations.md#m3), [M6](mitigations.md#m6), [M7](mitigations.md#m7), [M8](mitigations.md#m8), [M9](mitigations.md#m9), [M10](mitigations.md#m10), [M11](mitigations.md#m11), [M12](mitigations.md#m12), [M13](mitigations.md#m13), [M16](mitigations.md#m16), [M17](mitigations.md#m17), [M25](mitigations.md#m25), [M26](mitigations.md#m26), [M27](mitigations.md#m27), [M28](mitigations.md#m28) |
| [Tree 2](#tree-2-install-or-hide-attacker-chosen-software-in-the-vehicle) | Install or hide attacker-chosen software from a compromised in-vehicle component | [T7](threats.md#t7), [T8](threats.md#t8), [T9](threats.md#t9), [T11](threats.md#t11), [T12](threats.md#t12), [T13](threats.md#t13) | [M4](mitigations.md#m4), [M5](mitigations.md#m5), [M6](mitigations.md#m6), [M11](mitigations.md#m11), [M13](mitigations.md#m13), [M14](mitigations.md#m14), [M15](mitigations.md#m15), [M16](mitigations.md#m16), [M19](mitigations.md#m19), [M20](mitigations.md#m20) |
| [Tree 3](#tree-3-intercept-alter-disclose-or-block-an-update) | Intercept, alter, disclose or block an update between producer and vehicle | [T6](threats.md#t6), [T7](threats.md#t7), [T8](threats.md#t8), [T10](threats.md#t10), [T14](threats.md#t14), [T15](threats.md#t15) | [M1](mitigations.md#m1), [M3](mitigations.md#m3), [M4](mitigations.md#m4), [M11](mitigations.md#m11), [M12](mitigations.md#m12), [M13](mitigations.md#m13), [M18](mitigations.md#m18), [M21](mitigations.md#m21), [M22](mitigations.md#m22), [M23](mitigations.md#m23), [M24](mitigations.md#m24), [M25](mitigations.md#m25), [M26](mitigations.md#m26), [M27](mitigations.md#m27) |

Together, the three trees cover the 15 threats and 28 of the 30 mitigations. [M29](mitigations.md#m29) and [M30](mitigations.md#m30) are process frameworks and counter no single step.

## Tree 1: Produce and sign an attacker-chosen update as genuine

The goal lies on the producer side: an update that the attacker chose is produced and signed as if it were genuine. Six routes lead there: one compromised entity ([T1](threats.md#t1)), several ([T2](threats.md#t2)), keys ([T3](threats.md#t3)), code before signing ([T4](threats.md#t4)), download instructions or an external tool ([T5](threats.md#t5)), and impersonation ([T14](threats.md#t14)). Layered signing and separation of duties counter most of them, but only as designs, and the defenses of [T4](threats.md#t4) are procedures. What stays open is a compromised entity that still blocks or rolls back updates, misuse by authorized insiders, and insiders at suppliers. The defenses that detect ([M3](mitigations.md#m3), [M8](mitigations.md#m8), [M28](mitigations.md#m28)) only reveal an attack after it has happened.

### 1a. The six routes

```mermaid
flowchart LR
  n1(["<b>OR</b> Produce and sign an<br/>attacker-chosen update<br/>as genuine"]):::atk
  n2(["Compromise one backend<br/>entity<br/><i>T1 · tree 1b</i>"]):::atk
  n3(["Compromise several<br/>backend entities<br/>together<br/><i>T2 · tree 1c</i>"]):::atk
  n4(["Steal, leak or misuse<br/>producer-side signing or<br/>decryption keys<br/><i>T3 · tree 1d</i>"]):::atk
  n5(["Manipulate source code<br/>or components upstream<br/>of signing<br/><i>T4 · tree 1e</i>"]):::atk
  n6(["Manipulate download<br/>instructions or use a<br/>compromised external<br/>download tool<br/><i>T5 · tree 1e</i>"]):::atk
  n7(["Impersonate a producer<br/>entity, update source,<br/>requester or external<br/>tool<br/><i>T14 · tree 1e</i>"]):::atk
  n1 --> n2
  n1 --> n3
  n1 --> n4
  n1 --> n5
  n1 --> n6
  n1 --> n7
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 1b. One compromised entity

```mermaid
flowchart LR
  n1(["Compromise one backend<br/>entity<br/><i>T1</i>"]):::atk
  n2["<b>OR</b> Layered signing,<br/>separated entities and<br/>detection of a single<br/>compromise"]:::def
  n3["Layered signing and<br/>encryption of the update<br/>package by each producer<br/>entity<br/><i>M1 · Prevents</i>"]:::def
  n4(["Compromise the key<br/>service as well, so that<br/>the layer checks fail;<br/>M6 still answers it<br/><i>T2</i>"]):::atk
  n5["Separation of duties and<br/>least privilege across<br/>isolated producer<br/>entities<br/><i>M2 · Prevents</i>"]:::def
  n6["IDS/IPS over backend<br/>entities with switchover<br/>to a redundant entity<br/><i>M3 · Detects</i>"]:::det
  n7(["Block the update service<br/>despite detection<br/><i>T10</i>"]):::open
  n8["Signed software list<br/>compared with the<br/>package, with automatic<br/>block on deviation<br/><i>M7 · Prevents</i>"]:::def
  n9["Full software readout<br/>after installation<br/>compared with the<br/>expected result<br/><i>M8 · Detects</i>"]:::det
  n10["Further updates from a<br/>redundant, non-<br/>compromised system after<br/>a deviation<br/><i>M9 · Recovers</i>"]:::det
  n11["Separated signing roles<br/>and offline image-<br/>repository keys in the<br/>update framework<br/><i>M17 · Prevents</i>"]:::def
  n12["Second validation of<br/>decrypted software at<br/>the end node under a<br/>different key<br/><i>M6 · Prevents</i>"]:::def
  n13(["Install on a legacy ECU<br/>without end-node<br/>verification<br/><i>T13</i>"]):::open
  n1 -.-o n2
  n2 --> n3
  n3 -.-o n4
  n2 --> n5
  n2 --> n6
  n6 -.-o n7
  n2 --> n8
  n2 --> n9
  n2 --> n10
  n2 --> n11
  n2 --> n12
  n12 -.-o n13
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

If the key service falls together with another entity, the checks of the package layers no longer hold ([T2](threats.md#t2)). The second validation at the end node ([M6](mitigations.md#m6)) then remains, except on legacy ECUs.

### 1c. Several entities together

```mermaid
flowchart LR
  n1(["Compromise several<br/>backend entities<br/>together<br/><i>T2</i>"]):::atk
  n2["<b>OR</b> End-node validation<br/>and separation when<br/>several entities fall"]:::def
  n3["Separation of duties and<br/>least privilege across<br/>isolated producer<br/>entities<br/><i>M2 · Prevents</i>"]:::def
  n4["Second validation of<br/>decrypted software at<br/>the end node under a<br/>different key<br/><i>M6 · Prevents</i>"]:::def
  n5(["Install on a legacy ECU<br/>without end-node<br/>verification<br/><i>T13</i>"]):::open
  n6["Signed software list<br/>compared with the<br/>package, with automatic<br/>block on deviation<br/><i>M7 · Prevents</i>"]:::def
  n7["Full software readout<br/>after installation<br/>compared with the<br/>expected result<br/><i>M8 · Detects</i>"]:::det
  n8["Further updates from a<br/>redundant, non-<br/>compromised system after<br/>a deviation<br/><i>M9 · Recovers</i>"]:::det
  n1 -.-o n2
  n2 --> n3
  n2 --> n4
  n4 -.-o n5
  n2 --> n6
  n2 --> n7
  n2 --> n8
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 1d. Keys of the producer

```mermaid
flowchart LR
  n1(["Steal, leak or misuse<br/>producer-side signing or<br/>decryption keys<br/><i>T3</i>"]):::atk
  n2["<b>OR</b> Keys held in<br/>hardware, limited to<br/>authorized use, and<br/>revocable"]:::def
  n3["Key generation and<br/>storage in hardware<br/>security modules with<br/>restricted access<br/><i>M10 · Prevents</i>"]:::def
  n4(["Misuse key access as an<br/>authorized insider<br/><i>T3</i>"]):::open
  n5["Validity times on key<br/>material and update<br/>packages, with<br/>replaceable algorithms<br/><i>M12 · Prevents</i>"]:::def
  n6(["Replay or roll back an<br/>update within its<br/>validity time<br/><i>T6</i>"]):::open
  n7["Revocation of<br/>compromised keys so that<br/>mutual authentication<br/>fails for them<br/><i>M13 · Recovers</i>"]:::det
  n8(["Use a compromised key<br/>before its revocation<br/>reaches the vehicles<br/><i>T3</i>"]):::open
  n9["Separated signing roles<br/>and offline image-<br/>repository keys in the<br/>update framework<br/><i>M17 · Prevents</i>"]:::def
  n10["Second validation of<br/>decrypted software at<br/>the end node under a<br/>different key<br/><i>M6 · Prevents</i>"]:::def
  n11(["Install on a legacy ECU<br/>without end-node<br/>verification<br/><i>T13</i>"]):::open
  n12["IDS/IPS over backend<br/>entities with switchover<br/>to a redundant entity<br/><i>M3 · Detects</i>"]:::det
  n13["Validate certificates<br/>and the vehicle<br/>encryption key against<br/>the root, with<br/>revocation status<br/><i>M11 · Prevents</i>"]:::def
  n1 -.-o n2
  n2 --> n3
  n3 -.-o n4
  n2 --> n5
  n5 -.-o n6
  n2 --> n7
  n7 -.-o n8
  n2 --> n9
  n2 --> n10
  n10 -.-o n11
  n2 --> n12
  n2 --> n13
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 1e. Code before signing, download instructions, and impersonation

```mermaid
flowchart LR
  n1(["Manipulate source code<br/>or components upstream<br/>of signing<br/><i>T4</i>"]):::atk
  n2["<b>OR</b> Restricted codebase<br/>access and code review<br/>across the supply chain"]:::def
  n3["Restricted access to the<br/>codebase at suppliers<br/>and the automaker<br/><i>M27 · Prevents</i>"]:::def
  n4(["Misuse legitimate<br/>codebase access<br/><i>T4</i>"]):::open
  n5["Code review and<br/>validation through the<br/>supply chain and in the<br/>automaker<br/><i>M28 · Detects</i>"]:::det
  n6(["Pass malicious code<br/>through limited supplier<br/>review<br/><i>T4</i>"]):::open
  n7(["Manipulate download<br/>instructions or use a<br/>compromised external<br/>download tool<br/><i>T5</i>"]):::atk
  n8["<b>OR</b> Separated download<br/>roles, mutual<br/>authentication and tool<br/>revocation"]:::def
  n9["Layered signing and<br/>encryption of the update<br/>package by each producer<br/>entity<br/><i>M1 · Prevents</i>"]:::def
  n10["Revocation of<br/>compromised keys and<br/>compromised tools<br/><i>M13 · Recovers</i>"]:::det
  n11(["Use a compromised<br/>download tool before its<br/>revocation reaches the<br/>vehicles<br/><i>T5</i>"]):::open
  n12["Separation of the<br/>download role from the<br/>installation role<br/><i>M16 · Prevents</i>"]:::def
  n13["Mutual authentication<br/>between producer<br/>entities and external<br/>tools<br/><i>M25 · Prevents</i>"]:::def
  n14(["Impersonate a producer<br/>entity, update source,<br/>requester or external<br/>tool<br/><i>T14</i>"]):::atk
  n15["<b>OR</b> Certificate checks,<br/>mutual authentication<br/>and revocation"]:::def
  n16["Validate the certificate<br/>chain and vehicle<br/>encryption key against<br/>the root<br/><i>M11 · Prevents</i>"]:::def
  n17(["Compromise the<br/>certificate authority or<br/>the revocation-status<br/>service"]):::open
  n18["Revocation of<br/>compromised keys and<br/>compromised tools<br/><i>M13 · Recovers</i>"]:::det
  n19["Mutual authentication<br/>between producer<br/>entities and external<br/>tools<br/><i>M25 · Prevents</i>"]:::def
  n20["Authenticity check of<br/>update requests and of<br/>the signed download URL<br/><i>M26 · Prevents</i>"]:::def
  n1 -.-o n2
  n2 --> n3
  n3 -.-o n4
  n2 --> n5
  n5 -.-o n6
  n7 -.-o n8
  n8 --> n9
  n8 --> n10
  n10 -.-o n11
  n8 --> n12
  n8 --> n13
  n14 -.-o n15
  n15 --> n16
  n16 -.-o n17
  n15 --> n18
  n15 --> n19
  n15 --> n20
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

The compromise of the certificate authority or of the revocation-status service has no threat number, because [S37](../../studies.md#s37) assumes that they are trusted ([ED1](system-model.md#ed1)).

## Tree 2: Install or hide attacker-chosen software in the vehicle

The attacker works from inside the vehicle, or with physical access to it. The argument rests on keys that stay in the security module ([M4](mitigations.md#m4)) and on the second check at the end node ([M6](mitigations.md#m6)). It ends where the module is physically compromised and where an ECU has no check of its own ([T13](threats.md#t13)), which no mitigation answers. [T9](threats.md#t9), the window with lowered protections, is a conclusion of this review and not a threat that either study describes.

### 2a. The six routes

```mermaid
flowchart LR
  n1(["<b>OR</b> Install or hide<br/>attacker-chosen software<br/>from a compromised in-<br/>vehicle component"]):::atk
  n2(["Compromise an in-vehicle<br/>agent or the OTA master<br/><i>T7 · tree 2b</i>"]):::atk
  n3(["Reach the consumer-side<br/>keys through the<br/>security module or the<br/>diagnostic interface<br/><i>T8 · tree 2b</i>"]):::atk
  n4(["Exploit the window while<br/>protections are lowered<br/>for installation<br/><i>T9 · tree 2c</i>"]):::atk
  n5(["Erase or alter<br/>installation reports,<br/>logs and software<br/>identification<br/><i>T11 · tree 2c</i>"]):::atk
  n6(["Tamper physically with<br/>the device or its stored<br/>data<br/><i>T12 · tree 2c</i>"]):::atk
  n7(["Compromise a legacy ECU<br/>that has no end-node<br/>protection<br/><i>T13 · tree 2c</i>"]):::open
  n1 --> n2
  n1 --> n3
  n1 --> n4
  n1 --> n5
  n1 --> n6
  n1 --> n7
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 2b. Agents and keys in the vehicle

```mermaid
flowchart LR
  n1(["Compromise an in-vehicle<br/>agent or the OTA master<br/><i>T7</i>"]):::atk
  n2["<b>OR</b> Separate agent roles,<br/>keep keys in the TEE,<br/>check at the end node"]:::def
  n3["Separate download and<br/>installation roles<br/><i>M16 · Prevents</i>"]:::def
  n4(["Compromise the OTA<br/>master so that targets<br/>accept its image"]):::open
  n5["Vehicle security module<br/>holds the vehicle-unique<br/>key<br/><i>M4 · Prevents</i>"]:::def
  n6(["Compromise the security<br/>module physically to<br/>release keys<br/><i>T8</i>"]):::open
  n7["Second validation at the<br/>end node under a<br/>different key<br/><i>M6 · Prevents</i>"]:::def
  n8(["Install on a legacy ECU<br/>without an end-node<br/>check<br/><i>T13</i>"]):::open
  n9["Secure boot of the in-<br/>vehicle agents and the<br/>security module<br/><i>M5 · Detects</i>"]:::det
  n10(["<b>OR</b> Defeat the update<br/>from a manipulated agent<br/>or the trust anchor"]):::atk
  n11(["Block updates from a<br/>manipulated agent"]):::open
  n12(["Subvert the hardware<br/>trust anchor"]):::open
  n13(["Reach the consumer-side<br/>keys through the<br/>security module or the<br/>diagnostic interface<br/><i>T8</i>"]):::atk
  n14["<b>OR</b> Keep keys in the TEE<br/>and stop or revoke their<br/>use"]:::def
  n15["Vehicle security module<br/>holds the vehicle-unique<br/>key<br/><i>M4 · Prevents</i>"]:::def
  n16["Second validation at the<br/>end node under a<br/>different key<br/><i>M6 · Prevents</i>"]:::def
  n17["Secure boot of the in-<br/>vehicle agents and the<br/>security module<br/><i>M5 · Detects</i>"]:::det
  n18["Validate the vehicle's<br/>encryption key against<br/>the root and its<br/>revocation status<br/><i>M11 · Prevents</i>"]:::def
  n19(["Use a key that the<br/>update path has not yet<br/>revoked"]):::open
  n20["Revoke compromised keys<br/>so that mutual<br/>authentication fails<br/><i>M13 · Recovers</i>"]:::det
  n21(["Use a compromised key<br/>before its revocation<br/>reaches the vehicle"]):::open
  n1 -.-o n2
  n2 --> n3
  n3 -.-o n4
  n2 --> n5
  n5 -.-o n6
  n2 --> n7
  n7 -.-o n8
  n2 --> n9
  n9 -.-o n10
  n10 --> n11
  n10 --> n12
  n13 -.-o n14
  n14 --> n15
  n14 --> n16
  n14 --> n17
  n14 --> n18
  n18 -.-o n19
  n14 --> n20
  n20 -.-o n21
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 2c. The installation window, records, hardware and legacy ECUs

```mermaid
flowchart LR
  n1(["Exploit the window while<br/>protections are lowered<br/>for installation<br/><i>T9</i>"]):::atk
  n2["Check a secure offline<br/>vehicle state before<br/>lowering protections<br/><i>M15 · Prevents</i>"]:::def
  n3(["Forge the vehicle state<br/>that opens the window"]):::open
  n4(["Erase or alter<br/>installation reports,<br/>logs and software<br/>identification<br/><i>T11</i>"]):::atk
  n5["Signed installation<br/>reports and security<br/>events, stored with time<br/>and source<br/><i>M14 · Detects</i>"]:::det
  n6(["Alter the stored records<br/>before the backend reads<br/>them<br/><i>T11</i>"]):::open
  n7(["Tamper physically with<br/>the device or its stored<br/>data<br/><i>T12</i>"]):::atk
  n8["<b>OR</b> Hardware protection<br/>from tampering and<br/>detection of<br/>unauthorized access"]:::def
  n9["Protect hardware from<br/>tampering, for example<br/>in an enclosure<br/><i>M19 · Prevents</i>"]:::def
  n10["Detect unauthorized<br/>access to elements that<br/>could be tampered with<br/><i>M20 · Detects</i>"]:::det
  n11(["Defeat the hardware<br/>protection without<br/>detection<br/><i>T12</i>"]):::open
  n12(["Compromise a legacy ECU<br/>that has no end-node<br/>protection<br/><i>T13</i>"]):::open
  n1 -.-o n2
  n2 -.-o n3
  n4 -.-o n5
  n5 -.-o n6
  n7 -.-o n8
  n8 --> n9
  n8 --> n10
  n8 -.-o n11
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

## Tree 3: Intercept, alter, disclose or block an update

The attacker works between the producer and the vehicle, or on the availability of the service. Encryption and signatures at the source ([M1](mitigations.md#m1)) protect the content, so what remains is mostly about time and availability: a rollback within the validity time, a manipulated clock, and the blocking of updates. Three of the four defenses against [T10](threats.md#t10) are requirement text without a mechanism, and one test, a network flood, is the only experiment behind them.

### 3a. The four routes

```mermaid
flowchart LR
  n1(["<b>OR</b> Intercept, alter,<br/>disclose or block an<br/>update between producer<br/>and vehicle"]):::atk
  n2(["<b>OR</b> Tamper with, replay<br/>or withhold the update<br/>on the delivery path<br/><i>tree 3b</i>"]):::atk
  n3(["<b>OR</b> Block the update<br/>service or the delivery<br/>of updates<br/><i>tree 3c</i>"]):::atk
  n4(["<b>OR</b> Impersonate an update<br/>source, a producer<br/>entity or an external<br/>tool<br/><i>tree 3d</i>"]):::atk
  n5(["<b>OR</b> Disclose the update<br/>package or the codebase<br/>to a third party in the<br/>path<br/><i>tree 3d</i>"]):::atk
  n1 --> n2
  n1 --> n3
  n1 --> n4
  n1 --> n5
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 3b. The delivery path

```mermaid
flowchart LR
  n1(["<b>OR</b> Tamper with, replay<br/>or withhold the update<br/>on the delivery path"]):::atk
  n2(["Alter the package or the<br/>signed URL in transit<br/><i>T6</i>"]):::atk
  n3["<b>OR</b> Secure delivery<br/>channel and layered<br/>package signing"]:::def
  n4["Secure communication<br/>channel for the update,<br/>such as HTTPS<br/><i>M24 · Prevents</i>"]:::def
  n5["Layered package checked<br/>as a whole and layer by<br/>layer at the vehicle<br/><i>M1 · Prevents</i>"]:::def
  n6(["Replay or roll back an<br/>older package within its<br/>validity time<br/><i>T6</i>"]):::atk
  n7["Validity times on key<br/>material and update<br/>packages<br/><i>M12 · Prevents</i>"]:::def
  n8(["Roll back to an older<br/>package still within its<br/>validity time<br/><i>T6</i>"]):::open
  n9(["Withhold the update by<br/>freezing it on the<br/>delivery path<br/><i>T6</i>"]):::atk
  n10["Time source and time-<br/>stamped, signed update<br/>metadata<br/><i>M18 · Detects</i>"]:::det
  n11(["Manipulate the device<br/>clock or time source"]):::open
  n12(["Read the package in<br/>transit<br/><i>T6</i>"]):::atk
  n13["Layered encryption so<br/>that only the target<br/>vehicle reads the<br/>package<br/><i>M1 · Prevents</i>"]:::def
  n1 --> n2
  n2 -.-o n3
  n3 --> n4
  n3 --> n5
  n1 --> n6
  n6 -.-o n7
  n7 -.-o n8
  n1 --> n9
  n9 -.-o n10
  n10 -.-o n11
  n1 --> n12
  n12 -.-o n13
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 3c. Blocking updates

```mermaid
flowchart LR
  n1(["<b>OR</b> Block the update<br/>service or the delivery<br/>of updates"]):::atk
  n2(["Flood or disable a<br/>backend entity or the<br/>update service<br/><i>T10</i>"]):::atk
  n3["<b>OR</b> Overload protection<br/>and detection with<br/>switchover to a<br/>redundant entity"]:::def
  n4["Port protection against<br/>overload<br/><i>M21 · Prevents</i>"]:::def
  n5["IDS/IPS over backend<br/>entities with switchover<br/>to a redundant entity<br/><i>M3 · Detects</i>"]:::det
  n6(["Jam the wireless link to<br/>the vehicle<br/><i>T10</i>"]):::atk
  n7["Detection of a denial-<br/>of-service attack on the<br/>update service<br/><i>M22 · Detects</i>"]:::det
  n8(["Block the update in the<br/>in-vehicle update agents<br/><i>T10</i>"]):::atk
  n9["Recovery from denial of<br/>service, with rollback<br/>capability<br/><i>M23 · Recovers</i>"]:::det
  n10(["Block the in-vehicle<br/>agents while the<br/>security module is<br/>intact<br/><i>T7</i>"]):::open
  n1 --> n2
  n2 -.-o n3
  n3 --> n4
  n3 --> n5
  n1 --> n6
  n6 -.-o n7
  n1 --> n8
  n8 -.-o n9
  n9 -.-o n10
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 3d. Impersonation and disclosure

```mermaid
flowchart LR
  n1(["<b>OR</b> Impersonate an update<br/>source, a producer<br/>entity or an external<br/>tool"]):::atk
  n2(["Impersonate a producer<br/>entity or an external<br/>download tool to another<br/>entity<br/><i>T14</i>"]):::atk
  n3["<b>AND</b> Mutual<br/>authentication with<br/>revocation of<br/>compromised parties"]:::def
  n4["Mutual authentication<br/>between producer<br/>entities and of external<br/>tools<br/><i>M25 · Prevents</i>"]:::def
  n5["Revocation of<br/>compromised keys and<br/>tools<br/><i>M13 · Recovers</i>"]:::det
  n6(["Use a compromised<br/>credential until<br/>revocation reaches the<br/>vehicle<br/><i>T14</i>"]):::open
  n7["Validate certificates<br/>against the root, with<br/>their validity and<br/>revocation status<br/><i>M11 · Prevents</i>"]:::def
  n8(["Impersonate an update<br/>source or an update<br/>requester<br/><i>T14</i>"]):::atk
  n9["Check that update<br/>requests are authentic<br/>and validate the signed<br/>download URL<br/><i>M26 · Prevents</i>"]:::def
  n10(["<b>OR</b> Disclose the update<br/>package or the codebase<br/>to a third party in the<br/>path"]):::atk
  n11(["Read the update package<br/>at the repository<br/>operator or in<br/>distribution<br/><i>T15</i>"]):::atk
  n12["<b>OR</b> Package encryption at<br/>source or key release<br/>only inside the security<br/>module"]:::def
  n13["Layered encryption so<br/>that the repository<br/>holds only ciphertext<br/><i>M1 · Prevents</i>"]:::def
  n14["Vehicle security module<br/>holding the vehicle-<br/>unique key<br/><i>M4 · Prevents</i>"]:::def
  n15(["Extract the vehicle key<br/>by physical compromise<br/>of the security module<br/><i>T8</i>"]):::open
  n16(["Disclose source code or<br/>components held by a<br/>supplier or the<br/>repository<br/><i>T15</i>"]):::atk
  n17["Restricted access to the<br/>codebase at suppliers<br/>and the automaker<br/><i>M27 · Prevents</i>"]:::def
  n18(["Disclose the codebase as<br/>an insider with<br/>legitimate access<br/><i>T15</i>"]):::open
  n1 --> n2
  n2 -.-o n3
  n3 --> n4
  n3 --> n5
  n5 -.-o n6
  n3 --> n7
  n1 --> n8
  n8 -.-o n9
  n10 --> n11
  n11 -.-o n12
  n12 --> n13
  n12 --> n14
  n14 -.-o n15
  n10 --> n16
  n16 -.-o n17
  n17 -.-o n18
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```
