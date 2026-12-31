# Attack-defense trees

This file shows, as trees, how an attacker may reach four goals that concern the identity, authorization and attestation of a device, and which reported defenses stand in the way. The trees add no new content: they arrange the [threats](threats.md) and [mitigations](mitigations.md) of the stage. The first three are drawn in parts, so that they can be read on the page. [Back to the stage overview](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. PUF: physically unclonable function, a circuit whose response depends on tiny manufacturing differences. Nonce: a random number used once.

## Legend

| Drawing | Meaning |
| --- | --- |
| Pink rounded node | An attack step, or the goal of the attacker at the left. After a defense, it shows where that defense falls short |
| Darker pink, thick dashed border | An attack step that the model marks as open: no reported mitigation answers it |
| Green box | A defense that prevents the attack, or a group of defenses |
| White box, green border | A defense that only **detects** the attack or **recovers** from it. It does not stop the attack by itself |
| Solid arrow | Breaks a node into its parts. **OR** on an attack: any part is enough. **OR** on a group of defenses: the parts are alternatives, mostly from different studies |
| Dotted line with a circle | The node on the right counters the node on the left: a defense against an attack, or an attack that defeats a defense |

The trees are read from left to right. The identifiers under a label name the threat (T) or the mitigation (M). The details of each defense are in the [mitigation list](mitigations.md#mitigation-list).

| Tree | Goal of the attacker | Threats | Mitigations |
| --- | --- | --- | --- |
| [Tree 1](#tree-1-a-false-device-is-accepted-as-legitimate) | Get an attacker-controlled device or identity accepted | [T1](threats.md#t1), [T2](threats.md#t2), [T3](threats.md#t3), [T4](threats.md#t4), [T5](threats.md#t5), [T6](threats.md#t6), [T13](threats.md#t13), [T16](threats.md#t16), [T17](threats.md#t17) | [M1](mitigations.md#m1), [M5](mitigations.md#m5), [M6](mitigations.md#m6), [M7](mitigations.md#m7), [M8](mitigations.md#m8), [M9](mitigations.md#m9), [M11](mitigations.md#m11), [M12](mitigations.md#m12), [M13](mitigations.md#m13), [M14](mitigations.md#m14), [M15](mitigations.md#m15), [M16](mitigations.md#m16), [M21](mitigations.md#m21), [M22](mitigations.md#m22), [M24](mitigations.md#m24), [M25](mitigations.md#m25), [M27](mitigations.md#m27), [M30](mitigations.md#m30), [M31](mitigations.md#m31), [M33](mitigations.md#m33), [M35](mitigations.md#m35) |
| [Tree 2](#tree-2-an-update-is-released-for-the-wrong-device-or-on-a-false-state) | Get an update authorized or released for the wrong device, or on a false device state | [T4](threats.md#t4), [T7](threats.md#t7), [T9](threats.md#t9), [T10](threats.md#t10), [T11](threats.md#t11), [T15](threats.md#t15), [T18](threats.md#t18) | [M1](mitigations.md#m1), [M2](mitigations.md#m2), [M3](mitigations.md#m3), [M4](mitigations.md#m4), [M5](mitigations.md#m5), [M10](mitigations.md#m10), [M16](mitigations.md#m16), [M17](mitigations.md#m17), [M18](mitigations.md#m18), [M20](mitigations.md#m20), [M26](mitigations.md#m26), [M28](mitigations.md#m28), [M29](mitigations.md#m29), [M32](mitigations.md#m32), [M34](mitigations.md#m34) |
| [Tree 3](#tree-3-keys-firmware-or-personal-data-are-disclosed) | Disclose device-held keys, plaintext firmware or personal data | [T2](threats.md#t2), [T5](threats.md#t5), [T7](threats.md#t7), [T8](threats.md#t8), [T11](threats.md#t11), [T12](threats.md#t12), [T13](threats.md#t13), [T14](threats.md#t14), [T16](threats.md#t16) | [M2](mitigations.md#m2), [M7](mitigations.md#m7), [M11](mitigations.md#m11), [M16](mitigations.md#m16), [M17](mitigations.md#m17), [M19](mitigations.md#m19), [M20](mitigations.md#m20), [M21](mitigations.md#m21), [M23](mitigations.md#m23), [M26](mitigations.md#m26), [M30](mitigations.md#m30), [M33](mitigations.md#m33) |
| [Tree 4](#tree-4-legitimate-devices-are-kept-from-receiving-updates) | Keep legitimate devices from receiving updates | [T12](threats.md#t12), [T19](threats.md#t19) | [M8](mitigations.md#m8) |

Together, the four trees cover the 19 threats and the 35 mitigations of the stage. A mitigation that answers several threats appears in several branches.

## Tree 1: a false device is accepted as legitimate

The attacker wants a device or identity under their control to be accepted as legitimate. The in-vehicle anchor or gateway ([T4](threats.md#t4)) comes back as the attack that defeats several defenses. The check of the hardware at authentication ([M13](mitigations.md#m13)) only detects, and the revocation of a group key ([M33](mitigations.md#m33)) only recovers.

### 1a. The seven routes

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["<b>OR</b> Get an attacker-controlled device or identity accepted as a legitimate device"]):::atk
  n2(["Impersonate an ECU, device or vehicle identity<br/><i>T1 · tree 1b</i>"]):::atk
  n3(["Clone a device, substitute its hardware, or reuse stolen credentials or binding data<br/><i>T2 · tree 1c</i>"]):::atk
  n4(["Replay a captured authentication, authorization or attestation message<br/><i>T3 · tree 1d</i>"]):::atk
  n5(["Obtain or substitute device credentials during provisioning, distribution or renewal<br/><i>T5 · tree 1e</i>"]):::atk
  n6(["Harvest keys by abusing credential renewal requests<br/><i>T6 · tree 1e</i>"]):::atk
  n7(["Obtain device keys held by the enrollment or derivation authority<br/><i>T16 · tree 1f</i>"]):::atk
  n8(["Forge an update or impersonate a device with a key that another holder also holds<br/><i>T17 · tree 1f</i>"]):::atk
  n1 --> n2
  n1 --> n3
  n1 --> n4
  n1 --> n5
  n1 --> n6
  n1 --> n7
  n1 --> n8
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 1b. Impersonation (T1)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["Impersonate an ECU, device or vehicle identity<br/><i>T1</i>"]):::atk
  n2["<b>OR</b> Device identity proven by possession of a unique credential"]:::def
  n3["Device key pair registered at enrollment, with key fingerprint<br/><i>M11 · Prevents</i>"]:::def
  n4(["Copy a software-held device key<br/><i>T2</i>"]):::atk
  n5["Single-use, expiring nonce signed by the device key<br/><i>M14 · Prevents</i>"]:::def
  n6["Server-side trust score from held evidence, with a minimum for access<br/><i>M16 · Prevents</i>"]:::def
  n7(["Pass the cryptographic check and one contextual check<br/><i>T1, T2</i>"]):::atk
  n8["Certificate-based mutual authentication through the in-vehicle gateway<br/><i>M25 · Prevents</i>"]:::def
  n9(["Compromise the in-vehicle gateway, on which the exchange depends<br/><i>T4</i>"]):::atk
  n10["PUF challenge-response with reference responses kept off-chain<br/><i>M31 · Prevents</i>"]:::def
  n11(["Read or replay the PUF reference responses<br/><i>T2</i>"]):::atk
  n12["Tier admission by possession of the tier's shared key<br/><i>M35 · Prevents</i>"]:::def
  n13(["Hold a tier's shared key and pass its admission<br/><i>T17</i>"]):::atk
  n14(["Impersonate a device in a design that has no device credential<br/><i>T1</i>"]):::open
  n3 -.-o n4
  n2 --> n3
  n2 --> n5
  n6 -.-o n7
  n2 --> n6
  n8 -.-o n9
  n2 --> n8
  n10 -.-o n11
  n2 --> n10
  n12 -.-o n13
  n2 --> n12
  n2 -.-o n14
  n1 -.-o n2
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

The six defenses are alternatives from different designs. The last attack step is not aimed at one of them: some designs give the device no credential at all.

### 1c. Cloning, substituted hardware and stolen credentials (T2)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["Clone a device, substitute its hardware, or reuse stolen credentials or binding data<br/><i>T2</i>"]):::atk
  n2["<b>OR</b> Identity bound to hardware or to a protected key"]:::def
  n3["Hardware fingerprint bound at enrollment, with quarantine on mismatch<br/><i>M12 · Prevents</i>"]:::def
  n4(["Substitute hardware after enrollment, where only enrollment is checked<br/><i>T2</i>"]):::atk
  n5["Hardware-state hash compared with the enrolled fingerprint at each authentication<br/><i>M13 · Detects</i>"]:::det
  n6(["Pass authentication with a valid signature and fresh counter despite a drift failure<br/><i>T2</i>"]):::atk
  n7["ECU key held in the secure world of a trusted execution environment<br/><i>M21 · Prevents</i>"]:::def
  n8(["Extract the key through a side channel of the isolated environment<br/><i>T13</i>"]):::open
  n9["Enrollment-time bus bit-timing fingerprint in the ECU certificate, with duplicate check<br/><i>M24 · Prevents</i>"]:::def
  n10(["Obtain the device key where the vehicle maker generated it<br/><i>T16</i>"]):::atk
  n11["Server-side trust score from held evidence, with a minimum for access<br/><i>M16 · Prevents</i>"]:::def
  n12(["Pass the cryptographic check and one contextual check<br/><i>T1, T2</i>"]):::atk
  n13["PUF challenge-response with reference responses kept off-chain<br/><i>M31 · Prevents</i>"]:::def
  n14(["Read or replay the PUF reference responses<br/><i>T2</i>"]):::atk
  n3 -.-o n4
  n2 --> n3
  n5 -.-o n6
  n2 --> n5
  n7 -.-o n8
  n2 --> n7
  n9 -.-o n10
  n2 --> n9
  n11 -.-o n12
  n2 --> n11
  n13 -.-o n14
  n2 --> n13
  n1 -.-o n2
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

[M2](mitigations.md#m2) is not drawn here, because it answers [T2](threats.md#t2) only by inference of this review.

### 1d. Replay (T3)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["Replay a captured authentication, authorization or attestation message<br/><i>T3</i>"]):::atk
  n2["<b>OR</b> Receiving party accepts only fresh, single-use exchanges"]:::def
  n3["Single-use, expiring nonce signed by the device key<br/><i>M14 · Prevents</i>"]:::def
  n4["Device-signed evidence bound to a strictly increasing counter and a timestamp<br/><i>M15 · Prevents</i>"]:::def
  n5["Reject a session identifier older than a threshold before key derivation<br/><i>M6 · Prevents</i>"]:::def
  n6(["Replay a message within the time threshold, which the formal model does not cover<br/><i>T3</i>"]):::atk
  n7["Fresh nonce in each request and reply<br/><i>M22 · Prevents</i>"]:::def
  n8["Attestation state changed only by a backend-authorized command bound to a fresh challenge<br/><i>M1 · Prevents</i>"]:::def
  n9(["Compromise the in-vehicle trust anchor<br/><i>T4</i>"]):::atk
  n10["Certificate-based mutual authentication through the in-vehicle gateway<br/><i>M25 · Prevents</i>"]:::def
  n11(["Compromise the in-vehicle gateway, on which the exchange depends<br/><i>T4</i>"]):::atk
  n12["Per-update key derived only after the anchor verifies the backend signature<br/><i>M27 · Prevents</i>"]:::def
  n13(["Compromise the in-vehicle trust anchor<br/><i>T4</i>"]):::atk
  n2 --> n3
  n2 --> n4
  n5 -.-o n6
  n2 --> n5
  n2 --> n7
  n8 -.-o n9
  n2 --> n8
  n10 -.-o n11
  n2 --> n10
  n12 -.-o n13
  n2 --> n12
  n1 -.-o n2
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

The freshness checks that compare times depend on a clock. No threat of the model targets the time source ([AS14](system-model.md#as14)), so no such attack is drawn.

### 1e. Credentials leaked in provisioning or renewal (T5), and abuse of renewal requests (T6)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["Obtain or substitute device credentials during provisioning, distribution or renewal<br/><i>T5</i>"]):::atk
  n2["<b>OR</b> Credentials kept confidential and integrity-protected"]:::def
  n3["Renewal over an authenticated channel, with the new key list signed and wrapped per ECU<br/><i>M7 · Prevents</i>"]:::def
  n4(["Read new keys in clear at the gateway [review inference]<br/><i>T5</i>"]):::atk
  n5["Per-ECU secret provisioned into the ECU and anchor only, in a non-exportable key<br/><i>M30 · Prevents</i>"]:::def
  n6(["Read or substitute the per-ECU secret during plant provisioning<br/><i>T5</i>"]):::atk
  n7["Group-key registry with revocation enforced by the distributor<br/><i>M33 · Recovers</i>"]:::det
  n8(["Keep using a revoked key on devices that do not check revocation<br/><i>T5</i>"]):::atk
  n9(["Leak or substitute the initial key: its last hop to the ECU has no described protection<br/><i>T5</i>"]):::open
  n3 -.-o n4
  n2 --> n3
  n5 -.-o n6
  n2 --> n5
  n7 -.-o n8
  n2 --> n7
  n2 -.-o n9
  n1 -.-o n2
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["Harvest keys by abusing credential renewal requests<br/><i>T6</i>"]):::atk
  n2["<b>OR</b> Renewal requests gated by a user-held token and a rate limit"]:::def
  n3["Renewal gated by a user-held authorization token with an issuance limit<br/><i>M8 · Prevents</i>"]:::def
  n4(["Renew keys beyond the unstated limit<br/><i>T6</i>"]):::atk
  n5["Token reuse blocked by a log of token issuance and use<br/><i>M9 · Prevents</i>"]:::def
  n6(["Reuse a renewal token that the log does not block<br/><i>T6</i>"]):::atk
  n3 -.-o n4
  n2 --> n3
  n5 -.-o n6
  n2 --> n5
  n1 -.-o n2
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

Both defenses against [T6](threats.md#t6) are only designs, and the limit of the token is not given as a number.

### 1f. Keys held by an authority (T16), and keys shared by several holders (T17)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["Obtain device keys held by the enrollment or derivation authority<br/><i>T16</i>"]):::atk
  n2["Device secrets kept away from the backend<br/><i>M30 · Prevents</i>"]:::def
  n3(["Compromise the authority in designs where it holds device secrets<br/><i>T16</i>"]):::atk
  n4["Key pair generated on the device, only the public key registered<br/><i>M11 · Prevents</i>"]:::def
  n5(["Copy the key, which is held in software<br/><i>T2</i>"]):::atk
  n2 -.-o n3
  n1 -.-o n2
  n4 -.-o n5
  n1 -.-o n4
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["Forge an update or impersonate a device with a key that another holder also holds<br/><i>T17</i>"]):::atk
  n2["<b>OR</b> Unique per-ECU keys with no key shared across holders"]:::def
  n3["ECU-held unique key from which a per-update key is derived, checked on each update<br/><i>M5 · Prevents</i>"]:::def
  n4(["Derive any ECU's key from the server master secret<br/><i>T16</i>"]):::atk
  n5["Per-ECU secret provisioned into the ECU and anchor only, in a non-exportable key<br/><i>M30 · Prevents</i>"]:::def
  n6(["Read or substitute the per-ECU secret during plant provisioning<br/><i>T5</i>"]):::atk
  n3 -.-o n4
  n2 --> n3
  n5 -.-o n6
  n2 --> n5
  n1 -.-o n2
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

[M11](mitigations.md#m11) and [M30](mitigations.md#m30) are alternatives. The first keeps the private key on the device, the second keeps the secret in the ECU and its anchor. Designs that share one key among several holders ([S13](../../studies.md#s13), [S21](../../studies.md#s21), [S32](../../studies.md#s32)) have no defense against [T17](threats.md#t17).

## Tree 2: an update is released for the wrong device or on a false state

The attacker wants an update to be released for a device that should not receive it, or on a false statement about the state of the device. Four steps are open: the compromise of the anchor itself, which the studies exclude by assumption; a false success report after installation; a forged consent; and a path to the firmware that bypasses device authentication.

### 2a. The seven routes

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["<b>OR</b> Authorize or release an update for the wrong device, or on a false device state"]):::atk
  n2(["<b>OR</b> Compromise or bypass the in-vehicle anchor or an intermediary that verifies for the device<br/><i>tree 2b</i>"]):::atk
  n3(["<b>OR</b> Misuse authorization or key-management rights<br/><i>tree 2c</i>"]):::atk
  n4(["<b>OR</b> Make the device or verifier accept a false software or trust state<br/><i>tree 2d</i>"]):::atk
  n5(["Present an old authorization or attestation policy after a software change<br/><i>T10 · tree 2e</i>"]):::atk
  n6(["<b>OR</b> Obtain or accept firmware or keys for a device that should not receive them<br/><i>tree 2f</i>"]):::atk
  n7(["Substitute the verification reference the device compares against<br/><i>T15 · tree 2e</i>"]):::atk
  n8(["<b>OR</b> Install an update without the owner's consent<br/><i>tree 2g</i>"]):::atk
  n1 --> n2
  n1 --> n3
  n1 --> n4
  n1 --> n5
  n1 --> n6
  n1 --> n7
  n1 --> n8
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 2b. The anchor or an intermediary is compromised (T4)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["<b>OR</b> Compromise or bypass the in-vehicle anchor or an intermediary that verifies for the device"]):::atk
  n2(["Forward a malicious update through the in-vehicle anchor<br/><i>T4</i>"]):::atk
  n3["ECU-held unique key with per-update key derivation and tag check<br/><i>M5 · Prevents</i>"]:::def
  n4(["Intercept or substitute the key through the gateway at provisioning or rekeying<br/><i>T4</i>"]):::atk
  n5(["Compromise the in-vehicle anchor itself, or its host<br/><i>T4</i>"]):::open
  n6(["Tamper with the update on the broker-to-device link<br/><i>T4</i>"]):::atk
  n7["Device verifies the image hash and the manufacturer signature before flashing<br/><i>M32 · Prevents</i>"]:::def
  n8(["Compromise the edge server, or exploit the unstated source of the verification key<br/><i>T4</i>"]):::atk
  n3 -.-o n4
  n2 -.-o n3
  n1 --> n2
  n1 --> n5
  n7 -.-o n8
  n6 -.-o n7
  n1 --> n6
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 2c. Rights are misused from inside (T7)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["<b>OR</b> Misuse authorization or key-management rights"]):::atk
  n2(["Release firmware or keys to a recipient the rules exclude<br/><i>T7</i>"]):::atk
  n3["Permitted-recipient list checked inside the enclave before release<br/><i>M20 · Prevents</i>"]:::def
  n4(["Put a wrong recipient on the list at the manufacturer, which is trusted to write it<br/><i>T7</i>"]):::atk
  n5(["Change authorization state, then alter the records or deny the action<br/><i>T7</i>"]):::atk
  n6["<b>OR</b> Detection of insider changes through logging and central review"]:::def
  n7["Central audit of token issuance, verification and rekey records<br/><i>M10 · Detects</i>"]:::det
  n8["Audit logging of enrollment, authentication and authorization events<br/><i>M18 · Detects</i>"]:::det
  n9(["Alter the logs; tamper evidence is claimed without a mechanism<br/><i>T7</i>"]):::atk
  n3 -.-o n4
  n2 -.-o n3
  n1 --> n2
  n6 --> n7
  n6 --> n8
  n6 -.-o n9
  n5 -.-o n6
  n1 --> n5
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

[M10](mitigations.md#m10) and [M18](mitigations.md#m18) detect the misuse and do not stop it.

### 2d. A false software or trust state is accepted (T9)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["<b>OR</b> Make the device or verifier accept a false software or trust state"]):::atk
  n2(["Forge attestation evidence for a software state that was not installed<br/><i>T9</i>"]):::atk
  n3["<b>OR</b> Attestation bound to device secret and measured firmware, with signed-policy changes"]:::def
  n4["Attestation state changed only by a policy-authorized command bound to a fresh challenge of the anchor<br/><i>M1 · Prevents</i>"]:::def
  n5["Attestation key derived from the device-unique secret and measured firmware<br/><i>M2 · Prevents</i>"]:::def
  n6(["Change the software after the boot-time measurement<br/><i>T9</i>"]):::atk
  n7(["Present a trusted state or a high trust score<br/><i>T9</i>"]):::atk
  n8["<b>OR</b> Drive state and trust score gated on attested or server-computed evidence"]:::def
  n9["Drive state released only after every ECU attests<br/><i>M4 · Prevents</i>"]:::def
  n10["Trust score computed by the server only from evidence it holds, with a minimum<br/><i>M16 · Prevents</i>"]:::def
  n11(["Pass the cryptographic check and one contextual check with a fresh counter<br/><i>T9</i>"]):::atk
  n12(["Send a false success report after installation: its authentication is not described<br/><i>T9</i>"]):::open
  n3 --> n4
  n3 --> n5
  n3 -.-o n6
  n2 -.-o n3
  n1 --> n2
  n8 --> n9
  n8 --> n10
  n8 -.-o n11
  n7 -.-o n8
  n1 --> n7
  n1 --> n12
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 2e. A stale policy (T10), and a substituted reference value (T15)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["Present an old authorization or attestation policy after a software change<br/><i>T10</i>"]):::atk
  n2["<b>OR</b> Superseded policies invalidated by a version counter"]:::def
  n3["Counter in the anchor revokes superseded attestation policies<br/><i>M3 · Prevents</i>"]:::def
  n4["Installation policy with a version counter that invalidates superseded policies<br/><i>M28 · Prevents</i>"]:::def
  n5(["Exploit an unsettled rule for who advances the policy counter<br/><i>T10</i>"]):::atk
  n2 --> n3
  n2 --> n4
  n2 -.-o n5
  n1 -.-o n2
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["Substitute the verification reference the device compares against<br/><i>T15</i>"]):::atk
  n2["Device verifies the image hash and the manufacturer signature before flashing<br/><i>M32 · Prevents</i>"]:::def
  n3(["Device does not hold the issuer's verification key, so the check does not bind<br/><i>T15</i>"]):::atk
  n2 -.-o n3
  n1 -.-o n2
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 2f. Release to the wrong device (T11)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["<b>OR</b> Obtain or accept firmware or keys for a device that should not receive them"]):::atk
  n2(["Request release for a device with no trusted record<br/><i>T11</i>"]):::atk
  n3["<b>OR</b> Release gate refuses devices without a trusted record"]:::def
  n4["Server-computed trust score with a minimum for access<br/><i>M16 · Prevents</i>"]:::def
  n5["Update server asks the authorization service before each delivery<br/><i>M17 · Prevents</i>"]:::def
  n6(["Authorization service unreachable, so the release behavior is unspecified"]):::atk
  n7(["Obtain the release key for a recipient outside the permitted list<br/><i>T11</i>"]):::atk
  n8["Permitted-recipient list checked inside the enclave before release<br/><i>M20 · Prevents</i>"]:::def
  n9(["Have the gateway send the package key to an unintended ECU<br/><i>T11</i>"]):::atk
  n10["Gateway checks target ECUs against its version manifest before sending the key<br/><i>M26 · Prevents</i>"]:::def
  n11(["Exploit the undefined rule for a reasonable target request<br/><i>T11</i>"]):::atk
  n12(["Fetch firmware from a plaintext broker topic or a public storage path<br/><i>T11</i>"]):::open
  n3 --> n4
  n5 -.-o n6
  n3 --> n5
  n2 -.-o n3
  n1 --> n2
  n7 -.-o n8
  n1 --> n7
  n10 -.-o n11
  n9 -.-o n10
  n1 --> n9
  n1 --> n12
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

The enclave check of the recipient list ([M20](mitigations.md#m20)) is described. What the release service does when the authorization service cannot be reached is not specified ([A4-R20](requirements.md#a4-r20)).

### 2g. Installation without consent (T18)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["<b>OR</b> Install an update without the owner's consent"]):::atk
  n2(["Forge the owner's consent over the phone or Bluetooth channel<br/><i>T18</i>"]):::open
  n3(["Label an update critical so that the consent step is skipped<br/><i>T18</i>"]):::atk
  n4["Owner consent on a paired phone; backend criticality class decides when it is required<br/><i>M34 · Prevents</i>"]:::def
  n5(["Administrator portal not authenticated, so the criticality class can be changed<br/><i>T18</i>"]):::atk
  n6(["Report a forged owner confirmation from a component<br/><i>T18</i>"]):::atk
  n7["Installation policy requiring signed confirmations from condition components<br/><i>M29 · Prevents</i>"]:::def
  n8(["Confirming components are trusted, not attested<br/><i>T18</i>"]):::atk
  n1 --> n2
  n4 -.-o n5
  n3 -.-o n4
  n1 --> n3
  n7 -.-o n8
  n6 -.-o n7
  n1 --> n6
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

## Tree 3: keys, firmware or personal data are disclosed

The attacker wants device keys, plaintext firmware or personal data. Four steps are open: the initial distribution of keys, side channels, the exposure of personal data, and an open path to the firmware.

### 3a. The six routes

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["<b>OR</b> Disclose device-held keys, plaintext firmware or personal data"]):::atk
  n2(["<b>OR</b> Leak or substitute device credentials in provisioning, distribution or renewal<br/><i>tree 3b</i>"]):::atk
  n3(["<b>OR</b> Compromise the operating system or hypervisor to read keys or plaintext<br/><i>tree 3c</i>"]):::atk
  n4(["Recover keys through a side channel of the isolated environment or of the cryptographic operations<br/><i>T13</i>"]):::open
  n5(["Read personal information from the traffic or the backend<br/><i>T14</i>"]):::open
  n6(["<b>OR</b> Obtain firmware or keys by bypassing the release policy or device checks<br/><i>tree 3d</i>"]):::atk
  n7(["Obtain device keys held by the enrollment or derivation authority<br/><i>T16</i>"]):::atk
  n8["Per-ECU secret provisioned in the plant and wrapped in a non-exportable key<br/><i>M30 · Prevents</i>"]:::def
  n9(["Plant or backend keeps a copy of the per-ECU secret<br/><i>T16</i>"]):::atk
  n10["Key pair generated on the device, only the public key registered<br/><i>M11 · Prevents</i>"]:::def
  n11(["Copy the key, which is held in software<br/><i>T2</i>"]):::atk
  n1 --> n2
  n1 --> n3
  n1 --> n4
  n1 --> n5
  n1 --> n6
  n8 -.-o n9
  n7 -.-o n8
  n10 -.-o n11
  n7 -.-o n10
  n1 --> n7
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### 3b. Credentials leaked in provisioning, distribution or renewal (T5)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["<b>OR</b> Leak or substitute device credentials in provisioning, distribution or renewal"]):::atk
  n2(["Leak or substitute credentials during plant provisioning<br/><i>T5</i>"]):::atk
  n3["Per-ECU secret provisioned in the plant and wrapped in a non-exportable key<br/><i>M30 · Prevents</i>"]:::def
  n4(["Plant or backend keeps a copy of the per-ECU secret<br/><i>T16</i>"]):::atk
  n5(["Leak or substitute credentials during renewal<br/><i>T5</i>"]):::atk
  n6["Renewal over an authenticated channel with keys wrapped per ECU<br/><i>M7 · Prevents</i>"]:::def
  n7(["Read each new key in clear at the gateway [review inference]<br/><i>T5</i>"]):::atk
  n8(["Leak or substitute the initial key: the distributor is not otherwise authenticated, and the last hop to the ECU has no described protection<br/><i>T5</i>"]):::open
  n9["Revoke a leaked group key at the distributor<br/><i>M33 · Recovers</i>"]:::det
  n10(["Misuse the manager role to keep a revoked key valid<br/><i>T7</i>"]):::atk
  n3 -.-o n4
  n2 -.-o n3
  n1 --> n2
  n6 -.-o n7
  n5 -.-o n6
  n1 --> n5
  n1 --> n8
  n9 -.-o n10
  n1 -.-o n9
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

The initial key is signed by the server and checked on a trusted device, but the distributor is not otherwise authenticated.

### 3c. A hostile operating system (T8)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["<b>OR</b> Compromise the operating system or hypervisor to read keys or plaintext"]):::atk
  n2(["Read keys or plaintext from the server operating system<br/><i>T8</i>"]):::atk
  n3["<b>OR</b> Server keys protected by a hardware enclave"]:::def
  n4["Server keys sealed in a hardware enclave, used only inside it<br/><i>M19 · Prevents</i>"]:::def
  n5(["Extract enclave keys through side channels<br/><i>T13</i>"]):::open
  n6["Remote attestation of the server enclave before keys are released<br/><i>M23 · Prevents</i>"]:::def
  n7(["Compromise the vendor's attestation service<br/><i>T8</i>"]):::atk
  n8(["Read keys or plaintext from the ECU operating system<br/><i>T8</i>"]):::atk
  n9["<b>OR</b> Keys of the ECU protected by hardware"]:::def
  n10["ECU key held in an isolated environment<br/><i>M21 · Prevents</i>"]:::def
  n11(["Extract the keys held there through side channels<br/><i>T13</i>"]):::open
  n12["Attestation key derived on the ECU from its device secret and measured firmware<br/><i>M2 · Prevents</i>"]:::def
  n13(["Compromise the operating system after boot<br/><i>T8</i>"]):::atk
  n4 -.-o n5
  n3 --> n4
  n6 -.-o n7
  n3 --> n6
  n2 -.-o n3
  n1 --> n2
  n10 -.-o n11
  n9 --> n10
  n12 -.-o n13
  n9 --> n12
  n8 -.-o n9
  n1 --> n8
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

[M1](mitigations.md#m1) and [M27](mitigations.md#m27) also answer [T8](threats.md#t8). They protect the attestation state and the derivation of the update key rather than the secrecy of stored keys, so they are not drawn here.

### 3d. Firmware or keys obtained outside the release policy (T11)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["<b>OR</b> Obtain firmware or keys by bypassing the release policy or device checks"]):::atk
  n2(["Obtain firmware or keys without satisfying the release policy<br/><i>T11</i>"]):::atk
  n3["<b>OR</b> Release only to devices that satisfy the policy"]:::def
  n4["Release gate: no delivery to devices without a trusted record<br/><i>M17 · Prevents</i>"]:::def
  n5(["Release unchecked when the authorization service is unavailable<br/><i>T12</i>"]):::atk
  n6["Server trust score with a minimum for access<br/><i>M16 · Prevents</i>"]:::def
  n7(["Pass the trust threshold with a valid signature and one contextual check<br/><i>T11</i>"]):::atk
  n8["Permitted-recipient list bound to each encrypted block and checked in the enclave<br/><i>M20 · Prevents</i>"]:::def
  n9(["Send keys to the server without the recipient check<br/><i>T11</i>"]):::atk
  n10(["Obtain firmware for an unintended ECU or hardware type<br/><i>T11</i>"]):::atk
  n11["Gateway checks target ECUs against the version manifest before sending the key<br/><i>M26 · Prevents</i>"]:::def
  n12(["Get a wrong target set accepted, because the rule for a reasonable request is undefined<br/><i>T11</i>"]):::atk
  n13(["Fetch firmware over an open download or broker path that bypasses device authentication<br/><i>T11</i>"]):::open
  n4 -.-o n5
  n3 --> n4
  n6 -.-o n7
  n3 --> n6
  n8 -.-o n9
  n3 --> n8
  n2 -.-o n3
  n1 --> n2
  n11 -.-o n12
  n10 -.-o n11
  n1 --> n10
  n1 --> n13
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

## Tree 4: legitimate devices are kept from receiving updates

The attacker makes a service unavailable ([T12](threats.md#t12)), or has genuine devices locked out by an alert or a quarantine ([T19](threats.md#t19)). Only the key service has a mitigation, which gives no numeric limit. The other three steps are open.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 40, "wrappingWidth": 210, "padding": 8}}}%%
flowchart LR
  n1(["<b>OR</b> Keep legitimate devices from receiving updates"]):::atk
  n2(["Make the key service unavailable<br/><i>T12</i>"]):::atk
  n3["Renewal requests gated by a user-held token with an issuance limit<br/><i>M8 · Prevents</i>"]:::def
  n4(["Exhaust the key service despite the issuance limit<br/><i>T12</i>"]):::atk
  n5(["Make the authorization or attestation service unavailable<br/><i>T12</i>"]):::open
  n6(["<b>OR</b> Lock a legitimate device out of updates by alert or quarantine"]):::atk
  n7(["Forge a mismatch alert: it gets a session blocked, and could lead to a whole region being blocked [review inference]<br/><i>T19</i>"]):::open
  n8(["Trigger quarantine of a genuine device through hardware drift<br/><i>T19</i>"]):::open
  n3 -.-o n4
  n2 -.-o n3
  n1 --> n2
  n1 --> n5
  n6 --> n7
  n6 --> n8
  n1 --> n6
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

The quarantine of [M12](mitigations.md#m12) and the release gate of [M17](mitigations.md#m17) are the mechanisms that [T19](threats.md#t19) abuses. They are not drawn as defenses here.
