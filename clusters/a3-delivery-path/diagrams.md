# Diagrams

This file shows how an update travels to the device: a data-flow diagram (one overview and three detail views, because a single drawing would be too dense) and a map of who can read or change the update at each hop. The diagrams that show how attacks combine are in [attack-defense-trees.md](attack-defense-trees.md). [Back to the stage overview](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. TLS: Transport Layer Security, the usual protection of internet connections. VPN: virtual private network. CRC: cyclic redundancy check, a test for accidental errors in data.

**How to read the data-flow diagrams**

| Drawing | Meaning |
| --- | --- |
| Blue rectangle | External entity (EE), a party outside the stage |
| White rounded box | Process (P) |
| Yellow cylinder | Data store (DS) |
| Gray rectangle | An outside attacker position, named by its trust level ([TL5](system-model.md#tl5) or [TL6](system-model.md#tl6)) |
| Dashed red frame | Trust boundary (TB) |
| Arrow | Data flow (F); an arrow with two heads goes both ways |
| Dotted line | Where an attacker position reaches the system |
| Label "threats: ... / by: ..." | The [threats](threats.md) that attach there, and the [mitigations](mitigations.md) of the primary studies that answer them |

All elements are generic: no single design contains all of them. The marked mitigations differ in strength. [M1](mitigations.md#m1), [M7](mitigations.md#m7), [M8](mitigations.md#m8), [M19](mitigations.md#m19), [M20](mitigations.md#m20) and [M22](mitigations.md#m22) only detect, and [M4](mitigations.md#m4) only recovers, so they do not stop an attack by themselves.

## Data-flow diagram: overview

Caption: *Data-flow diagram of the delivery path, without threats. The update leaves the release side on the left and reaches the end device on the right. Dashed red frames are the trust boundaries.*

```mermaid
%%{init: {"flowchart": {"rankSpacing": 30, "nodeSpacing": 30}}}%%
flowchart LR
  subgraph TB1["TB1: release side"]
    EE1["<b>EE1</b> Release origin"]:::ent
    EE2["<b>EE2</b> Key authority"]:::ent
  end
  subgraph TB2["TB2: third parties"]
    P1("<b>P1</b> Message broker"):::proc
    DS1[("<b>DS1</b> Package store")]:::store
    P2("<b>P2</b> Re-encryption<br/>proxy"):::proc
    DS2[("<b>DS2</b> Public ledger")]:::store
  end
  subgraph TB3["TB3: vehicle or site edge"]
    P3("<b>P3</b> Edge relay"):::proc
  end
  subgraph TB4["TB4: bus or local link"]
    P4("<b>P4</b> End device"):::proc
    DS3[("<b>DS3</b> Key and<br/>freshness state")]:::store
  end
  EE1 -->|"F3<br/>record"| DS2
  DS2 -->|"F8<br/>ledger read"| P3
  P3 -->|"F10<br/>package"| P4
  P3 <-->|"F11<br/>keys"| P4
  P4 -->|"F12 status<br/>F14 confirmation"| P3
  P4 <-->|"F13<br/>state"| DS3
  EE1 -->|"F2<br/>notification"| P1
  EE1 <-->|"F9 end-to-end<br/>channel"| P1
  P1 -->|"F4<br/>notification"| P3
  P1 <-->|"F9"| P4
  EE1 -->|"F1<br/>package"| DS1
  DS1 -->|"F5<br/>download"| P3
  DS1 -->|"F5"| P2
  EE2 -->|"F6<br/>key"| P2
  P2 -->|"F7<br/>package"| P4
  EE3["<b>EE3</b> Device owner or<br/>entitled recipient"]:::ent
  EE3 <-->|"F15<br/>key release"| EE2
  EE2 <-->|"F15<br/>key release"| P3
  P3 -->|"F12"| EE1
  P3 -->|"F14"| DS2
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef grey fill:#e5e7e9,stroke:#777777,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-dasharray:6 4
  class TB1,TB2,TB3,TB4 tb
```

[F9](#f9) is drawn through the broker, because the broker carries the messages of this channel without being able to read them. [F4](#f4) can also reach the end device directly, and [F7](#f7) passes through the edge relay where there is one. The update center of [S24](../../studies.md#s24), which decrypts the update and computes the re-encryption key of [F6](#f6), is not drawn: in that design, F6 comes from the update center and not from the key authority.

## Detail 1: announcement and download through third parties

Caption: *The flows from the release origin to the edge relay and the end device, through infrastructure that the device should trust at most for availability. [TL5](system-model.md#tl5) stands for an attacker who can reach any of the wide-area flows.*

```mermaid
flowchart LR
  EE1["<b>EE1</b> Release origin"]:::ent
  TL5["<b>TL5</b> Unauthenticated<br/>network party"]:::grey
  subgraph TB2["TB2: third parties"]
    P1("<b>P1</b> Message broker<br/><i>threats: T11, T12, T13, T16, T18<br/>by: M10 (through F9), M21</i>"):::proc
    DS1[("<b>DS1</b> Package store")]:::store
    P2("<b>P2</b> Re-encryption proxy<br/><i>threats: T11, T12<br/>by: M15</i>"):::proc
  end
  subgraph TB3["TB3: vehicle or site edge"]
    P3("<b>P3</b> Edge relay<br/><i>threats: T1, T12<br/>by: M7, M8, M18, M19, M20</i>"):::proc
  end
  P4("<b>P4</b> End device<br/><i>threats: T1, T12<br/>by: M14</i>"):::proc
  EE1 -->|"<b>F2</b> notification: version,<br/>reference hash, location<br/><i>threats: T1, T8, T10,<br/>T15, T16, T18<br/>by: M6, M9, M21</i>"| P1
  EE1 <-->|"<b>F9</b> end-to-end channel<br/><i>threats: T2, T4, T11<br/>by: M10, M12</i>"| P1
  EE1 -->|"<b>F1</b> package upload<br/><i>threats: T1, T2<br/>by: M5</i>"| DS1
  P1 -->|"<b>F4</b> notification forwarded<br/><i>threats: T1, T8, T15, T16, T18<br/>by: M6, M9, M11</i>"| P3
  P1 <-->|"<b>F9</b>"| P4
  DS1 -->|"<b>F5</b> download<br/><i>threats: T1, T2<br/>by: M18</i>"| P3
  DS1 -->|"<b>F5</b> download<br/><i>threats: T1, T2</i>"| P2
  P2 -->|"<b>F7</b> re-encrypted package<br/><i>threats: T1, T2<br/>by: M15</i>"| P4
  TL5 -.- P1
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef grey fill:#e5e7e9,stroke:#777777,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-dasharray:6 4
  class TB2,TB3 tb
```

## Detail 2: keys, entitlement and the ledger

Caption: *The flows that release keys to entitled recipients, announce updates on a public ledger and record deliveries.*

```mermaid
flowchart LR
  EE1["<b>EE1</b> Release origin"]:::ent
  EE3["<b>EE3</b> Device owner or<br/>entitled recipient"]:::ent
  EE2["<b>EE2</b> Key authority<br/><i>threats: T17<br/>by: M13, M16</i>"]:::ent
  subgraph TB2["TB2: third parties"]
    P2("<b>P2</b> Re-encryption proxy"):::proc
    DS2[("<b>DS2</b> Public ledger<br/><i>threats: T17, T19<br/>by: M13, M16, M22</i>")]:::store
  end
  subgraph TB3["TB3: vehicle or site edge"]
    P3("<b>P3</b> Edge relay"):::proc
  end
  P4("<b>P4</b> End device"):::proc
  EE1 -->|"<b>F3</b> signed update record<br/><i>threats: T19 / by: M22</i>"| DS2
  EE3 <-->|"<b>F15</b> key-release request,<br/>and key in return<br/><i>threats: T17 / by: M13, M16</i>"| EE2
  EE2 -->|"<b>F6</b> per-recipient<br/>re-encryption key"| P2
  EE2 <-->|"<b>F15</b> key-release request,<br/>and key in return"| P3
  DS2 -->|"<b>F8</b> ledger read: announcement<br/>and wrapped key<br/><i>by: M17, against T15 on F2 and F4</i>"| P3
  P4 -->|"<b>F14</b> installation confirmation<br/><i>threats: T19 / by: M22</i>"| P3
  P3 -->|"<b>F14</b> confirmation posted<br/><i>threats: T19 / by: M22</i>"| DS2
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef grey fill:#e5e7e9,stroke:#777777,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-dasharray:6 4
  class TB2,TB3 tb
```

## Detail 3: the last hop, from the edge relay to the device

Caption: *The in-vehicle bus or device-local link, where the update reaches the device that consumes it. [TL6](system-model.md#tl6) stands for any node with access to the bus or link.*

```mermaid
flowchart LR
  EE1["<b>EE1</b> Release origin"]:::ent
  subgraph TB3["TB3: vehicle or site edge"]
    P3("<b>P3</b> Edge relay<br/><i>threats: T1, T12<br/>by: M7, M8, M18, M19, M20</i>"):::proc
  end
  subgraph TB4["TB4: in-vehicle bus or device-local link"]
    P4("<b>P4</b> End device<br/><i>threats: T1, T12<br/>by: M14</i>"):::proc
    DS3[("<b>DS3</b> Device key and<br/>freshness state<br/><i>threats: T5, T14<br/>by: none</i>")]:::store
  end
  TL6["<b>TL6</b> Bus node<br/>or local peer"]:::grey
  P3 -->|"<b>F10</b> package<br/><i>threats: T3, T6, T7, T8, T9<br/>by: M2, M3, M4</i>"| P4
  P3 <-->|"<b>F11</b> key distribution<br/>and confirmation<br/><i>threats: T4, T5, T6, T7<br/>by: M1</i>"| P4
  P4 -->|"<b>F12</b> status and failure report<br/><i>threats: T18</i>"| P3
  P3 -->|"<b>F12</b> report<br/><i>threats: T18</i>"| EE1
  P4 <-->|"<b>F13</b> read and<br/>update state"| DS3
  TL6 -.- P4
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef grey fill:#e5e7e9,stroke:#777777,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-dasharray:6 4
  class TB3,TB4 tb
```

## Elements

Assets, trust levels and dependencies are defined in [system-model.md](system-model.md). The threats and mitigations are those drawn on the element; the [STRIDE table](threats.md#stride-per-element) lists every category for each element.

| ID | Type | Element | Assets | Trust level | Relies on | Threats | Mitigations | Studies |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="ee1"></a>EE1 | External entity | Release origin: produces the package, encrypts or signs it, and announces it. Outside this stage. | [AS01](system-model.md#as01), [AS02](system-model.md#as02) | [TL1](system-model.md#tl1) | [ED6](system-model.md#ed6) | | | all primary except [S42](../../studies.md#s42) |
| <a id="ee2"></a>EE2 | External entity | Key authority: issues partial keys or payload keys | [AS03](system-model.md#as03) | [TL2](system-model.md#tl2) | [ED1](system-model.md#ed1), [ED2](system-model.md#ed2), [ED6](system-model.md#ed6) | [T17](threats.md#t17) | [M13](mitigations.md#m13), [M16](mitigations.md#m16) | [S24](../../studies.md#s24), [S33](../../studies.md#s33), [S36](../../studies.md#s36) |
| <a id="ee3"></a>EE3 | External entity | Device owner or entitled recipient: requests the key and, in some designs, pays for it | [AS01](system-model.md#as01), [AS03](system-model.md#as03) | [TL8](system-model.md#tl8) | | | | [S33](../../studies.md#s33), [S36](../../studies.md#s36) |
| <a id="p1"></a>P1 | Process | Message broker: relays notifications and, in some designs, chunks of the payload | [AS02](system-model.md#as02), [AS08](system-model.md#as08), [AS09](system-model.md#as09) | [TL4](system-model.md#tl4) | [ED5](system-model.md#ed5), [ED8](system-model.md#ed8) | [T11](threats.md#t11), [T12](threats.md#t12), [T13](threats.md#t13), [T16](threats.md#t16), [T18](threats.md#t18) | [M10](mitigations.md#m10), [M21](mitigations.md#m21) | [S29](../../studies.md#s29), [S34](../../studies.md#s34), [S41](../../studies.md#s41) |
| <a id="p2"></a>P2 | Process | Re-encryption proxy: transforms the ciphertext for each recipient | [AS01](system-model.md#as01), [AS03](system-model.md#as03), [AS08](system-model.md#as08) | [TL4](system-model.md#tl4) | | [T11](threats.md#t11), [T12](threats.md#t12) | [M15](mitigations.md#m15) | [S24](../../studies.md#s24) |
| <a id="p3"></a>P3 | Process | Edge relay: vehicle gateway, site gateway, vehicle interface unit or owner relay. It forwards, and in some designs decrypts, verifies or distributes keys. | [AS01](system-model.md#as01), [AS03](system-model.md#as03), [AS10](system-model.md#as10) | [TL3](system-model.md#tl3) ([TL4](system-model.md#tl4) for the interface unit in [S01](../../studies.md#s01)) | [ED1](system-model.md#ed1) | [T1](threats.md#t1), [T12](threats.md#t12) | [M7](mitigations.md#m7), [M8](mitigations.md#m8), [M18](mitigations.md#m18), [M19](mitigations.md#m19), [M20](mitigations.md#m20) | [S01](../../studies.md#s01), [S29](../../studies.md#s29), [S34](../../studies.md#s34), [S36](../../studies.md#s36), [S42](../../studies.md#s42) |
| <a id="p4"></a>P4 | Process | End device: the final consuming node (target ECU or IoT device) | [AS01](system-model.md#as01), [AS04](system-model.md#as04) | [TL7](system-model.md#tl7) | [ED1](system-model.md#ed1) | [T1](threats.md#t1), [T12](threats.md#t12) | [M14](mitigations.md#m14) | all primary |
| <a id="ds1"></a>DS1 | Data store | Package store: content-addressed storage or file server | [AS01](system-model.md#as01) | [TL4](system-model.md#tl4) | [ED4](system-model.md#ed4) | | | [S24](../../studies.md#s24), [S29](../../studies.md#s29), [S34](../../studies.md#s34), [S36](../../studies.md#s36) |
| <a id="ds2"></a>DS2 | Data store | Public ledger: announcements, hashes, wrapped keys and installation confirmations (an audit record) | [AS02](system-model.md#as02), [AS03](system-model.md#as03) | [TL4](system-model.md#tl4) | [ED3](system-model.md#ed3) | [T17](threats.md#t17), [T19](threats.md#t19) | [M13](mitigations.md#m13), [M16](mitigations.md#m16), [M22](mitigations.md#m22) | [S24](../../studies.md#s24), [S36](../../studies.md#s36) |
| <a id="ds3"></a>DS3 | Data store, inside the end device | Device key and freshness state: sequence numbers, key segments, stored reference values | [AS05](system-model.md#as05), [AS06](system-model.md#as06) | [TL7](system-model.md#tl7) | [ED8](system-model.md#ed8) | [T5](threats.md#t5), [T14](threats.md#t14) | none | [S34](../../studies.md#s34), [S41](../../studies.md#s41), [S42](../../studies.md#s42) |

Two attacker positions are drawn as outside parties: [TL5](system-model.md#tl5) beside the wide-area flows and [TL6](system-model.md#tl6) beside the bus.

## Flows

"Enters at" and "leaves at" name the [entry points](system-model.md#entry-points) and [exit points](system-model.md#exit-points) on the flow. [EP1](system-model.md#ep1) covers [EP1.1](system-model.md#ep1-1) and [EP1.2](system-model.md#ep1-2), and [EP4](system-model.md#ep4) is the external interface of [P3](#p3), on the boundary [TB3](system-model.md#tb3).

| ID | From, to | What it carries | Assets | Enters at | Leaves at | Relies on | Threats | Mitigations |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="f1"></a>F1 | [EE1](#ee1) to [DS1](#ds1) | Package upload (encrypted, or plain) | [AS01](system-model.md#as01) | [EP2](system-model.md#ep2) | | | [T1](threats.md#t1), [T2](threats.md#t2) | [M5](mitigations.md#m5) |
| <a id="f2"></a>F2 | [EE1](#ee1) to [P1](#p1) | Update notification: version, reference hash or root, location | [AS02](system-model.md#as02) | [EP1.1](system-model.md#ep1-1) | [XP2](system-model.md#xp2) | | [T1](threats.md#t1), [T8](threats.md#t8), [T10](threats.md#t10), [T15](threats.md#t15), [T16](threats.md#t16), [T18](threats.md#t18) | [M6](mitigations.md#m6), [M9](mitigations.md#m9), [M21](mitigations.md#m21) |
| <a id="f3"></a>F3 | [EE1](#ee1) to [DS2](#ds2) | Signed update record: identifier, hash, wrapped key | [AS02](system-model.md#as02), [AS03](system-model.md#as03) | [EP3](system-model.md#ep3) | [XP4](system-model.md#xp4) | | [T19](threats.md#t19) | [M22](mitigations.md#m22) |
| <a id="f4"></a>F4 | [P1](#p1) to [P3](#p3), or directly to [P4](#p4) | Notification forwarded on the topic of the recipient | [AS02](system-model.md#as02) | [EP1.2](system-model.md#ep1-2) | [XP2](system-model.md#xp2) | | [T1](threats.md#t1), [T8](threats.md#t8), [T15](threats.md#t15), [T16](threats.md#t16), [T18](threats.md#t18) | [M6](mitigations.md#m6), [M9](mitigations.md#m9), [M11](mitigations.md#m11) |
| <a id="f5"></a>F5 | [DS1](#ds1) to [P3](#p3), and DS1 to [P2](#p2) | Package download | [AS01](system-model.md#as01) | [EP2](system-model.md#ep2) | | | [T1](threats.md#t1), [T2](threats.md#t2) | [M18](mitigations.md#m18) (up to [P3](#p3)) |
| <a id="f6"></a>F6 | [EE2](#ee2) to [P2](#p2) | Re-encryption key for each recipient | [AS03](system-model.md#as03) | [EP6](system-model.md#ep6) | | [ED7](system-model.md#ed7) | | |
| <a id="f7"></a>F7 | [P2](#p2) to [P4](#p4), through [P3](#p3) where present | Re-encrypted package | [AS01](system-model.md#as01) | | | | [T1](threats.md#t1), [T2](threats.md#t2) | [M15](mitigations.md#m15) |
| <a id="f8"></a>F8 | [DS2](#ds2) to [P3](#p3) | Ledger read: announcement and wrapped key | [AS02](system-model.md#as02), [AS03](system-model.md#as03) | [EP3](system-model.md#ep3) | [XP4](system-model.md#xp4) | | | [M17](mitigations.md#m17) (against [T15](threats.md#t15), as another path for the announcement) |
| <a id="f9"></a>F9 | [EE1](#ee1) and [P4](#p4), both ways, through [P1](#p1) | End-to-end channel: exchange of certificates, key agreement, encrypted chunks | [AS01](system-model.md#as01), [AS03](system-model.md#as03), [AS04](system-model.md#as04) | [EP6](system-model.md#ep6) | | | [T2](threats.md#t2), [T4](threats.md#t4), [T11](threats.md#t11) | [M10](mitigations.md#m10), [M12](mitigations.md#m12) |
| <a id="f10"></a>F10 | [P3](#p3) to [P4](#p4) | Package over the in-vehicle bus or device-local link | [AS01](system-model.md#as01) | [EP5](system-model.md#ep5) | [XP1](system-model.md#xp1), [XP5](system-model.md#xp5) | [ED7](system-model.md#ed7), [ED9](system-model.md#ed9) | [T3](threats.md#t3), [T6](threats.md#t6), [T7](threats.md#t7), [T8](threats.md#t8), [T9](threats.md#t9) | [M2](mitigations.md#m2), [M3](mitigations.md#m3), [M4](mitigations.md#m4) |
| <a id="f11"></a>F11 | [P3](#p3) and [P4](#p4), both ways | Key distribution and receiver confirmation | [AS03](system-model.md#as03), [AS05](system-model.md#as05) | [EP5](system-model.md#ep5), [EP6](system-model.md#ep6) | [XP5](system-model.md#xp5) | [ED9](system-model.md#ed9) | [T4](threats.md#t4), [T5](threats.md#t5), [T6](threats.md#t6), [T7](threats.md#t7) | [M1](mitigations.md#m1) |
| <a id="f12"></a>F12 | [P4](#p4) to [P3](#p3) to [EE1](#ee1) | Status and verification-failure report (supports [A3-R10](requirements.md#a3-r10)) | [AS02](system-model.md#as02) | | [XP3](system-model.md#xp3) | | [T18](threats.md#t18) | |
| <a id="f13"></a>F13 | [P4](#p4) and [DS3](#ds3), both ways | Read and update freshness and key state | [AS05](system-model.md#as05), [AS06](system-model.md#as06) | | | | | |
| <a id="f14"></a>F14 | [P4](#p4) to [P3](#p3) to [DS2](#ds2) | Installation confirmation posted for audit | [AS02](system-model.md#as02) | [EP3](system-model.md#ep3) | [XP4](system-model.md#xp4) | | [T19](threats.md#t19) | [M22](mitigations.md#m22) |
| <a id="f15"></a>F15 | [EE3](#ee3) or [P3](#p3), and [EE2](#ee2), both ways | Key-release request (eligibility token or payment) and the key released in return, relayed through the cloud | [AS03](system-model.md#as03) | [EP7](system-model.md#ep7) | | | [T17](threats.md#t17) | [M13](mitigations.md#m13), [M16](mitigations.md#m16) |

## Exposure map

Who can read or modify the package at each hop, and where the final check runs, for each of the eight primary designs. In three of them ([S29](../../studies.md#s29), [S34](../../studies.md#s34), [S36](../../studies.md#s36)), the deciding check runs on a relay, not on the device.

This map is an image, because Mermaid has no heat maps. The table below it holds the same data.

![Grid with one row for each primary study and one column for each hop, from the release origin to the end device. Red cells mark plaintext at a third party: S34 at the third-party storage, the edge relay and the local link, S24 at the third-party relay, and S29 at the edge relay and the local link. Amber cells mark a third party that holds or can obtain the key: S33, S36 and S42. Thick borders mark the final check: at the edge relay for S34, S29 and S36, and at the end device for S41, S01 and S24.](images/A3-D2.svg)

Caption: *Exposure of the update package for each hop in the primary designs. Red: plaintext at a third party. Amber: a third party holds or can obtain the key. Green: ciphertext only. Gray: the hop is absent, or its exposure is not described. White: plaintext at the origin or at the end device, where it belongs. A thick border marks where the final integrity or authenticity check runs. [T11](threats.md#t11) is marked over the third-party relays, and [T12](threats.md#t12) over the third-party and edge relays.*

In the table, **bold** marks the cell in which the final check runs. The first hop, the release origin (H1), holds plaintext in every design and is left out.

| Trust pattern | Study | H2: wide-area link | H3: third-party relay or storage | H4: edge relay | H5: in-vehicle bus or device-local link | H6: end device | Markers |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Hop-by-hop transport only | [S34](../../studies.md#s34) | Ciphertext (TLS per hop) | Plaintext at the file server; the broker carries metadata only, which it can read | **Plaintext; check: hash, unsigned** | Plaintext; the check of the connection is undefined | Check: none | [T1](threats.md#t1); [M7](mitigations.md#m7), [M8](mitigations.md#m8) |
| End to end through untrusted relays | [S41](../../studies.md#s41) | Ciphertext | Ciphertext at the broker | Not described | Not described | **Plaintext at the end device; check: signature** | [M14](mitigations.md#m14) |
| End to end through untrusted relays | [S01](../../studies.md#s01) | Ciphertext | Ciphertext at the cloud | Ciphertext at the interface unit, which adds a checksum | Ciphertext on the bus | **Decrypts; check: not specified** | none |
| Trusted relay verifies or re-keys | [S24](../../studies.md#s24) | Ciphertext | Plaintext at the update center; ciphertext in storage; the proxy holds the re-encryption key but cannot decrypt | Not described | Not described | **Check: signature** | [M14](mitigations.md#m14) |
| Trusted relay verifies or re-keys | [S29](../../studies.md#s29) | Ciphertext (VPN and encryption) | Ciphertext in storage | **Plaintext at the gateway; check: hash and manifest fields** | First link TLS; second link plaintext, with CRC only | Check: hash of unstated source | [T1](threats.md#t1); [M18](mitigations.md#m18), [M19](mitigations.md#m19), [M20](mitigations.md#m20) |
| Trusted relay verifies or re-keys | [S33](../../studies.md#s33) | Ciphertext | Key obtainable: it passes through the cloud (see [M13](mitigations.md#m13)) | Not described | Not described | Check: none | none |
| Trusted relay verifies or re-keys | [S36](../../studies.md#s36) | Ciphertext | Ciphertext in storage; the ledger holds the signed record, checked by the smart contract | **Key held by the owner relay, under one description of the paper; check: hash and version** | Not described: assumed to be a secure network | Decrypts; check: none in the message flow (Proof 3 says that the device verifies the signature) | [T1](threats.md#t1); [M19](mitigations.md#m19), [M20](mitigations.md#m20) |
| Trusted relay verifies or re-keys | [S42](../../studies.md#s42) | Not described | Not described | Gateway ECU, the sender | Key held by every ECU on the bus; sequence check only | Check: none for the image | none |

[T1](threats.md#t1) is marked on the rows whose final check runs before the end device, because the reference value then comes from a relay. [S01](../../studies.md#s01), [S33](../../studies.md#s33) and [S42](../../studies.md#s42) have no mitigation marker, since none of them describes a check of the image that this model credits. S33 stands in the last group although its cloud only forwards the package and the key and checks nothing; the study itself claims protection from end to end.
