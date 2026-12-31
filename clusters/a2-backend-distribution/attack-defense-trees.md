# Attack-defense trees

This file shows, as trees, how an attacker may reach five goals at the backend and in distribution, and which proposed defenses stand in the way. The trees add no new threats or mitigations: they arrange the [threats](threats.md) and [mitigations](mitigations.md) of the stage. The two largest are drawn in parts, so that they can be read on the page. [Back to the stage overview](README.md).

## Legend

| Drawing | Meaning |
| --- | --- |
| Pink rounded node | An attack step, or the goal of the attacker at the top |
| Darker pink, thick dashed border | An attack step that no proposed mitigation answers |
| Light orange, thin dashed border | A precondition: it must hold for the attack to work |
| Green box | A defense that prevents the attack, or a group of defenses |
| White box, green border | A defense that only **detects** the attack. It does not stop the attack by itself. None of the trees has a defense that recovers |
| Solid arrow | Breaks a node into its parts. **OR**: any part is enough. **AND**: all parts are needed |
| Dotted line with a circle | The lower node counters the upper one: a defense against an attack, or an attack that defeats a defense |

In a group of defenses, **OR** means that each defense helps, not that one alone stops the attack. The identifiers under a label name the threat (T) or the mitigation (M). The table after each tree gives the limits of each defense.

