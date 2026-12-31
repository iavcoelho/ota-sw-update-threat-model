# Data-flow diagrams

This file shows where an update image and its reference value travel between release and the device, who holds which asset, and where trust changes hands. One level-1 data-flow diagram is drawn as an overview (1a) and four detail views (1b to 1e). Together they show every external dependency, trust level, entry point, exit point and trust boundary of the [system model](system-model.md), and only elements that a primary study grounds. [Back to the stage overview](README.md).

**Abbreviations.** TPM: Trusted Platform Module, a security chip. CA: certificate authority. PKI: public key infrastructure. OTA: over-the-air. Assets (AS), trust boundaries (TB), trust levels (TL), entry points (EP), exit points (XP) and external dependencies (ED) are defined in [system-model.md](system-model.md), threats (T) in [threats.md](threats.md) and mitigations (M) in [mitigations.md](mitigations.md).

## Legend

| Drawing | Meaning |
| --- | --- |
| Blue rectangle | External entity (E) |
| White box | Process (P) |
| Yellow cylinder | Data store (DS) |
| Gray box, dashed border | External dependency (ED), linked by a dotted line to the element it supports |
| Arrow | Data flow (F). Two heads: the data goes both ways |
| Dashed red frame | Trust boundary (TB) |

In the detail views, **bold** threats are followed by the mitigations drawn at that place. "None" means that no primary study proposes a mitigation. A threat with nothing beside it is answered at another place, listed under [Where each threat and mitigation is drawn](#where-each-threat-and-mitigation-is-drawn). "Detects" marks a mitigation that does not stop the threat by itself. [TL0](system-model.md#tl0) on a flow marks a link that an unauthenticated party can reach.

Each threat is drawn only at its main place. The complete placement is the [STRIDE table](threats.md#stride-for-every-element).

## 1a. Overview

```mermaid
flowchart TB
  subgraph TB1["TB1 Publisher"]
    E1["<b>E1</b> Publisher"]
  end
  subgraph TB2["TB2 Backend operator"]
    DS3[("<b>DS3</b> Key store")]
    P1("<b>P1</b> Publication<br/>service")
    DS6[("<b>DS6</b> Fleet<br/>inventory")]
    P3("<b>P3</b> Notification and<br/>freshness service")
    DS1[("<b>DS1</b> Image<br/>repository")]
    DS4[("<b>DS4</b> Distributor<br/>register")]
  end
  P2("<b>P2</b> Release<br/>approval")
  subgraph TB3["TB3 Ledger"]
    DS5[("<b>DS5</b> Ledger")]
  end
  subgraph TB4["TB4 Distribution"]
    DS2[("<b>DS2</b> Decentralized<br/>storage")]
    P4("<b>P4</b> Distribution<br/>nodes")
  end
  subgraph TB5["TB5 Intermediary"]
    P5("<b>P5</b> Ledger access<br/>intermediary")
  end
  subgraph TB6["TB6 Local site"]
    P6("<b>P6</b> Build and<br/>redistribution gateway")
  end
  subgraph TB7["TB7 Device"]
    E2["<b>E2</b> Device"]
  end
  E1 -->|"F1"| P1
  DS3 -->|"F5"| P1
  P1 -->|"F3"| P2
  P2 -->|"F4"| DS5
  P1 -->|"F4"| DS5
  P1 <-->|"F14"| DS6
  DS6 <-->|"F14"| P3
  P1 -->|"F2"| DS1
  P1 -->|"F2"| DS2
  P1 <-->|"F6"| DS4
  DS4 <-->|"F6"| P4
  DS1 -->|"F7"| P4
  DS2 -->|"F7"| P4
  DS5 <-->|"F11"| P5
  P5 <-->|"F11"| E2
  P3 <-->|"F10"| E2
  P4 -->|"F8"| E2
  DS1 -->|"F9"| E2
  DS2 -->|"F9"| E2
  DS1 -->|"F13"| P6
  P6 -->|"F13"| E2
  subgraph TB8["TB8 Identity authority"]
    P7("<b>P7</b> Identity authority<br/>F12 to E1, P1, P2, P4, E2")
  end
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class E1,E2 ent
  class P1,P2,P3,P4,P5,P6,P7 proc
  class DS1,DS2,DS3,DS4,DS5,DS6 store
  class TB1,TB2,TB3,TB4,TB5,TB6,TB7,TB8 tb
```

*The backend, repository and distribution stage at a glance. [TB3](system-model.md#tb3) may share an operator with [TB2](system-model.md#tb2) ([S22](../../studies.md#s22), [S30](../../studies.md#s30)). [P2](#p2) lies inside [TB2](system-model.md#tb2) where the backend operator runs the approval. [P7](#p7) sends credentials to five elements, drawn in 1e.*

## 1b. Detail: upload, approval and recording

```mermaid
flowchart TB
  subgraph TB1["TB1 Publisher"]
    E1["<b>E1</b> Publisher<br/>TL1<br/><b>T16</b> · M8, M16"]
  end
  subgraph TB2["TB2 Backend operator"]
    DS3[("<b>DS3</b> Key store (AS01)<br/>TL2, TL3<br/><b>T1</b> · M1")]
    P1("<b>P1</b> Publication service<br/>(AS01) · TL2<br/><b>T1</b> · M1<br/><b>T2</b> · none<br/><b>T6</b> · M17<br/><b>T13</b>")
    DS6[("<b>DS6</b> Fleet inventory<br/>(AS10)")]
    DS1[("<b>DS1</b> Image repository (AS02)<br/><b>T3, T13</b><br/><b>T14</b> · M11")]
  end
  ED3["<b>ED3</b> Trusted time"]
  P2("<b>P2</b> Release approval<br/>(AS01) · TL3<br/><b>T2</b> · none")
  subgraph TB4["TB4 Distribution (TL5)"]
    DS2[("<b>DS2</b> Decentralized storage<br/>(AS02) · ED2<br/><b>T3</b><br/><b>T14</b> · M11<br/>M8 answers T16")]
  end
  subgraph TB3["TB3 Ledger (TL4, ED1)"]
    DS5[("<b>DS5</b> Ledger (AS03)<br/><b>T2</b> · none<br/><b>T4, T9</b> · M5<br/><b>T18</b> · M15 detects<br/><b>T19</b> · M18, M19<br/>M9 answers T11")]
  end
  E1 -->|"<b>F1</b> image and<br/>signed metadata<br/>EP1, EP1.1, EP1.2<br/>TL0 · ED5<br/><b>T4</b> · M3, M16<br/><b>T5</b> · M13"| P1
  DS3 -->|"<b>F5</b> signing<br/>operation"| P1
  ED3 -.- P1
  P1 <-->|"<b>F14</b> record<br/>manifests<br/>and bundles"| DS6
  P1 -->|"<b>F2</b> store image<br/>XP1"| DS1
  P1 -->|"<b>F2</b> store image<br/>or encrypted chunks<br/>XP1"| DS2
  P1 -->|"<b>F3</b> release<br/>candidate<br/>EP10"| P2
  P1 -->|"<b>F4</b> write record<br/>EP2 · XP3"| DS5
  P2 -->|"<b>F4</b> write record<br/>EP2 · XP3"| DS5
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef dep fill:#f2f3f4,stroke:#666666,stroke-dasharray:4 3,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class E1 ent
  class P1,P2 proc
  class DS1,DS2,DS3,DS5,DS6 store
  class ED3 dep
  class TB1,TB2,TB3,TB4 tb
```

*From the publisher to the repository and the ledger. [TB2](system-model.md#tb2) belongs to [TL2](system-model.md#tl2) and runs on [ED6](system-model.md#ed6). [T2](threats.md#t2) is the compromise of several of the marked elements at once, for example [P1](#p1) together with [DS5](#ds5) or [P2](#p2). [M8](mitigations.md#m8) (on [DS2](#ds2)) and [M16](mitigations.md#m16) answer [T16](threats.md#t16), and [M9](mitigations.md#m9) at the ledger answers [T11](threats.md#t11), which is drawn in 1c and 1d. [DS6](#ds6) has no threat, because no primary study grounds one.*

## 1c. Detail: distribution and delivery

```mermaid
flowchart TB
  subgraph TB2["TB2 Backend operator"]
    P1("<b>P1</b> Publication service<br/>TL2")
    DS4[("<b>DS4</b> Distributor register<br/>(AS04)<br/>M2 answers T8")]
    DS1[("<b>DS1</b> Image repository<br/>(AS02)<br/>TL5, TL7 read")]
  end
  subgraph TB4["TB4 Distribution (TL5)"]
    DS2[("<b>DS2</b> Decentralized storage<br/>(AS02) · TL0 reads · ED2")]
    P4("<b>P4</b> Distribution nodes (AS05)<br/><b>T6</b> · M6 detects<br/><b>T7</b> · M6 detects, M7<br/><b>T11</b><br/><b>T18</b> · M14 detects")
  end
  subgraph TB6["TB6 Local site"]
    P6("<b>P6</b> Build and redistribution<br/>gateway (AS06) · TL9<br/><b>T17</b> · M12 in part")
    ED7["<b>ED7</b> Hardware key<br/>protection (TPM)"]
  end
  subgraph TB7["TB7 Device"]
    E2["<b>E2</b> Device<br/>TL7"]
  end
  P1 <-->|"<b>F6</b> issue, revoke<br/>EP8"| DS4
  DS4 <-->|"<b>F6</b> request,<br/>grant · EP8"| P4
  DS1 -->|"<b>F7</b> fetch<br/>EP3 · XP1<br/><b>T8</b> · M2"| P4
  DS2 -->|"<b>F7</b><br/>as from DS1"| P4
  DS1 -->|"<b>F13</b> source or<br/>commit trigger<br/>EP7"| P6
  ED7 -.- P6
  P4 -->|"<b>F8</b> deliver image<br/>EP4 · XP2 · TL0 · ED5<br/><b>T3, T6</b> · M4"| E2
  DS1 -->|"<b>F9</b> direct fetch<br/>EP4 · XP2 · TL0 · ED5<br/><b>T13</b> · M7"| E2
  DS2 -->|"<b>F9</b> direct fetch<br/>EP4 · XP2 · TL0 · ED5<br/><b>T13</b> · M7"| E2
  P6 -->|"<b>F13</b> built image<br/>XP6"| E2
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef dep fill:#f2f3f4,stroke:#666666,stroke-dasharray:4 3,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class E2 ent
  class P1,P4,P6 proc
  class DS1,DS2,DS4 store
  class ED7 dep
  class TB2,TB4,TB6,TB7 tb
```

*How an image reaches the device. [T8](threats.md#t8) is a false distributor in the place of [P4](#p4), and [M2](mitigations.md#m2) answers it at the register ([DS4](#ds4)) and the admission flow ([F6](#f6)). [M4](mitigations.md#m4) is the check of the image against the backend's reference, made by the device. Threats and mitigations at rest in [DS1](#ds1) and [DS2](#ds2) are drawn in 1b. [M12](mitigations.md#m12) protects only a captured gateway, not a running one.*

## 1d. Detail: how the device learns about and checks an update

```mermaid
flowchart LR
  subgraph TB2["TB2 Backend operator"]
    DS6[("<b>DS6</b> Fleet<br/>inventory<br/>(AS10)")]
    P3("<b>P3</b> Notification and<br/>freshness service<br/>(AS07) · TL2")
  end
  ED3["<b>ED3</b> Trusted time"]
  subgraph TB3["TB3 Ledger (TL4)"]
    DS5[("<b>DS5</b> Ledger<br/>(AS03) · ED1<br/>TL0, TL6, TL7 read")]
  end
  subgraph TB5["TB5 Intermediary"]
    P5("<b>P5</b> Ledger access<br/>intermediary<br/>(AS08) · TL6<br/><b>T10</b> · none")
  end
  subgraph TB7["TB7 Device"]
    E2["<b>E2</b> Device<br/>TL7"]
  end
  DS6 <-->|"<b>F14</b> look up<br/>pending bundles"| P3
  ED3 -.- P3
  P3 <-->|"<b>F10</b> status query in,<br/>signed notification<br/>or status reply out<br/>EP5 · XP4 · TL0 · ED5<br/><b>T11</b> · M9<br/><b>T12</b> · M10 detects"| E2
  DS5 <-->|"<b>F11</b> reference query<br/>and answer"| P5
  P5 <-->|"<b>F11</b> reference query<br/>and answer<br/>EP6 · XP3 · TL0 · ED5<br/><b>T10</b> · none"| E2
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef dep fill:#f2f3f4,stroke:#666666,stroke-dasharray:4 3,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class E2 ent
  class P3,P5 proc
  class DS5,DS6 store
  class ED3 dep
  class TB2,TB3,TB5,TB7 tb
```

*The two answers a device relies on: what is current ([F10](#f10)) and what the reference value is ([F11](#f11)). [T10](threats.md#t10) has no mitigation in the primary studies. [M9](mitigations.md#m9) is drawn here because a version rule also rejects an old version that is announced as new.*

## 1e. Detail: identities

```mermaid
flowchart LR
  ED4["<b>ED4</b> Identity and<br/>certificate infrastructure"]
  subgraph TB8["TB8 Identity authority"]
    P7("<b>P7</b> Identity authority<br/>(AS09) · TL8<br/><b>T15</b> · none")
  end
  E1["<b>E1</b> Publisher (TB1)"]
  P1("<b>P1</b> Publication service (TB2)")
  P2("<b>P2</b> Release approval")
  P4("<b>P4</b> Distribution nodes (TB4)")
  E2["<b>E2</b> Device (TB7)"]
  ED4 -.- P7
  P7 -->|"<b>F12</b> identity credentials, revocation<br/>EP9 · XP5"| E1
  P7 -->|"<b>F12</b>"| P1
  P7 -->|"<b>F12</b>"| P2
  P7 -->|"<b>F12</b>"| P4
  P7 -->|"<b>F12</b>"| E2
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef dep fill:#f2f3f4,stroke:#666666,stroke-dasharray:4 3,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class E1,E2 ent
  class P1,P2,P4,P7 proc
  class ED4 dep
  class TB8 tb
```

*The identity authority issues the identities that every other party is checked against. [T15](threats.md#t15) has no mitigation in the primary studies.*

## Elements

| ID | Element | Type | Assets held | Trust levels | Trust boundary | External dependency | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="e1"></a>E1 | Publisher (manufacturer, vendor or delegated creator) | External entity |  | [TL1](system-model.md#tl1) | [TB1](system-model.md#tb1) |  | [S02](../../studies.md#s02), [S11](../../studies.md#s11), [S22](../../studies.md#s22), [S23](../../studies.md#s23), [S30](../../studies.md#s30), [S35](../../studies.md#s35), [S40](../../studies.md#s40) |
| <a id="e2"></a>E2 | Device (vehicle primary unit or IoT device): receives updates; outside this stage | External entity |  | [TL7](system-model.md#tl7) | [TB7](system-model.md#tb7) |  | all primary studies |
| <a id="p1"></a>P1 | Backend publication service: accepts uploads, checks them, signs or endorses releases, writes reference records | Process | [AS01](system-model.md#as01) (in use) | [TL2](system-model.md#tl2) | [TB2](system-model.md#tb2) | [ED3](system-model.md#ed3), [ED6](system-model.md#ed6) | [S07](../../studies.md#s07), [S20](../../studies.md#s20), [S22](../../studies.md#s22), [S30](../../studies.md#s30), [S35](../../studies.md#s35), [S40](../../studies.md#s40) |
| <a id="p2"></a>P2 | Release approval: a validator pool or a single release-endorsing node | Process | [AS01](system-model.md#as01) (endorsement key) | [TL3](system-model.md#tl3) | [TB2](system-model.md#tb2) where the backend operator runs it |  | [S11](../../studies.md#s11), [S30](../../studies.md#s30) |
| <a id="p3"></a>P3 | Notification and freshness service: announces releases and answers status queries | Process | [AS07](system-model.md#as07) | [TL2](system-model.md#tl2) | [TB2](system-model.md#tb2) | [ED3](system-model.md#ed3), [ED6](system-model.md#ed6) | [S07](../../studies.md#s07), [S20](../../studies.md#s20), [S30](../../studies.md#s30), [S35](../../studies.md#s35) |
| <a id="p4"></a>P4 | Distribution nodes: edge caches, peers, brokers that re-host the image | Process (several) | [AS05](system-model.md#as05) | [TL5](system-model.md#tl5) | [TB4](system-model.md#tb4) |  | [S11](../../studies.md#s11), [S20](../../studies.md#s20), [S23](../../studies.md#s23), [S35](../../studies.md#s35) |
| <a id="p5"></a>P5 | Ledger access intermediary for constrained devices: header source, query gateway or REST endpoint | Process | [AS08](system-model.md#as08) | [TL6](system-model.md#tl6) | [TB5](system-model.md#tb5) |  | [S11](../../studies.md#s11), [S20](../../studies.md#s20), [S22](../../studies.md#s22), [S23](../../studies.md#s23) |
| <a id="p6"></a>P6 | Build and redistribution gateway at the device site | Process | [AS06](system-model.md#as06) | [TL9](system-model.md#tl9) | [TB6](system-model.md#tb6) | [ED7](system-model.md#ed7) | [S06](../../studies.md#s06) |
| <a id="p7"></a>P7 | Identity authority: key generation center, CA or PKI | Process | [AS09](system-model.md#as09) | [TL8](system-model.md#tl8) | [TB8](system-model.md#tb8) | [ED4](system-model.md#ed4) | [S30](../../studies.md#s30), [S40](../../studies.md#s40) |
| <a id="ds1"></a>DS1 | Backend image repository (OTA server, file server, vendor server) | Data store | [AS02](system-model.md#as02) | [TL2](system-model.md#tl2) ([TL5](system-model.md#tl5), [TL7](system-model.md#tl7) read) | [TB2](system-model.md#tb2) | [ED6](system-model.md#ed6) | [S07](../../studies.md#s07), [S22](../../studies.md#s22), [S23](../../studies.md#s23), [S35](../../studies.md#s35), [S40](../../studies.md#s40) |
| <a id="ds2"></a>DS2 | Decentralized, content-addressed storage that the publisher does not control | Data store | [AS02](system-model.md#as02) | [TL5](system-model.md#tl5) ([TL0](system-model.md#tl0) read) | [TB4](system-model.md#tb4) | [ED2](system-model.md#ed2) | [S02](../../studies.md#s02), [S11](../../studies.md#s11), [S30](../../studies.md#s30) |
| <a id="ds3"></a>DS3 | Backend key store (role keys, server signing key, membership-server key) | Data store | [AS01](system-model.md#as01) | [TL2](system-model.md#tl2), [TL3](system-model.md#tl3) | [TB2](system-model.md#tb2) | [ED6](system-model.md#ed6) | [S35](../../studies.md#s35), [S40](../../studies.md#s40), [S20](../../studies.md#s20) |
| <a id="ds4"></a>DS4 | Distributor authorization register (OEM-signed distributor keys, membership of the vendor-run server, broker registrations) | Data store | [AS04](system-model.md#as04) | [TL2](system-model.md#tl2) | [TB2](system-model.md#tb2) | [ED6](system-model.md#ed6) | [S35](../../studies.md#s35), [S20](../../studies.md#s20), [S23](../../studies.md#s23) |
| <a id="ds5"></a>DS5 | Ledger: reference digest or root, version, verdicts, key revocation list | Data store | [AS03](system-model.md#as03) | [TL4](system-model.md#tl4) ([TL0](system-model.md#tl0), [TL6](system-model.md#tl6), [TL7](system-model.md#tl7) read) | [TB3](system-model.md#tb3) | [ED1](system-model.md#ed1) | [S02](../../studies.md#s02), [S11](../../studies.md#s11), [S20](../../studies.md#s20), [S22](../../studies.md#s22), [S23](../../studies.md#s23), [S30](../../studies.md#s30) |
| <a id="ds6"></a>DS6 | Backend fleet inventory: vehicle and model identifiers with the signed manifests of the software for each component | Data store | [AS10](system-model.md#as10) | [TL2](system-model.md#tl2) | [TB2](system-model.md#tb2) | [ED6](system-model.md#ed6) | [S35](../../studies.md#s35) |

## Data flows

| ID | From and to | What flows | Entry and exit points | Trust boundaries crossed | External dependency | Drawn in |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="f1"></a>F1 | [E1](#e1) to [P1](#p1) | Image + signed metadata (upload) | [EP1](system-model.md#ep1), [EP1.1](system-model.md#ep1-1), [EP1.2](system-model.md#ep1-2) | [TB1](system-model.md#tb1), [TB2](system-model.md#tb2) | [ED5](system-model.md#ed5) | 1b |
| <a id="f2"></a>F2 | [P1](#p1) to [DS1](#ds1) / [DS2](#ds2) | Store image (or encrypted chunks) | [XP1](system-model.md#xp1) | [TB2](system-model.md#tb2), [TB4](system-model.md#tb4) |  | 1b |
| <a id="f3"></a>F3 | [P1](#p1) to [P2](#p2) | Release candidate for approval | [EP10](system-model.md#ep10) | [TB2](system-model.md#tb2) |  | 1b |
| <a id="f4"></a>F4 | [P2](#p2) / [P1](#p1) to [DS5](#ds5) | Write reference record (digest or root, version, verdicts) | [EP2](system-model.md#ep2), [XP3](system-model.md#xp3) | [TB2](system-model.md#tb2), [TB3](system-model.md#tb3) |  | 1b |
| <a id="f5"></a>F5 | [DS3](#ds3) to [P1](#p1) | Signing operation (key use) |  | none |  | 1b |
| <a id="f6"></a>F6 | [P4](#p4) / [P1](#p1) and [DS4](#ds4) | Admission request in; issue or revoke distributor authorization out | [EP8](system-model.md#ep8) | [TB2](system-model.md#tb2), [TB4](system-model.md#tb4) |  | 1c |
| <a id="f7"></a>F7 | [DS1](#ds1) / [DS2](#ds2) to [P4](#p4) | Fetch image (authorized distributor) | [EP3](system-model.md#ep3), [XP1](system-model.md#xp1) | [TB2](system-model.md#tb2), [TB4](system-model.md#tb4) |  | 1c |
| <a id="f8"></a>F8 | [P4](#p4) to [E2](#e2) | Deliver image | [EP4](system-model.md#ep4), [XP2](system-model.md#xp2) | [TB4](system-model.md#tb4), [TB7](system-model.md#tb7) | [ED5](system-model.md#ed5) | 1c |
| <a id="f9"></a>F9 | [DS1](#ds1) / [DS2](#ds2) to [E2](#e2) | Direct or origin fetch (fallback path) | [EP4](system-model.md#ep4), [XP2](system-model.md#xp2) | [TB2](system-model.md#tb2), [TB4](system-model.md#tb4), [TB7](system-model.md#tb7) | [ED5](system-model.md#ed5) | 1c |
| <a id="f10"></a>F10 | [P3](#p3) and [E2](#e2) | Status query in; signed notification or status reply out (version, timestamp) | [EP5](system-model.md#ep5), [XP4](system-model.md#xp4) | [TB2](system-model.md#tb2), [TB7](system-model.md#tb7) | [ED5](system-model.md#ed5) | 1d |
| <a id="f11"></a>F11 | [E2](#e2) to [P5](#p5) to [DS5](#ds5) and back | Reference query and answer | [EP6](system-model.md#ep6), [XP3](system-model.md#xp3) | [TB3](system-model.md#tb3), [TB5](system-model.md#tb5), [TB7](system-model.md#tb7) | [ED5](system-model.md#ed5) | 1d |
| <a id="f12"></a>F12 | [P7](#p7) to [E1](#e1), [P1](#p1), [P2](#p2), [P4](#p4), [E2](#e2) | Identity credentials, revocation | [EP9](system-model.md#ep9), [XP5](system-model.md#xp5) | [TB1](system-model.md#tb1), [TB2](system-model.md#tb2), [TB4](system-model.md#tb4), [TB7](system-model.md#tb7), [TB8](system-model.md#tb8) |  | 1e |
| <a id="f13"></a>F13 | [DS1](#ds1) to [P6](#p6) to [E2](#e2) (local) | Source or commit trigger in; built image out to attached devices | [EP7](system-model.md#ep7), [XP6](system-model.md#xp6) | [TB2](system-model.md#tb2), [TB6](system-model.md#tb6) |  | 1c |
| <a id="f14"></a>F14 | [P1](#p1) / [P3](#p3) and [DS6](#ds6) | Record validated manifests and bundles; look up pending bundles for a reporting device |  | none |  | 1b, 1d |

[F6](#f6), [F7](#f7), [F9](#f9) and [F12](#f12) have several ends, so not every arrow of these flows crosses every boundary listed. [TL0](system-model.md#tl0), the unauthenticated network party, can reach [F1](#f1) and [F8](#f8) to [F11](#f11), and the public side of the ledger. Devices attached to the site gateway are counted inside [TB6](system-model.md#tb6), so [F13](#f13) is not listed as crossing [TB7](system-model.md#tb7).

## Where each threat and mitigation is drawn

| Place | Threats | Mitigations |
| --- | --- | --- |
| [P1](#p1) and [DS3](#ds3) | [T1](threats.md#t1); [T13](threats.md#t13) on [P1](#p1) only | [M1](mitigations.md#m1) |
| [P1](#p1) together with [DS5](#ds5) or [P2](#p2) | [T2](threats.md#t2) | none |
| [F1](#f1), where it crosses [TB1](system-model.md#tb1) | [T4](threats.md#t4), [T5](threats.md#t5) | [M3](mitigations.md#m3) ([T4](threats.md#t4)), [M13](mitigations.md#m13) ([T5](threats.md#t5)), [M16](mitigations.md#m16) (delegated publishers) |
| [P1](#p1), where the bundle is assembled | [T6](threats.md#t6) | [M17](mitigations.md#m17) |
| [F4](#f4) and [DS5](#ds5) | [T4](threats.md#t4), [T9](threats.md#t9), [T18](threats.md#t18), [T19](threats.md#t19) | [M5](mitigations.md#m5), [M9](mitigations.md#m9), [M15](mitigations.md#m15), [M18](mitigations.md#m18), [M19](mitigations.md#m19) |
| [DS1](#ds1) | [T3](threats.md#t3), [T13](threats.md#t13), [T14](threats.md#t14) | [M11](mitigations.md#m11) |
| [DS2](#ds2) | [T3](threats.md#t3), [T14](threats.md#t14) | [M8](mitigations.md#m8), [M11](mitigations.md#m11) |
| [P4](#p4) and [F8](#f8) | [T6](threats.md#t6), [T7](threats.md#t7), [T11](threats.md#t11), [T18](threats.md#t18) | [M6](mitigations.md#m6), [M7](mitigations.md#m7), [M14](mitigations.md#m14) |
| [F7](#f7), where a false [P4](#p4) may fetch or serve | [T8](threats.md#t8) | [M2](mitigations.md#m2) (on [DS4](#ds4) and [F6](#f6)) |
| [F8](#f8), where it crosses [TB7](system-model.md#tb7) | [T3](threats.md#t3), [T6](threats.md#t6) | [M4](mitigations.md#m4) |
| [F10](#f10) | [T11](threats.md#t11), [T12](threats.md#t12) | [M9](mitigations.md#m9), [M10](mitigations.md#m10) |
| [P5](#p5) and [F11](#f11) | [T10](threats.md#t10) | none |
| [P7](#p7) | [T15](threats.md#t15) | none |
| [E1](#e1), when the publisher is gone | [T16](threats.md#t16) | [M8](mitigations.md#m8) (on [DS2](#ds2)), [M16](mitigations.md#m16) |
| [P6](#p6) | [T17](threats.md#t17) | [M12](mitigations.md#m12) |
| [F9](#f9) | [T13](threats.md#t13) | [M7](mitigations.md#m7) |
| [DS6](#ds6), [F14](#f14) | none grounded by a primary study |  |
