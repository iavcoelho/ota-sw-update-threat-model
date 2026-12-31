# Attack-defense trees

This file shows how an attacker could reach a goal on the delivery path, and what the primary studies place in the way. There are four trees. The larger ones are split into parts that fit on a page, and every part repeats the goal at its root. [Back to the stage overview](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. DoS: denial of service.

## How to read the trees

| Drawing | Meaning |
| --- | --- |
| Red rounded box | An attack step or goal |
| Light orange rounded box, dashed border | A precondition that the attack needs |
| Dark red rounded box, thick dashed border | An attack step that no mitigation of a primary study answers |
| Green box | A defense that prevents, or a group of defenses of which at least one prevents |
| White box, green border | A defense, or a group of defenses, that only detects or recovers |
| Solid arrow | Breaks a goal or a defense into its parts: **OR** means that one part is enough, **AND** that all are needed |
| Dotted line with a circle | A counter: the box at the circle works against the box at the other end |

A defense that detects or recovers does not stop an attack by itself. An attack step that counters a defense shows how the defense can be bypassed or where it does not apply.

The codes are [threats](threats.md) (T) and [mitigations](mitigations.md) (M).

## How the trees fit together

Caption: *The goal of the stage and the four trees. Reading the package does not reach the goal by itself, but it can prepare a substitution or a blocked update. Falsified records are a goal of their own.*

```mermaid
flowchart TD
  G(["<b>OR</b> The end device runs,<br/>or stays on, software the<br/>release authority<br/>did not choose"]):::atk
  G1(["<b>OR</b> Substitute the package<br/><i>T1, T4, T6, T10,<br/>T12, T14, T16</i>"]):::atk
  G2(["<b>OR</b> Deliver older or<br/>already-applied software<br/><i>T8, T9</i>"]):::atk
  G3(["<b>OR</b> Keep the device<br/>on old software<br/><i>T7, T12, T13, T15</i>"]):::atk
  G4(["<b>OR</b> Read the package,<br/>its key or the metadata<br/><i>T2, T3, T4, T5,<br/>T11, T17, T18</i>"]):::atk
  R(["<b>OR</b> Repudiate or falsify<br/>delivery records<br/><i>T19</i>"]):::atk
  G --> G1
  G --> G2
  G --> G3
  G4 -.->|"can prepare"| G1
  G4 -.->|"can prepare"| G3
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
```

| Goal | Tree | Threats covered |
| --- | --- | --- |
| Substitute the package | [Tree 1](#tree-1) | [T1](threats.md#t1), [T4](threats.md#t4), [T6](threats.md#t6), [T10](threats.md#t10), [T12](threats.md#t12), [T14](threats.md#t14), [T16](threats.md#t16) |
| Deliver older software, or keep the device on old software | [Tree 2](#tree-2) | [T7](threats.md#t7), [T8](threats.md#t8), [T9](threats.md#t9), [T12](threats.md#t12), [T13](threats.md#t13), [T15](threats.md#t15) |
| Read the package, its key or the metadata | [Tree 3](#tree-3) | [T2](threats.md#t2), [T3](threats.md#t3), [T4](threats.md#t4), [T5](threats.md#t5), [T11](threats.md#t11), [T17](threats.md#t17), [T18](threats.md#t18) |
| Repudiate or falsify delivery records | [Tree 4](#tree-4) | [T19](threats.md#t19) |

Together, the trees cover all 19 threats and all 22 mitigations.

## <a id="tree-1"></a>Tree 1: substitute the package so that the end device accepts it

There are six ways to reach this goal. The origin signature checked on the end device ([M14](mitigations.md#m14)) answers three of them: a change on the path, a change by a relay, and a false reference value. The use of a shared key on the bus ([T14](threats.md#t14)) has no mitigation, and forged frames are answered only in part.

### Part 1a: change on the path, compromised relay, false reference value

Covers [T1](threats.md#t1) and [T12](threats.md#t12).

```mermaid
%%{init: {"flowchart": {"rankSpacing": 30, "nodeSpacing": 25}}}%%
flowchart LR
  n(["<b>OR</b> Substitute the<br/>package on the delivery<br/>path so the end device<br/>accepts it"]):::atk
  n_1(["<b>AND</b> Modify the package<br/>or its metadata on the<br/>path, unchecked at the<br/>device"]):::atk
  n_1_1(["Modify the package or<br/>its metadata in transit<br/><i>T1</i>"]):::atk
  n_1_1_c["<b>OR</b> Per-hop protection<br/>and detection on the<br/>path"]:::def
  n_1_1_c_1["Mutual certificate<br/>authentication on each<br/>hop<br/><i>M9 · Prevents</i>"]:::def
  n_1_1_c_1_c(["Modify the package on<br/>the hop that<br/>authenticates only the<br/>vendor<br/><i>T1</i>"]):::atk
  n_1_1_c_2["Hash of the download<br/>compared with the<br/>notified hash<br/><i>M7 · Detects</i>"]:::det
  n_1_1_c_2_c(["Break the transport<br/>security that carries<br/>the hash<br/><i>T1</i>"]):::atk
  n_1_1_c_3["Hash check at the relay<br/>before forwarding<br/><i>M20 · Detects</i>"]:::det
  n_1_1_c_3_c(["Pass the altered image<br/>once the relay has<br/>checked it<br/><i>T1</i>"]):::atk
  n_1_2(["No origin check at the<br/>end device<br/><i>T1</i>"]):::pre
  n_1_2_c["Origin signature<br/>verified at the end<br/>device<br/><i>M14 · Prevents</i>"]:::def
  n_1_2_c_c(["Design runs the only<br/>integrity check on a<br/>relay<br/><i>T1</i>"]):::atk
  n_2(["<b>AND</b> A compromised relay<br/>alters or injects the<br/>package toward the<br/>device"]):::atk
  n_2_1(["Relay alters or injects<br/>the package or messages<br/>toward the device<br/><i>T12</i>"]):::atk
  n_2_1_c["Origin signature<br/>verified at the end<br/>device<br/><i>M14 · Prevents</i>"]:::def
  n_2_1_c_c(["Withhold or read the<br/>package at the<br/>compromised relay<br/><i>T12</i>"]):::atk
  n_2_2(["Device trusts the relay<br/>for verification or keys<br/><i>T12</i>"]):::pre
  n_3(["<b>AND</b> Make the device<br/>accept a false reference<br/>value"]):::atk
  n_3_1(["Supply a false reference<br/>value through the relay<br/>or an unsigned<br/>notification<br/><i>T1, T12</i>"]):::atk
  n_3_1_c["Origin signature<br/>verified at the end<br/>device<br/><i>M14 · Prevents</i>"]:::def
  n_3_2(["Device takes its<br/>reference value from the<br/>relay or an unsigned<br/>message<br/><i>T1</i>"]):::pre
  n_1_1_c_4["Transport security on<br/>each hop<br/><i>M6 · Prevents</i>"]:::def
  n --> n_1
  n --> n_2
  n --> n_3
  n_1 --> n_1_1
  n_1 --> n_1_2
  n_1_1 -.-o n_1_1_c
  n_1_1_c --> n_1_1_c_1
  n_1_1_c --> n_1_1_c_2
  n_1_1_c --> n_1_1_c_3
  n_1_1_c --> n_1_1_c_4
  n_1_1_c_1 -.-o n_1_1_c_1_c
  n_1_1_c_2 -.-o n_1_1_c_2_c
  n_1_1_c_3 -.-o n_1_1_c_3_c
  n_1_2 -.-o n_1_2_c
  n_1_2_c -.-o n_1_2_c_c
  n_2 --> n_2_1
  n_2 --> n_2_2
  n_2_1 -.-o n_2_1_c
  n_2_1_c -.-o n_2_1_c_c
  n_3 --> n_3_1
  n_3 --> n_3_2
  n_3_1 -.-o n_3_1_c
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

- [M6](mitigations.md#m6), [M9](mitigations.md#m9), [M7](mitigations.md#m7) and [M20](mitigations.md#m20) protect a single hop, or hold only up to the relay. None of them answers a false reference value, which rests on [M14](mitigations.md#m14) alone. No primary study tests M14 against a hash supplied by a relay.
- [M14](mitigations.md#m14) answers the alteration of the package by a relay, but not the withholding or reading of it. The precondition that the device trusts the relay has no defense of its own.

### Part 1b: false server, and false notification on the update topic

Covers [T10](threats.md#t10) and [T16](threats.md#t16).

```mermaid
%%{init: {"flowchart": {"rankSpacing": 30, "nodeSpacing": 25}}}%%
flowchart LR
  n(["<b>OR</b> Substitute the<br/>package on the delivery<br/>path so the end device<br/>accepts it"]):::atk
  n_4(["Impersonate the server<br/>or broker<br/><i>T10</i>"]):::atk
  n_4_c["<b>OR</b> Mutual authentication<br/>of server, broker and<br/>device"]:::def
  n_4_c_1["Mutual certificate<br/>authentication on each<br/>hop<br/><i>M9 · Prevents</i>"]:::def
  n_4_c_1_c(["Present a certificate<br/>the receiver does not<br/>validate<br/><i>T10</i>"]):::atk
  n_4_c_2["Challenge-response with<br/>fresh random values<br/><i>M12 · Prevents</i>"]:::def
  n_4_c_3["Transport security on<br/>each hop<br/><i>M6 · Prevents</i>"]:::def
  n_6(["<b>AND</b> Inject a forged<br/>notification as a rogue<br/>client on the update<br/>topic"]):::atk
  n_6_1(["Publish a forged<br/>notification to the<br/>update topic<br/><i>T16</i>"]):::atk
  n_6_2(["Topic access not<br/>restricted to<br/>authenticated clients<br/><i>T16</i>"]):::pre
  n_6_2_c["<b>OR</b> Only authenticated<br/>clients can publish or<br/>subscribe"]:::def
  n_6_2_c_1["Topic access<br/>authenticated, firmware<br/>upload and download<br/>restricted to a list<br/><i>M21 · Prevents</i>"]:::def
  n_6_2_c_2["Mutual certificate<br/>authentication on each<br/>hop<br/><i>M9 · Prevents</i>"]:::def
  n_6_2_c_3["Per-session topic names<br/>containing a fresh<br/>random number<br/><i>M11 · Prevents</i>"]:::def
  n --> n_4
  n --> n_6
  n_4 -.-o n_4_c
  n_4_c --> n_4_c_1
  n_4_c --> n_4_c_2
  n_4_c --> n_4_c_3
  n_4_c_1 -.-o n_4_c_1_c
  n_6 --> n_6_1
  n_6 --> n_6_2
  n_6_2 -.-o n_6_2_c
  n_6_2_c --> n_6_2_c_1
  n_6_2_c --> n_6_2_c_2
  n_6_2_c --> n_6_2_c_3
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

- Against a rogue client on the topic, [M21](mitigations.md#m21), [M9](mitigations.md#m9) and [M11](mitigations.md#m11) help only in part. That M11 helps at all is an inference of this review: the study uses the random number only to tell sessions apart.

### Part 1c: forged messages on the in-vehicle bus

Covers [T4](threats.md#t4), [T6](threats.md#t6) and [T14](threats.md#t14).

```mermaid
%%{init: {"flowchart": {"rankSpacing": 30, "nodeSpacing": 25}}}%%
flowchart TD
  n(["<b>OR</b> Substitute the<br/>package on the delivery<br/>path so the end device<br/>accepts it"]):::atk
  n_5(["<b>OR</b> Forge frames or key<br/>messages on the<br/>in-vehicle bus"]):::atk
  n_5_1(["<b>AND</b> Inject a frame or<br/>key message without a<br/>key"]):::atk
  n_5_1_1(["Inject a forged frame or<br/>key message on the bus<br/><i>T6, T4</i>"]):::atk
  n_5_1_1_c["<b>OR</b> Receiver checks on<br/>frames and key<br/>confirmation"]:::def
  n_5_1_1_c_1["Key distribution with<br/>receiver confirmation<br/><i>M1 · Detects</i>"]:::det
  n_5_1_1_c_1_c(["Inject a key message the<br/>receiver confirms<br/><i>T4</i>"]):::atk
  n_5_1_1_c_2["Per-frame sequence<br/>number checked by the<br/>receiver<br/><i>M3 · Prevents</i>"]:::def
  n_5_1_1_c_2_c(["Forge a frame that<br/>passes the sequence<br/>check<br/><i>T6</i>"]):::atk
  n_5_1_2(["Bus access with no<br/>per-sender authenticity<br/><i>T6, T4</i>"]):::pre
  n_5_2(["Use a shared key taken<br/>from one compromised<br/>holder<br/><i>T14</i>"]):::open
  n --> n_5
  n_5 --> n_5_1
  n_5 --> n_5_2
  n_5_1 --> n_5_1_1
  n_5_1 --> n_5_1_2
  n_5_1_1 -.-o n_5_1_1_c
  n_5_1_1_c --> n_5_1_1_c_1
  n_5_1_1_c --> n_5_1_1_c_2
  n_5_1_1_c_1 -.-o n_5_1_1_c_1_c
  n_5_1_1_c_2 -.-o n_5_1_1_c_2_c
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

- [M1](mitigations.md#m1) only detects, and [M3](mitigations.md#m3) is weak: it has no message authentication code and relies on one redundant byte.
- A key taken from one compromised holder ([T14](threats.md#t14)) lets the attacker act as every other holder. No primary study offers an answer.

## <a id="tree-2"></a>Tree 2: older software reaches, or stays on, the end device

Replay is answered in part, for frames, for the setup of a session and for a release that is already applied. A downgrade is checked only at a relay. Withholding by a compromised relay and the exhaustion of resources have no defense in the primary studies.

### Part 2a: deliver older or already-applied software

Covers [T8](threats.md#t8) and [T9](threats.md#t9); the relay that skips the check is [T12](threats.md#t12).

```mermaid
%%{init: {"flowchart": {"rankSpacing": 30, "nodeSpacing": 25}}}%%
flowchart LR
  n(["<b>OR</b> Get the end device to<br/>run or stay on older<br/>software through the<br/>delivery path"]):::atk
  n_1(["<b>OR</b> Deliver older or<br/>already-applied software<br/>to the device"]):::atk
  n_1_1(["<b>OR</b> Replay a captured<br/>message"]):::atk
  n_1_1_1(["Replay a captured frame<br/>or packet<br/><i>T8</i>"]):::atk
  n_1_1_1_c["Per-frame sequence<br/>number checked by the<br/>receiver<br/><i>M3 · Prevents</i>"]:::def
  n_1_1_2(["Replay session-setup<br/>messages<br/><i>T8</i>"]):::atk
  n_1_1_2_c["<b>OR</b> Fresh values in<br/>session setup"]:::def
  n_1_1_2_c_1["Per-session topic names<br/>with a fresh random<br/>number<br/><i>M11 · Prevents</i>"]:::def
  n_1_1_2_c_2["Challenge-response<br/>between device and<br/>publisher with fresh<br/>random numbers<br/><i>M12 · Prevents</i>"]:::def
  n_1_1_3(["Re-send an<br/>already-applied update<br/><i>T8</i>"]):::atk
  n_1_1_3_c["Root of a hash tree<br/>compared with the stored<br/>or notified root<br/><i>M8 · Detects</i>"]:::det
  n_1_2(["Deliver an older validly<br/>signed image<br/><i>T9</i>"]):::atk
  n_1_2_c["Version check at a relay<br/>before forwarding<br/><i>M19 · Detects</i>"]:::det
  n_1_2_c_c(["Compromised relay skips<br/>the version check<br/><i>T12</i>"]):::atk
  n --> n_1
  n_1 --> n_1_1
  n_1 --> n_1_2
  n_1_1 --> n_1_1_1
  n_1_1 --> n_1_1_2
  n_1_1 --> n_1_1_3
  n_1_1_1 -.-o n_1_1_1_c
  n_1_1_2 -.-o n_1_1_2_c
  n_1_1_2_c --> n_1_1_2_c_1
  n_1_1_2_c --> n_1_1_2_c_2
  n_1_1_3 -.-o n_1_1_3_c
  n_1_2 -.-o n_1_2_c
  n_1_2_c -.-o n_1_2_c_c
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

- [M19](mitigations.md#m19) runs at a relay, so it does not help if the relay itself is compromised. A version check on the device was found only in a secondary study ([S10](../../studies.md#s10)), and this model credits only mitigations that a primary study proposes.
- [M3](mitigations.md#m3) covers frames. The study does not say whether it covers whole packages.
- That [M11](mitigations.md#m11) and [M12](mitigations.md#m12) help against replay is an inference of this review.

### Part 2b: keep the device on old software

Covers [T7](threats.md#t7), [T12](threats.md#t12), [T13](threats.md#t13) and [T15](threats.md#t15).

```mermaid
%%{init: {"flowchart": {"rankSpacing": 30, "nodeSpacing": 25}}}%%
flowchart LR
  n(["<b>OR</b> Get the end device to<br/>run or stay on older<br/>software through the<br/>delivery path"]):::atk
  n_2(["<b>OR</b> Keep the device on<br/>old software"]):::atk
  n_2_1(["Withhold the update<br/>notification<br/><i>T15</i>"]):::atk
  n_2_1_c["Update announcements<br/>read from a public<br/>ledger<br/><i>M17 · Prevents</i>"]:::def
  n_2_1_c_c(["Relay drops or delays<br/>the announcement, which<br/>the analysis does not<br/>cover<br/><i>T15</i>"]):::atk
  n_2_2(["<b>OR</b> Withhold or drop the<br/>package or frames"]):::atk
  n_2_2_1(["Withhold the package<br/>through a compromised<br/>relay<br/><i>T12</i>"]):::open
  n_2_2_2(["Drop or jam frames on<br/>the link<br/><i>T7</i>"]):::atk
  n_2_2_2_c["<b>OR</b> Recover lost frames<br/>or detect a lost key<br/>assignment"]:::det
  n_2_2_2_c_1["Retransmission of lost<br/>messages<br/><i>M4 · Recovers</i>"]:::det
  n_2_2_2_c_2["Key distribution with<br/>receiver confirmation<br/><i>M1 · Detects</i>"]:::det
  n_2_2_2_c_c(["Jam the link so that<br/>retransmission cannot<br/>get through<br/><i>T7</i>"]):::atk
  n_2_3(["Exhaust server, broker<br/>or bus resources<br/><i>T13</i>"]):::open
  n --> n_2
  n_2 --> n_2_1
  n_2 --> n_2_2
  n_2 --> n_2_3
  n_2_1 -.-o n_2_1_c
  n_2_1_c -.-o n_2_1_c_c
  n_2_2 --> n_2_2_1
  n_2_2 --> n_2_2_2
  n_2_2_2 -.-o n_2_2_2_c
  n_2_2_2_c --> n_2_2_2_c_1
  n_2_2_2_c --> n_2_2_2_c_2
  n_2_2_2_c -.-o n_2_2_2_c_c
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

- [M14](mitigations.md#m14) covers the alteration of a package by a relay, but not its withholding, so this step is open.
- The only design against the exhaustion of resources is a failover across several channels in a secondary study ([S27](../../studies.md#s27)), so it is not drawn.

## <a id="tree-3"></a>Tree 3: read the package, its key or the metadata

Each step that exposes the payload has a defense. Two steps have no defense: the recovery of a key that is used for a long time ([T5](threats.md#t5)), and the disclosure of metadata and device identity to intermediaries ([T18](threats.md#t18)).

### Part 3a: read on the external link, on the bus or during key establishment

Covers [T2](threats.md#t2), [T3](threats.md#t3), [T4](threats.md#t4) and [T5](threats.md#t5).

```mermaid
%%{init: {"flowchart": {"rankSpacing": 30, "nodeSpacing": 25}}}%%
flowchart LR
  n(["<b>OR</b> Disclose the package,<br/>its key or the update<br/>metadata on the delivery<br/>path"]):::atk
  n_1(["Capture the package on<br/>the external link<br/><i>T2</i>"]):::atk
  n_1_c["<b>OR</b> Payload<br/>confidentiality on the<br/>external link"]:::def
  n_1_c_1["Encrypt the file before<br/>cloud upload, decrypted<br/>only in the ECU<br/>bootloader<br/><i>M5 · Prevents</i>"]:::def
  n_1_c_2["End-to-end publisher and<br/>subscriber channel with<br/>firmware encryption<br/><i>M10 · Prevents</i>"]:::def
  n_1_c_3["Proxy re-encryption per<br/>vehicle, so the relaying<br/>proxy cannot read the<br/>payload<br/><i>M15 · Prevents</i>"]:::def
  n_1_c_4["Payload encrypted before<br/>upload and decrypted at<br/>the gateway<br/><i>M18 · Prevents</i>"]:::def
  n_1_c_5["Transport security on<br/>each hop<br/><i>M6 · Prevents</i>"]:::def
  n_1_c_5_c(["Capture the payload on a<br/>hop without end-to-end<br/>encryption (transport<br/>security only)<br/><i>T2</i>"]):::atk
  n_2(["<b>AND</b> Read the firmware on<br/>the bus or a<br/>device-local link"]):::atk
  n_2_1(["Gain bus or device-local<br/>link access<br/><i>T3</i>"]):::pre
  n_2_2(["Read frames on the bus<br/>or device-local link<br/><i>T3</i>"]):::atk
  n_2_2_c["<b>OR</b> Payload<br/>confidentiality on the<br/>in-vehicle bus"]:::def
  n_2_2_c_1["Per-frame encryption on<br/>the in-vehicle bus<br/><i>M2 · Prevents</i>"]:::def
  n_2_2_c_2["Encrypt the file before<br/>cloud upload, decrypted<br/>only in the ECU<br/>bootloader<br/><i>M5 · Prevents</i>"]:::def
  n_2_2_c_c(["Read the link where it<br/>is unprotected<br/>(device-local link)<br/><i>T3</i>"]):::atk
  n_3(["Intercept or inject the<br/>key-establishment<br/>message<br/><i>T4</i>"]):::atk
  n_3_c["End-to-end publisher and<br/>subscriber channel with<br/>firmware encryption<br/><i>M10 · Prevents</i>"]:::def
  n_3_c_c(["Send an unsigned key<br/>message on the bus<br/><i>T4</i>"]):::atk
  n_4(["Recover a symmetric key<br/>that is used for a long<br/>time<br/><i>T5</i>"]):::open
  n --> n_1
  n --> n_2
  n --> n_3
  n --> n_4
  n_1 -.-o n_1_c
  n_1_c --> n_1_c_1
  n_1_c --> n_1_c_2
  n_1_c --> n_1_c_3
  n_1_c --> n_1_c_4
  n_1_c --> n_1_c_5
  n_1_c_5 -.-o n_1_c_5_c
  n_2 --> n_2_1
  n_2 --> n_2_2
  n_2_2 -.-o n_2_2_c
  n_2_2_c --> n_2_2_c_1
  n_2_2_c --> n_2_2_c_2
  n_2_2_c -.-o n_2_2_c_c
  n_3 -.-o n_3_c
  n_3_c -.-o n_3_c_c
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

- [M18](mitigations.md#m18) protects the payload only up to the relay, and [M6](mitigations.md#m6) only on each hop.
- [M10](mitigations.md#m10) protects the messages that set up the end-to-end channel. It does not protect the unsigned key message on the bus. [M1](mitigations.md#m1) is also listed against [T4](threats.md#t4), but it only confirms receipt, so it is drawn in [tree 1](#tree-1) and not here.
- No defense restricts access to the bus itself.

### Part 3b: read as an intermediary or an unentitled recipient

Covers [T11](threats.md#t11), [T17](threats.md#t17) and [T18](threats.md#t18).

```mermaid
%%{init: {"flowchart": {"rankSpacing": 30, "nodeSpacing": 25}}}%%
flowchart LR
  n(["<b>OR</b> Disclose the package,<br/>its key or the update<br/>metadata on the delivery<br/>path"]):::atk
  n_5(["Read the payload as an<br/>honest-but-curious<br/>intermediary<br/><i>T11</i>"]):::atk
  n_5_c["<b>OR</b> Payload unreadable by<br/>relaying intermediaries"]:::def
  n_5_c_1["End-to-end publisher and<br/>subscriber channel with<br/>firmware encryption<br/><i>M10 · Prevents</i>"]:::def
  n_5_c_2["Proxy re-encryption per<br/>vehicle, so the relaying<br/>proxy cannot read the<br/>payload<br/><i>M15 · Prevents</i>"]:::def
  n_5_c_3["Payload key released<br/>only to entitled<br/>recipients<br/><i>M16 · Prevents</i>"]:::def
  n_5_c_c(["Owner relay decrypts the<br/>payload under the<br/>described design<br/><i>T11</i>"]):::atk
  n_6(["Obtain the payload or<br/>its key as an unentitled<br/>recipient<br/><i>T17</i>"]):::atk
  n_6_c["<b>OR</b> Payload key released<br/>only to entitled<br/>recipients"]:::def
  n_6_c_1["Package encrypted under<br/>a policy-derived key,<br/>released after an<br/>eligibility check<br/><i>M13 · Prevents</i>"]:::def
  n_6_c_2["Payload key released<br/>only to entitled<br/>recipients<br/><i>M16 · Prevents</i>"]:::def
  n_6_c_c(["Read the package key<br/>through the cloud relay<br/><i>T17</i>"]):::atk
  n_7(["Disclose update metadata<br/>and device identity to a<br/>relay or provider<br/><i>T18</i>"]):::open
  n --> n_5
  n --> n_6
  n --> n_7
  n_5 -.-o n_5_c
  n_5_c --> n_5_c_1
  n_5_c --> n_5_c_2
  n_5_c --> n_5_c_3
  n_5_c -.-o n_5_c_c
  n_6 -.-o n_6_c
  n_6_c --> n_6_c_1
  n_6_c --> n_6_c_2
  n_6_c -.-o n_6_c_c
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

- [M13](mitigations.md#m13) claims to keep the package key from the cloud but does not establish it.
- The sharing of an update by a device that paid for it is not drawn, because it is not part of the attack path of [T17](threats.md#t17). [S36](../../studies.md#s36) claims an answer in one section and lists the problem as future work in another (see [threats.md](threats.md#t17-unentitled-recipient)).

## <a id="tree-4"></a>Tree 4: repudiate or falsify delivery records

Covers [T19](threats.md#t19). The one defense is an append-only ledger ([M22](mitigations.md#m22)). It detects and does not prevent. No primary study analyzes repudiation by a relay or by the key authority.

```mermaid
%%{init: {"flowchart": {"rankSpacing": 30, "nodeSpacing": 25}}}%%
flowchart LR
  n(["<b>OR</b> Repudiate or falsify<br/>delivery records"]):::atk
  n_1(["Deny having announced,<br/>delivered or installed<br/>an update<br/><i>T19</i>"]):::atk
  n_1_c["Append-only ledger<br/>records of announcements<br/>and installation<br/>confirmations<br/><i>M22 · Detects</i>"]:::det
  n_1_c_c(["Repudiate a delivery by<br/>a relay or key authority<br/>that the ledger does not<br/>record<br/><i>T19</i>"]):::atk
  n_2(["Falsify the delivery<br/>record<br/><i>T19</i>"]):::atk
  n_2_c["Append-only ledger<br/>records of announcements<br/>and installation<br/>confirmations<br/><i>M22 · Detects</i>"]:::det
  n --> n_1
  n --> n_2
  n_1 -.-o n_1_c
  n_1_c -.-o n_1_c_c
  n_2 -.-o n_2_c
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```