| Tree | Goal of the attacker | Threats | Mitigations |
| --- | --- | --- | --- |
| [Tree 1](#tree-1-control-the-reference-that-the-backend-records-or-signs) | Control the reference that the backend records or signs | [T1](threats.md#t1), [T2](threats.md#t2), [T4](threats.md#t4), [T5](threats.md#t5), [T9](threats.md#t9), [T15](threats.md#t15), [T17](threats.md#t17) | [M1](mitigations.md#m1), [M3](mitigations.md#m3), [M5](mitigations.md#m5), [M12](mitigations.md#m12), [M13](mitigations.md#m13), [M16](mitigations.md#m16) |
| [Tree 2](#tree-2-get-an-attacker-chosen-image-accepted-in-place-of-the-recorded-one) | Get an attacker-chosen image accepted in place of the recorded one | [T3](threats.md#t3), [T6](threats.md#t6), [T8](threats.md#t8), [T10](threats.md#t10) | [M2](mitigations.md#m2), [M4](mitigations.md#m4), [M6](mitigations.md#m6), [M17](mitigations.md#m17) |
| [Tree 3](#tree-3-devices-receive-an-outdated-update-or-none) | Devices receive an outdated update, or none | [T7](threats.md#t7), [T9](threats.md#t9), [T11](threats.md#t11), [T12](threats.md#t12), [T13](threats.md#t13), [T16](threats.md#t16) | [M6](mitigations.md#m6), [M7](mitigations.md#m7), [M8](mitigations.md#m8), [M9](mitigations.md#m9), [M10](mitigations.md#m10), [M16](mitigations.md#m16) |
| [Tree 4](#tree-4-learn-image-content-or-fleet-composition) | Learn image content or fleet composition | [T14](threats.md#t14), [T19](threats.md#t19) | [M11](mitigations.md#m11), [M18](mitigations.md#m18), [M19](mitigations.md#m19) |
| [Tree 5](#tree-5-deny-or-falsely-claim-a-release-or-a-delivery) | Deny or falsely claim a release or a delivery | [T18](threats.md#t18) | [M14](mitigations.md#m14), [M15](mitigations.md#m15) |

Together, the five trees cover the 19 threats and the 19 mitigations of the stage. [T9](threats.md#t9) appears in two trees, because collusion helps to record malicious content (tree 1) and denial of service stalls publication (tree 3).

## Tree 1: Control the reference that the backend records or signs

Devices check an image against a reference that the backend signs or records. An attacker who controls this reference needs nothing else. There are three ways: to control the release authority's acceptance, to get malicious content recorded, and to compromise a build or redistribution gateway. [T2](threats.md#t2) and [T15](threats.md#t15) have no mitigation. [T1](threats.md#t1) is only partly covered, because [M1](mitigations.md#m1) keeps signing away from the image store, while the signing server still holds every role key.

### 1a. The three ways

```mermaid
flowchart TD
  n1(["<b>OR</b> Control what the backend records or signs as the reference for an image"]):::atk
  n2(["Control the release authority's acceptance<br/><i>T1, T2, T15 · tree 1b</i>"]):::atk
  n3(["Get malicious content recorded as the reference<br/><i>T4, T5, T9 · trees 1c, 1d</i>"]):::atk
  n4(["Compromise the build or redistribution gateway<br/><i>T17</i>"]):::atk
  n5["Encrypted gateway storage with a key held in a security chip<br/><i>M12 · Prevents</i>"]:::def
  n6(["Keep a compromised gateway running, to build and serve malicious firmware<br/><i>T17</i>"]):::open
  n1 --> n2
  n1 --> n3
  n1 --> n4
  n4 -.-o n5
  n5 -.-o n6
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
```

### 1b. Control the release authority's acceptance ([T1](threats.md#t1), [T2](threats.md#t2), [T15](threats.md#t15))

```mermaid
flowchart TD
  n1(["<b>OR</b> Control the release authority's acceptance"]):::atk
  n2(["Compromise the single entity that signs and serves<br/><i>T1</i>"]):::atk
  n3(["Compromise several backend roles at once<br/><i>T2</i>"]):::open
  n4(["Obtain a fraudulent publisher identity from the identity authority<br/><i>T15</i>"]):::open
  n5["<b>OR</b> Keep signing apart from storage, or spread approval over validators"]:::def
  n6["Separate signing roles and keys, held apart from the image store<br/><i>M1 · Prevents</i>"]:::def
  n7["Validator quorum before publication on the ledger<br/><i>M5 · Prevents</i>"]:::def
  n8(["Compromise the signing server itself, which holds every role key<br/><i>T1</i>"]):::open
  n9(["Use the manufacturer key that devices still trust<br/><i>T1</i>"]):::atk
  n1 --> n2
  n1 --> n3
  n1 --> n4
  n2 -.-o n5
  n5 --> n6
  n5 --> n7
  n6 -.-o n8
  n7 -.-o n9
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
```

### 1c. Publish without authorization ([T4](threats.md#t4))

```mermaid
flowchart TD
  n2(["Publish unauthenticated or out-of-mandate content to the repository or ledger<br/><i>T4</i>"]):::atk
  n3["<b>OR</b> Authenticated writers with scoped delegation"]:::def
  n4["Check of the publisher's signature before a release is accepted<br/><i>M3 · Prevents</i>"]:::def
  n5(["Write to a repository or ledger that describes no write authentication<br/><i>T4</i>"]):::atk
  n6["Validator quorum before publication on the ledger<br/><i>M5 · Prevents</i>"]:::def
  n7(["Validators collude at or above the threshold<br/><i>T9</i>"]):::open
  n8["Scoped delegation of publishing authority<br/><i>M16 · Prevents</i>"]:::def
  n9(["Publish as a delegated publisher outside its authorized device list<br/><i>T4</i>"]):::atk
  n2 -.-o n3
  n3 --> n4
  n3 --> n6
  n3 --> n8
  n4 -.-o n5
  n6 -.-o n7
  n8 -.-o n9
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
```

### 1d. Tamper before storage ([T5](threats.md#t5)), or collude on the ledger ([T9](threats.md#t9))

```mermaid
flowchart TD
  n1(["<b>OR</b> Get malicious content recorded as the reference"]):::atk
  n2(["Tamper with the image on the path from publisher to storage<br/><i>T5</i>"]):::atk
  n3["Digest recomputed from the stored content before recording<br/><i>M13 · Prevents</i>"]:::def
  n4(["Make validators or consensus nodes collude to accept a malicious record<br/><i>T9</i>"]):::atk
  n5["Validator quorum before publication on the ledger<br/><i>M5 · Prevents</i>"]:::def
  n6(["Collude at or above the threshold, or exploit ordering that tolerates only crashes<br/><i>T9</i>"]):::open
  n1 --> n2
  n1 --> n4
  n2 -.-o n3
  n4 -.-o n5
  n5 -.-o n6
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
```

### Defenses in tree 1

| Defense | Against | Type | Limits |
| --- | --- | --- | --- |
| [M1](mitigations.md#m1) | [T1](threats.md#t1) | Prevents | Covers a compromised image store only: the signing server holds all role keys ([S35](../../studies.md#s35)) |
| [M3](mitigations.md#m3) | [T4](threats.md#t4) | Prevents | [S35](../../studies.md#s35) and [S30](../../studies.md#s30) only; the other designs describe no write authentication |
| [M5](mitigations.md#m5) | [T1](threats.md#t1) (partly), [T4](threats.md#t4), [T9](threats.md#t9) (below the threshold) | Prevents | The threshold and the admission of validators are unspecified ([S11](../../studies.md#s11)) |
| [M12](mitigations.md#m12) | [T17](threats.md#t17) (offline capture only) | Prevents | Offline capture only; a running gateway is not covered ([S06](../../studies.md#s06)) |
| [M13](mitigations.md#m13) | [T5](threats.md#t5) | Prevents | None stated |
| [M16](mitigations.md#m16) | [T4](threats.md#t4) (delegated publishers) | Prevents | Delegated publishers only ([S30](../../studies.md#s30)) |

[M5](mitigations.md#m5) is drawn three times, because it acts on three threats. It is one mitigation, not three independent ones.

## Tree 2: Get an attacker-chosen image accepted in place of the recorded one

This goal needs two things at once: the attacker serves altered content, **and** defeats the check of the image against its reference. The check ([M4](mitigations.md#m4)) blocks tampering in storage and at a distributor, but it fails when the attacker controls the reference value. That can happen in the ways of [tree 1](#tree-1-control-the-reference-that-the-backend-records-or-signs), or through the path on which the device reads the ledger ([T10](threats.md#t10)), which has no mitigation.

```mermaid
flowchart TD
  n1(["<b>AND</b> Get an attacker-chosen image accepted in place of the recorded one"]):::atk
  n2(["<b>OR</b> Serve altered content in place of the recorded image"]):::atk
  n4(["Alter the image in storage or at a distributor, cache or peer<br/><i>T3, T6</i>"]):::atk
  n5(["Substitute a partial or mixed bundle<br/><i>T6</i>"]):::atk
  n6(["Impersonate a distributor<br/><i>T8</i>"]):::atk
  n7["<b>OR</b> Reference check, with blacklisting of misbehaving distributors"]:::def
  n8["Check of the image against a reference issued by the release authority<br/><i>M4 · Prevents</i>"]:::def
  n9["Blacklisting of distributors that misbehave<br/><i>M6 · Detects</i>"]:::det
  n10["Dependency-resolved bundle signed as one unit<br/><i>M17 · Prevents</i>"]:::def
  n11["Distributor admission by authorization that can be revoked<br/><i>M2 · Prevents</i>"]:::def
  n3(["<b>OR</b> Defeat the device's reference check"]):::pre
  n12(["Control the reference value that the device checks<br/><i>tree 1</i>"]):::atk
  n13(["Compromise the path the device uses to read the ledger<br/><i>T10</i>"]):::open
  n1 --> n2
  n1 --> n3
  n2 --> n4
  n2 --> n5
  n2 --> n6
  n4 -.-o n7
  n7 --> n8
  n7 --> n9
  n8 -.-o n3
  n5 -.-o n10
  n6 -.-o n11
  n3 --> n12
  n3 --> n13
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### Defenses in tree 2

| Defense | Against | Type | Limits |
| --- | --- | --- | --- |
| [M2](mitigations.md#m2) | [T8](threats.md#t8) | Prevents | In [S35](../../studies.md#s35) the distributor, not the OEM, certifies its stations |
| [M4](mitigations.md#m4) | [T3](threats.md#t3), [T6](threats.md#t6) | Prevents | Does not help where the signature is computed from the stored image at distribution time ([S07](../../studies.md#s07)) |
| [M6](mitigations.md#m6) | [T6](threats.md#t6) | Detects | Acts after the fact ([S20](../../studies.md#s20)) |
| [M17](mitigations.md#m17) | [T6](threats.md#t6) (partial or mixed bundle) | Prevents | The device-side check against the bundle lies outside this stage ([S35](../../studies.md#s35)) |

[M4](mitigations.md#m4) is the only defense that stops altered content. [M6](mitigations.md#m6) only detects a misbehaving distributor, and [M17](mitigations.md#m17) acts at the source, where the bundle is signed. A partial defense for [T10](threats.md#t10), a check of ledger records against a block header ([S11](../../studies.md#s11)), is discussed in [gaps.md](gaps.md#new-trusted-components) and is not counted as a mitigation.

## Tree 3: Devices receive an outdated update, or none

Either an older valid image is accepted ([T11](threats.md#t11)), or the update never reaches the devices ([T7](threats.md#t7), [T9](threats.md#t9), [T12](threats.md#t12), [T13](threats.md#t13), [T16](threats.md#t16)). [M6](mitigations.md#m6) and [M10](mitigations.md#m10) detect rather than prevent. Denial of service on the ledger ([T9](threats.md#t9)) has no mitigation, and an older image served directly to a device is checked only on the device, outside this stage.

### 3a. Outdated image, freeze and stalled ledger ([T11](threats.md#t11), [T12](threats.md#t12), [T9](threats.md#t9))

```mermaid
flowchart TD
  n1(["<b>OR</b> Devices receive an outdated update, or none"]):::atk
  n2(["Get an outdated but validly anchored image accepted<br/><i>T11</i>"]):::atk
  n3["Version that can only increase, at backend, ledger or gateway<br/><i>M9 · Prevents</i>"]:::def
  n4(["Serve an older, validly anchored image to devices, bypassing backend and ledger<br/><i>T11</i>"]):::open
  n5(["<b>OR</b> Keep devices on the vulnerable image"]):::atk
  n6(["Withhold status replies and update notifications (freeze)<br/><i>T12</i>"]):::atk
  n7["Signed, timestamped status replies, with an alert when a reply is missing<br/><i>M10 · Detects</i>"]:::det
  n8(["Keep withholding replies and notifications<br/><i>T12</i>"]):::atk
  n9(["Stall publication by denial of service on consensus or validators<br/><i>T9</i>"]):::open
  n10(["Distributor, single backend or publisher fails to deliver<br/><i>T7, T13, T16 · trees 3b, 3c</i>"]):::atk
  n1 --> n2
  n1 --> n5
  n2 -.-o n3
  n3 -.-o n4
  n5 --> n6
  n5 --> n9
  n5 --> n10
  n6 -.-o n7
  n7 -.-o n8
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 3b. The distributor or the backend fails to deliver ([T7](threats.md#t7), [T13](threats.md#t13))

```mermaid
flowchart TD
  n1(["<b>OR</b> Distributor, single backend or publisher fails to deliver"]):::atk
  n2(["Withhold or delay the update at the distributor<br/><i>T7</i>"]):::atk
  n3["<b>OR</b> Misbehavior detected, with fallback to another source"]:::def
  n4["Blacklisting of misbehaving distributors<br/><i>M6 · Detects</i>"]:::det
  n5["Edge caches, several paths or peers, with fallback to another source<br/><i>M7 · Prevents</i>"]:::def
  n6(["Slow the retrieval down, or serve endless data<br/><i>T7</i>"]):::atk
  n7(["Overload or take down the single publication path of the backend<br/><i>T13</i>"]):::atk
  n8["Edge caches, several paths or peers, with fallback to another source<br/><i>M7 · Prevents</i>"]:::def
  n9(["Take down the publication path itself, or the online service that grants access to the gateway<br/><i>T13</i>"]):::atk
  n1 --> n2
  n1 --> n7
  n2 -.-o n3
  n3 --> n4
  n3 --> n5
  n3 -.-o n6
  n7 -.-o n8
  n8 -.-o n9
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 3c. The publisher disappears ([T16](threats.md#t16))

```mermaid
flowchart TD
  n2(["Publisher disappears or ends support<br/><i>T16</i>"]):::atk
  n3["<b>OR</b> Storage and delegated publishing that outlive the publisher"]:::def
  n4["Storage that the publisher does not control<br/><i>M8 · Prevents</i>"]:::def
  n5["Scoped delegation of publishing authority to named devices<br/><i>M16 · Prevents</i>"]:::def
  n6(["Content is left without a node that keeps it, and becomes unavailable<br/><i>T16</i>"]):::atk
  n2 -.-o n3
  n3 --> n4
  n3 --> n5
  n3 -.-o n6
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
```

[T16](threats.md#t16) needs no attacker. It is drawn as an attack step because it leads to the same result.

### Defenses in tree 3

| Defense | Against | Type | Limits |
| --- | --- | --- | --- |
| [M6](mitigations.md#m6) | [T7](threats.md#t7) | Detects | Acts after the fact ([S20](../../studies.md#s20)) |
| [M7](mitigations.md#m7) | [T7](threats.md#t7), [T13](threats.md#t13) | Prevents | The publication path still depends on one backend |
| [M8](mitigations.md#m8) | [T16](threats.md#t16) | Prevents | Pinning unspecified ([S30](../../studies.md#s30)) |
| [M9](mitigations.md#m9) | [T11](threats.md#t11) | Prevents | The rule of [S11](../../studies.md#s11) is internally inconsistent |
| [M10](mitigations.md#m10) | [T12](threats.md#t12) | Detects | An attacker can still withhold replies, and a compromised freshness key defeats the detection ([S35](../../studies.md#s35)) |
| [M16](mitigations.md#m16) | [T16](threats.md#t16) | Prevents | The publisher must issue the authorization before it stops ([S30](../../studies.md#s30)) |

## Tree 4: Learn image content or fleet composition

The attacker wants the content of an image, the key that decrypts it, or information on which devices exist. Images at rest are protected by encryption, with the key held outside the storage layer, but how devices obtain the key is often not described. The ledger branch needs a ledger that outsiders can read. Its two defenses are weak: one is contradicted by its own paper, and the other names no mechanism.

```mermaid
flowchart TD
  n1(["<b>OR</b> Learn image content or fleet composition from the backend"]):::atk
  n2(["Read image content, or its decryption key, held at rest<br/><i>T14</i>"]):::atk
  n3["Image encrypted before storage, key kept by the release side<br/><i>M11 · Prevents</i>"]:::def
  n4(["Obtain the decryption key from where devices receive it"]):::atk
  n5(["<b>AND</b> Read fleet composition or device identities from the ledger"]):::atk
  n6(["The ledger is readable by outsiders<br/><i>T19</i>"]):::pre
  n7(["Read device keys, device addresses, issuer and hash records<br/><i>T19</i>"]):::atk
  n8["<b>OR</b> Pseudonyms, or a read restriction on the records"]:::def
  n9["Pseudonymous device identities in published records<br/><i>M18 · Prevents</i>"]:::def
  n10["Read restriction on the reference hash and issuer<br/><i>M19 · Prevents</i>"]:::def
  n11(["Read the keys of served devices, which the defenses do not cover<br/><i>T19</i>"]):::atk
  n1 --> n2
  n1 --> n5
  n2 -.-o n3
  n3 -.-o n4
  n5 --> n6
  n5 --> n7
  n7 -.-o n8
  n8 --> n9
  n8 --> n10
  n8 -.-o n11
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
```

### Defenses in tree 4

| Defense | Against | Type | Limits |
| --- | --- | --- | --- |
| [M11](mitigations.md#m11) | [T14](threats.md#t14) | Prevents | Where devices obtain the key is not described in [S30](../../studies.md#s30) and [S11](../../studies.md#s11) |
| [M18](mitigations.md#m18) | [T19](threats.md#t19) (in part) | Prevents | Contradicted by its own registration algorithm, which writes the real identity to the ledger ([S30](../../studies.md#s30)) |
| [M19](mitigations.md#m19) | [T19](threats.md#t19) (hash and issuer only) | Prevents | No mechanism described; does not cover device identities ([S20](../../studies.md#s20)) |

## Tree 5: Deny or falsely claim a release or a delivery

A publisher disclaims a release, or a distributor denies or falsely claims a delivery, so nobody can be held accountable. Both defenses only detect: they leave a record afterwards. Release records bind a signing key and not a person.

```mermaid
flowchart TD
  n1(["<b>OR</b> Disclaim a release, or falsely claim or deny a delivery"]):::atk
  n2(["<b>AND</b> Publisher disclaims a release"]):::atk
  n3(["The party is an authorized publisher<br/><i>T18</i>"]):::pre
  n4(["Deny having released an update, for example after a faulty one<br/><i>T18</i>"]):::atk
  n5["Attributable release record kept on a ledger<br/><i>M15 · Detects</i>"]:::det
  n6(["Claim that the publisher's signing key was compromised"]):::atk
  n7(["<b>AND</b> Distributor denies or falsely claims a delivery"]):::atk
  n8(["The party is an authorized distributor<br/><i>T18</i>"]):::pre
  n9(["Deny a delivery, or claim one that did not happen<br/><i>T18</i>"]):::atk
  n10["Delivery receipt signed by the device and checkable by a third party<br/><i>M14 · Detects</i>"]:::det
  n11(["Make a false delivery claim in a case the receipts do not cover"]):::atk
  n1 --> n2
  n1 --> n7
  n2 --> n3
  n2 --> n4
  n4 -.-o n5
  n5 -.-o n6
  n7 --> n8
  n7 --> n9
  n9 -.-o n10
  n10 -.-o n11
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### Defenses in tree 5

| Defense | Against | Type | Limits |
| --- | --- | --- | --- |
| [M14](mitigations.md#m14) | [T18](threats.md#t18) (distributor) | Detects | The device signs before it can test the decryption key, so a receipt alone does not prove a usable delivery ([S23](../../studies.md#s23)) |
| [M15](mitigations.md#m15) | [T18](threats.md#t18) (publisher) | Detects | Binds the signing key, not a person |

Repudiation by the approvers, the notification service, a device and the ledger access path is not in this tree, because no primary study grounds it as a threat. See [gaps.md](gaps.md#records-and-accountability).
