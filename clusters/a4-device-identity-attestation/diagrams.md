# Data-flow, decision and coverage diagrams

This file shows the stage in three ways: where the data flows (diagram 1, in five parts), the four places where the decision may sit (diagram 2, one drawing each), and which mitigation answers which threat (diagram 3, in three parts). Each element is grounded in at least one primary study. [Back to the stage overview](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. "Anchor" is the trusted component in the vehicle that verifies on behalf of the ECU that receives the update. Assets (AS), trust boundaries (TB), trust levels (TL), entry points (EP), exit points (XP) and external dependencies (ED) are defined in [system-model.md](system-model.md), threats (T) in [threats.md](threats.md) and mitigations (M) in [mitigations.md](mitigations.md).

## Diagram 1: level-1 data-flow diagram

**Legend.** Blue rectangle: external entity (E). White rounded box: process (P). Yellow cylinder: data store (D). Arrow: data flow (F). Dashed red frame: trust boundary (TB).

In the detail views, each label lists what applies there: trust level (TL) and external dependency (ED), entry (EP) or exit point (XP), and threats in **bold** with their mitigations beside them. A mitigation is placed on the flow where it acts, which can differ from the flow that carries the threat it addresses. Only the main threats of each flow are marked, and the [STRIDE table](threats.md#stride-per-element) gives them all. "Detects" and "recovers" mark the mitigations that do not stop the threat by themselves.

### 1a. Overview

```mermaid
flowchart TB
  subgraph TB1["TB1 Backend"]
    E1["<b>E1</b> Release authority<br/>and issuer"]
    subgraph SV["Service"]
      P1("<b>P1</b> Authorization and<br/>key service<br/>stores D1, D2")
      subgraph TB2["TB2"]
        P1a("<b>P1a</b> Key release,<br/>isolated · store D3")
      end
    end
  end
  E5["<b>E5</b> Time source"]
  E2["<b>E2</b> Provisioning<br/>plant"]
  E3["<b>E3</b> Owner's<br/>consent device"]
  subgraph VE["Vehicle (TB6)"]
    P5("<b>P5</b> Drive-state<br/>controller")
    subgraph TB4["TB4"]
      P2("<b>P2</b> In-vehicle<br/>trust anchor<br/>store D4")
    end
    subgraph TB3["TB3 Target device"]
      P3("<b>P3</b> Host verifier")
      subgraph TB5["TB5"]
        P4("<b>P4</b> Isolated environment<br/>store D5")
      end
    end
  end
  subgraph TB7["TB7"]
    E4["<b>E4</b> Ledger or<br/>registry node"]
  end
  E1 -->|"F8 policy<br/>F9 metadata<br/>F14 criticality class"| P2
  P1 -->|"F7 release"| P2
  P1 -->|"F3 challenge<br/>F7 release<br/>F16 new keys"| P3
  P3 -->|"F2 enrollment<br/>F4 response<br/>F15 status<br/>F16 renewal"| P1
  P2 -->|"F10 key or tag"| P3
  P4 -->|"F12 attestation"| P2
  E3 --->|"F14 consent"| P2
  P5 <-->|"F13 drive state"| P2
  E2 -->|"F1"| P2
  E2 -->|"F1 provisioning"| P4
  E5 ---->|"F17 time"| P1
  E5 ---->|"F17"| P3
  P3 -->|"F18 query, alert"| E4
  E4 -->|"F11 reference value"| P3
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  classDef grp fill:none,stroke:#999999
  class E1,E2,E3,E4,E5 ent
  class P1,P1a,P2,P3,P4,P5 proc
  class TB1,TB2,TB3,TB4,TB5,TB7 tb
  class VE tb
  class SV grp
```

*Device-side identity, authorization and attestation at a glance. [TB1](system-model.md#tb1) separates the backend from the vehicle, [TB2](system-model.md#tb2) an isolated environment in the backend, [TB3](system-model.md#tb3) the anchor from the target device, [TB4](system-model.md#tb4) the hardware anchor from its host, [TB5](system-model.md#tb5) the isolated environment of the device from its host, [TB6](system-model.md#tb6) the vehicle from the owner's phone, and [TB7](system-model.md#tb7) the ledger or registry from the device.*

The overview names each data store inside the element that uses it. The flows between [P1](#p1) and its stores ([F5](#f5) and [F6](#f6)) are in part 1b.

### 1b. Detail: enrollment, authentication and records

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 40, "rankSpacing": 60}}}%%
flowchart LR
  P3("<b>P3</b> Target device:<br/>host verifier<br/>TL5 · TL8 on the path")
  subgraph TB1["TB1 Backend"]
    D1[("<b>D1</b> Device records<br/>(AS05, AS07, AS17)<br/><b>T14</b>")]
    P1("<b>P1</b> Authorization and<br/>key service (AS11)<br/>TL2<br/><b>T12</b> · M8 (partial)<br/><b>T7</b> · M20")
    D2[("<b>D2</b> Identity and<br/>authorization log<br/>(AS12)")]
  end
  P1 <-->|"<b>F5</b> evidence,<br/>score, status<br/><b>T9</b> · M16"| D1
  P1 -->|"<b>F6</b> events · XP4<br/><b>T7</b> · M10, M18 detect"| D2
  P3 -->|"<b>F2</b> enrollment<br/>EP1, EP1.1<br/><b>T2</b> · M11, M12,<br/>M24, M31"| P1
  P1 -->|"<b>F3</b> fresh challenge<br/>EP2<br/><b>T3</b> · M14"| P3
  P3 -->|"<b>F4</b> signed response<br/>EP2<br/><b>T1, T3</b> · M14, M15,<br/>M22, M25, M35,<br/>M13 detects"| P1
  P3 -->|"<b>F15</b> status report<br/>EP10, XP4<br/><b>T9</b>"| P1
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class P1,P3 proc
  class D1,D2 store
  class TB1 tb
```

*How a device enrolls, proves its identity and reports back. [T9](threats.md#t9) on the status report ([F15](#f15)) and [T14](threats.md#t14) on the device records have no mitigation in the primary studies. [TL8](system-model.md#tl8), the unauthenticated network party, may act on every flow between device and service.*

### 1c. Detail: release and renewal

```mermaid
flowchart TB
  ED4["<b>ED4</b> Vendor<br/>attestation service"]
  subgraph TB1["TB1 Backend"]
    P1("<b>P1</b> Authorization and<br/>key service<br/>TL2")
    subgraph TB2["TB2 Isolated environment"]
      P1a("<b>P1a</b> Key-release logic<br/><b>T8</b> · M19, M23<br/><b>T16</b> · M11, M30")
      D3[("<b>D3</b> Issuer keys and<br/>master secrets<br/>(AS03, AS04)<br/><b>T8</b> · M19, M23<br/><b>T16</b> · M11, M30")]
    end
  end
  P2("<b>P2</b> In-vehicle<br/>trust anchor<br/>TL4")
  P3("<b>P3</b> Target device:<br/>host verifier<br/>TL5")
  ED4 -.-|"vouches for"| P1a
  P1 ---|"P1a runs<br/>inside P1"| P1a
  P1a --- D3
  P1 ---->|"<b>F7</b> firmware or key<br/>(AS09, AS02)<br/>EP3, XP1<br/><b>T11</b> · M17, M20, M26"| P2
  P1 -->|"<b>F7</b> firmware or key<br/>(AS09, AS02)<br/>EP3, XP1<br/><b>T11</b> · M17, M20, M26"| P3
  P3 -->|"<b>F16</b> renewal request<br/>with token (AS08) · EP9<br/><b>T5</b> · M7, M33 recovers<br/><b>T6</b> · M8, M9"| P1
  P1 -->|"<b>F16</b> signed,<br/>wrapped new keys<br/>XP5"| P3
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class ED4 ent
  class P1,P1a,P2,P3 proc
  class D3 store
  class TB1,TB2 tb
```

*Release of firmware or of its key, and renewal of credentials. [M11](mitigations.md#m11) and [M30](mitigations.md#m30) answer [T16](threats.md#t16) by keeping device secrets out of the backend altogether.*

### 1d. Detail: the anchor in the vehicle

```mermaid
flowchart TB
  E1["<b>E1</b> Release authority<br/>and issuer (AS04)<br/>TL1 · ED2"]
  E3["<b>E3</b> Owner's consent<br/>device (AS18)<br/>TL7 · TB6"]
  P5("<b>P5</b> Drive-state<br/>controller<br/>TL5")
  subgraph TB4["TB4 Hardware anchor"]
    P2("<b>P2</b> In-vehicle trust<br/>anchor (AS10)<br/>TL4 · ED3<br/><b>T4</b><br/><b>T8</b> · M27")
    D4[("<b>D4</b> Anchor store<br/>(AS01, AS02, AS05, AS06)<br/><b>T17</b> · M5, M30")]
  end
  subgraph TB3["TB3 Target device"]
    P3("<b>P3</b> Host verifier<br/>TL5<br/><b>T17</b> · M5, M30")
    P4("<b>P4</b> Isolated environment<br/>TL6")
  end
  E1 -->|"<b>F8</b> signed policy or<br/>write command (AS05)<br/>EP4<br/><b>T10</b> · M1, M3, M28"| P2
  E1 -->|"<b>F9</b> signed<br/>metadata · EP5<br/><b>T4</b> · M27"| P2
  E1 -->|"<b>F14</b> criticality<br/>class · EP8<br/><b>T18</b> · M34"| P2
  E3 -->|"<b>F14</b> consent<br/>EP7, XP6<br/><b>T18</b> · M29, M34"| P2
  P5 <-->|"<b>F13</b> challenge,<br/>answer<br/>EP12, XP2<br/><b>T9</b> · M4"| P2
  P2 --- D4
  P2 -->|"<b>F10</b> per-update key, tag<br/>or permission · XP1<br/><b>T4, T17</b> · M5, M28"| P3
  P4 -->|"<b>F12</b> attestation<br/>evidence (AS06) · EP13<br/><b>T9</b> · M1, M2"| P2
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class E1,E3 ent
  class P2,P3,P4,P5 proc
  class D4 store
  class TB3,TB4 tb
```

*What reaches the anchor and what it decides. [M27](mitigations.md#m27) stands on the metadata flow ([F9](#f9)), but it answers [T8](threats.md#t8) and [T3](threats.md#t3) rather than [T4](threats.md#t4): a compromised anchor stays trusted.*

### 1e. Detail: provisioning, device keys, reference value and time

```mermaid
flowchart TB
  E2["<b>E2</b> Provisioning plant<br/>(AS15)<br/>TL9 · ED1"]
  D4[("<b>D4</b> Anchor store")]
  subgraph DV["Target device"]
    subgraph TB5["TB5 Isolated environment"]
      D5[("<b>D5</b> Device key store<br/>(AS01, AS02)<br/><b>T8</b> · M2, M21<br/><b>T2</b> · M21<br/><b>T13</b>")]
      P4("<b>P4</b> Root of trust<br/>(AS10)<br/>TL6 · ED3<br/><b>T8</b> · M2, M21<br/><b>T2</b> · M21<br/><b>T13</b>")
    end
    P3("<b>P3</b> Host verifier<br/>TL5")
  end
  subgraph TB7["TB7"]
    E4["<b>E4</b> Ledger or<br/>registry node (AS16)<br/>TL3 · ED5<br/><b>T19</b>"]
  end
  E5["<b>E5</b> Time source<br/>(AS14) · ED6"]
  P1("<b>P1</b> Authorization and<br/>key service")
  E2 -->|"<b>F1</b> secrets, credentials,<br/>anchors · EP11<br/><b>T5, T16</b> · M30"| D4
  E2 -->|"<b>F1</b> secrets, credentials,<br/>anchors · EP11<br/><b>T5, T16</b> · M30"| D5
  D5 --- P4
  E5 -->|"<b>F17</b> time<br/>(M6 relies on it)"| P3
  E5 -->|"<b>F17</b> time<br/>(M15 relies on it)"| P1
  E4 -->|"<b>F11</b> reference value<br/>EP6<br/><b>T15</b> · M32"| P3
  P3 -->|"<b>F18</b> query and<br/>mismatch alert<br/>XP3, XP7<br/><b>T19</b>"| E4
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  classDef grp fill:none,stroke:#999999
  class E2,E4,E5 ent
  class P1,P3,P4 proc
  class D4,D5 store
  class TB5,TB7 tb
  class DV grp
```

*[T13](threats.md#t13) (side channels) and [T19](threats.md#t19) (forged alerts) have no mitigation in the primary studies. No threat of this stage targets the time source, although [M6](mitigations.md#m6) and [M15](mitigations.md#m15) depend on it. [M2](mitigations.md#m2) answers [T2](threats.md#t2) only by inference of this review.*

### Elements

The provisioning plant is trusted by every study that describes it, and the hardware anchors ([ED3](system-model.md#ed3)) are assumed not to be compromised.

| ID | Element | Role in the model | Studies | Assets | Trust level | External dependency |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="e1"></a>E1 | Release authority and issuer of credentials and policies | Holds the keys that issue credentials and authorization policies | [S19](../../studies.md#s19), [S21](../../studies.md#s21), [S25](../../studies.md#s25), [S26](../../studies.md#s26) | [AS04](system-model.md#as04) | [TL1](system-model.md#tl1) | [ED2](system-model.md#ed2) |
| <a id="e2"></a>E2 | Provisioning plant | Writes device secrets, device credentials and trust anchors. Trusted by every study that describes it | [S18](../../studies.md#s18), [S21](../../studies.md#s21), [S25](../../studies.md#s25), [S26](../../studies.md#s26), [S38](../../studies.md#s38) | [AS15](system-model.md#as15) | [TL9](system-model.md#tl9) | [ED1](system-model.md#ed1) |
| <a id="e3"></a>E3 | Owner's consent device | Sends the confirmation of the owner. In [S26](../../studies.md#s26) the confirmation is the signed answer of a condition ECU, with no separate device | [S13](../../studies.md#s13) | [AS18](system-model.md#as18) | [TL7](system-model.md#tl7) |  |
| <a id="e4"></a>E4 | Ledger or registry node | Answers the device's query for a reference value | [S04](../../studies.md#s04), [S17](../../studies.md#s17), [S19](../../studies.md#s19), [S43](../../studies.md#s43) | [AS16](system-model.md#as16) | [TL3](system-model.md#tl3) | [ED5](system-model.md#ed5) |
| <a id="e5"></a>E5 | Time source | Gives the time for freshness checks | [S16](../../studies.md#s16), [S18](../../studies.md#s18), [S21](../../studies.md#s21) | [AS14](system-model.md#as14) |  | [ED6](system-model.md#ed6) |
| <a id="p1"></a>P1 | Authorization and key service | Enrollment, trust decision, release gate and credential renewal. Entry points [EP1](system-model.md#ep1), [EP1.1](system-model.md#ep1-1), [EP2](system-model.md#ep2), [EP3](system-model.md#ep3), [EP9](system-model.md#ep9), [EP10](system-model.md#ep10); exit points [XP1](system-model.md#xp1), [XP4](system-model.md#xp4), [XP5](system-model.md#xp5) | [S16](../../studies.md#s16), [S18](../../studies.md#s18), [S21](../../studies.md#s21), [S28](../../studies.md#s28), [S32](../../studies.md#s32), [S38](../../studies.md#s38) | [AS11](system-model.md#as11) | [TL2](system-model.md#tl2) |  |
| <a id="p1a"></a>P1a | Key-release logic in an isolated execution environment | Runs inside [P1](#p1). The vendor attestation service ([ED4](system-model.md#ed4)) vouches for it | [S38](../../studies.md#s38) |  | [TL2](system-model.md#tl2) | [ED4](system-model.md#ed4) |
| <a id="p2"></a>P2 | In-vehicle trust anchor | Verifies and derives keys on the target device's behalf, and holds attestation state. Entry points [EP4](system-model.md#ep4), [EP5](system-model.md#ep5), [EP7](system-model.md#ep7), [EP13](system-model.md#ep13); exit points [XP2](system-model.md#xp2), [XP6](system-model.md#xp6) | [S21](../../studies.md#s21), [S25](../../studies.md#s25), [S26](../../studies.md#s26); [S18](../../studies.md#s18) for provisioning and rekeying | [AS10](system-model.md#as10) | [TL4](system-model.md#tl4) | [ED3](system-model.md#ed3) |
| <a id="p3"></a>P3 | Target device: host verifier | Checks origin, freshness and authentication tag, or compares a reference value. Exit point [XP3](system-model.md#xp3) |  |  | [TL5](system-model.md#tl5) |  |
| <a id="p4"></a>P4 | Target device: isolated environment or root of trust | Holds the device keys and derives the attestation key from measured firmware | [S18](../../studies.md#s18), [S25](../../studies.md#s25), [S38](../../studies.md#s38) | [AS10](system-model.md#as10) | [TL6](system-model.md#tl6) | [ED3](system-model.md#ed3) |
| <a id="p5"></a>P5 | Drive-state controller | Challenges the anchor before it enables driving. Entry point [EP12](system-model.md#ep12) | [S25](../../studies.md#s25) |  | [TL5](system-model.md#tl5) |  |
| <a id="d1"></a>D1 | Verifier-held device records | Public keys, hardware fingerprints and challenge-response references, counters, trust scores, statuses and recipient lists |  | [AS05](system-model.md#as05), [AS07](system-model.md#as07), [AS17](system-model.md#as17) |  |  |
| <a id="d2"></a>D2 | Identity and authorization log | Record of identity and authorization events |  | [AS12](system-model.md#as12) |  |  |
| <a id="d3"></a>D3 | Issuer keys and master secrets | Keys of the backend that issue credentials or derive device keys |  | [AS03](system-model.md#as03), [AS04](system-model.md#as04) |  |  |
| <a id="d4"></a>D4 | Anchor store | Wrapped per-device secrets, signed policies, the policy counter and per-device attestation state |  | [AS01](system-model.md#as01), [AS02](system-model.md#as02), [AS05](system-model.md#as05), [AS06](system-model.md#as06) |  |  |
| <a id="d5"></a>D5 | Device key store | Keys of the device, inside [P4](#p4) |  | [AS01](system-model.md#as01), [AS02](system-model.md#as02) |  |  |

### Flows

The threats are the main ones of each flow. The [STRIDE table](threats.md#stride-per-element) gives them all.

| ID | From and to | What flows | Entry or exit point | Boundary crossed | Main threats | Mitigations |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="f1"></a>F1 | [E2](#e2) to [D5](#d5) and [E2](#e2) to [D4](#d4) | Provision device secret, credential and trust anchor ([AS15](system-model.md#as15)) | [EP11](system-model.md#ep11) |  | [T5](threats.md#t5), [T16](threats.md#t16) | [M30](mitigations.md#m30) |
| <a id="f2"></a>F2 | [P3](#p3) to [P1](#p1) | Enrollment: public key, hardware fingerprint or challenge response | [EP1](system-model.md#ep1), [EP1.1](system-model.md#ep1-1) | [TB1](system-model.md#tb1) | [T2](threats.md#t2) | [M11](mitigations.md#m11), [M12](mitigations.md#m12), [M24](mitigations.md#m24), [M31](mitigations.md#m31) |
| <a id="f3"></a>F3 | [P1](#p1) to [P3](#p3) | Fresh challenge | [EP2](system-model.md#ep2) | [TB1](system-model.md#tb1) | [T3](threats.md#t3) | [M14](mitigations.md#m14) |
| <a id="f4"></a>F4 | [P3](#p3) to [P1](#p1) | Signed response with counter and timestamp | [EP2](system-model.md#ep2) | [TB1](system-model.md#tb1) | [T1](threats.md#t1), [T3](threats.md#t3) | [M13](mitigations.md#m13) (detects), [M14](mitigations.md#m14), [M15](mitigations.md#m15), [M22](mitigations.md#m22), [M25](mitigations.md#m25), [M35](mitigations.md#m35) |
| <a id="f5"></a>F5 | [P1](#p1) and [D1](#d1), both ways | Read evidence; write score and status |  |  | [T9](threats.md#t9) | [M16](mitigations.md#m16) |
| <a id="f6"></a>F6 | [P1](#p1) to [D2](#d2) | Identity and authorization events | [XP4](system-model.md#xp4) |  | [T7](threats.md#t7) | [M10](mitigations.md#m10) (detects), [M18](mitigations.md#m18) (detects) |
| <a id="f7"></a>F7 | [P1](#p1) to [P2](#p2) or [P3](#p3) | Release of firmware or of its decryption key to an authorized device ([AS09](system-model.md#as09), [AS02](system-model.md#as02)) | [EP3](system-model.md#ep3), [XP1](system-model.md#xp1) | [TB1](system-model.md#tb1) | [T11](threats.md#t11) | [M17](mitigations.md#m17), [M20](mitigations.md#m20), [M26](mitigations.md#m26) |
| <a id="f8"></a>F8 | [E1](#e1) to [P2](#p2) | Signed authorization policy or attestation-state write command ([AS05](system-model.md#as05)) | [EP4](system-model.md#ep4) | [TB1](system-model.md#tb1), [TB4](system-model.md#tb4) | [T10](threats.md#t10) | [M1](mitigations.md#m1), [M3](mitigations.md#m3), [M28](mitigations.md#m28) |
| <a id="f9"></a>F9 | [E1](#e1) to [P2](#p2) | Signed update metadata, verified inside the anchor | [EP5](system-model.md#ep5) | [TB1](system-model.md#tb1), [TB4](system-model.md#tb4) | [T4](threats.md#t4) | [M27](mitigations.md#m27) |
| <a id="f10"></a>F10 | [P2](#p2) to [P3](#p3) | Per-update key or authentication tag; installation-authorization answer | [XP1](system-model.md#xp1) | [TB3](system-model.md#tb3) | [T4](threats.md#t4), [T17](threats.md#t17) | [M5](mitigations.md#m5), [M28](mitigations.md#m28) |
| <a id="f11"></a>F11 | [E4](#e4) to [P3](#p3) | Reference value (on-chain hash, identifier document, registry record) | [EP6](system-model.md#ep6) | [TB7](system-model.md#tb7) | [T15](threats.md#t15) | [M32](mitigations.md#m32) |
| <a id="f12"></a>F12 | [P4](#p4) to [P2](#p2) | Attestation evidence from the device-unique secret and measured firmware ([AS06](system-model.md#as06)) | [EP13](system-model.md#ep13) | [TB3](system-model.md#tb3) | [T9](threats.md#t9) | [M1](mitigations.md#m1), [M2](mitigations.md#m2) |
| <a id="f13"></a>F13 | [P5](#p5) and [P2](#p2), both ways | Drive-state challenge and answer | [EP12](system-model.md#ep12), [XP2](system-model.md#xp2) |  | [T9](threats.md#t9) | [M4](mitigations.md#m4) |
| <a id="f14"></a>F14 | [E3](#e3) to [P2](#p2) (consent), and [E1](#e1) to [P2](#p2) (criticality class) | Owner consent; criticality class | [EP7](system-model.md#ep7), [EP8](system-model.md#ep8), [XP6](system-model.md#xp6) | [TB6](system-model.md#tb6) (consent), [TB1](system-model.md#tb1) (criticality class) | [T18](threats.md#t18) | [M29](mitigations.md#m29), [M34](mitigations.md#m34) |
| <a id="f15"></a>F15 | [P3](#p3) to [P1](#p1) | Post-installation status report | [EP10](system-model.md#ep10), [XP4](system-model.md#xp4) | [TB1](system-model.md#tb1) | [T9](threats.md#t9) | none for unauthenticated reports |
| <a id="f16"></a>F16 | [P3](#p3) to [P1](#p1) to [P3](#p3) | Credential-renewal request with user-held token; signed, wrapped new keys ([AS08](system-model.md#as08)) | [EP9](system-model.md#ep9), [XP5](system-model.md#xp5) | [TB1](system-model.md#tb1) | [T5](threats.md#t5), [T6](threats.md#t6) | [M7](mitigations.md#m7), [M8](mitigations.md#m8), [M9](mitigations.md#m9), [M33](mitigations.md#m33) (recovers) |
| <a id="f17"></a>F17 | [E5](#e5) to [P1](#p1) and [E5](#e5) to [P3](#p3) | Time for freshness checks |  |  | none | none; [M6](mitigations.md#m6) and [M15](mitigations.md#m15) rely on this flow |
| <a id="f18"></a>F18 | [P3](#p3) to [E4](#e4) | Reference query and mismatch alert ([AS16](system-model.md#as16)) | [XP3](system-model.md#xp3), [XP7](system-model.md#xp7) | [TB1](system-model.md#tb1), [TB7](system-model.md#tb7) | [T19](threats.md#t19) | none |

### Threats and mitigations on elements

| Element | Threats and their mitigations |
| --- | --- |
| [P1](#p1) | [T12](threats.md#t12) ([M8](mitigations.md#m8), partial) and [T7](threats.md#t7) ([M20](mitigations.md#m20)) |
| [P1a](#p1a) and [D3](#d3) | [T8](threats.md#t8) ([M19](mitigations.md#m19), [M23](mitigations.md#m23)), and [T16](threats.md#t16) ([M11](mitigations.md#m11) and [M30](mitigations.md#m30), by keeping device secrets out of the backend) |
| [P2](#p2) | [T4](threats.md#t4) (none at the anchor), and [T8](threats.md#t8) on its host ([M27](mitigations.md#m27)) |
| [P4](#p4) and [D5](#d5) | [T8](threats.md#t8) ([M2](mitigations.md#m2), [M21](mitigations.md#m21)), [T2](threats.md#t2) by key extraction ([M21](mitigations.md#m21)), and [T13](threats.md#t13) (none) |
| [D4](#d4) and [P3](#p3) | [T17](threats.md#t17) ([M5](mitigations.md#m5), [M30](mitigations.md#m30)) |
| [D1](#d1) | [T14](threats.md#t14) (none) |
| [E4](#e4) and [F18](#f18) | [T19](threats.md#t19) (none) |

## Diagram 2: where the decision sits and what the device must trust

The primary studies place the decision on an update in four different parts of the system. Each drawing shows one placement. A study can appear in two placements when it uses both.

**Legend.** Blue rectangle: release authority or device. White rounded box: process. Yellow cylinder: data store. **★** marks the point where the decision is taken. The dashed red frame encloses everything that the target device must trust. Threats that the placement leaves open are in **bold**, followed by the mitigations reported for it. Green box: a design that makes the device less dependent.

### 2a. An anchor in the vehicle verifies on the device's behalf

*[S21](../../studies.md#s21), [S25](../../studies.md#s25) and [S26](../../studies.md#s26); [S18](../../studies.md#s18) for provisioning and rekeying.*

```mermaid
flowchart LR
  A["Release<br/>authority"]
  subgraph TR["What the device must trust"]
    N("★ In-vehicle<br/>trust anchor")
    D["Target device"]
  end
  I["Contrast: the device's own<br/>key-derived check<br/>M5 (update path)"]
  A -->|"provisioning, rekeying<br/><b>T16</b> · M30"| N
  N -->|"update with symmetric tag<br/><b>T4, T17</b> · M27, M28, M30"| D
  I -.- D
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  classDef alt fill:#d5f5e3,stroke:#1e8449,color:#000
  class A,D ent
  class N proc
  class I alt
  class TR tb
```

**The device checks** a tag under a key that the anchor issued. **It cannot detect** a compromised anchor. In [S18](../../studies.md#s18) ([M5](mitigations.md#m5)) the device derives the key for each update from its own key, which makes the update path independent of the gateway.

### 2b. The boundary encloses an isolated environment inside the device

*[S18](../../studies.md#s18), [S25](../../studies.md#s25) and [S38](../../studies.md#s38).*

```mermaid
flowchart LR
  subgraph AU["Release authority"]
    AI("Isolated environment<br/>M19")
  end
  K["Holders of the keys<br/>(supplier,<br/>manufacturer)"]
  subgraph DV["Target device"]
    H["Device host<br/><b>T8</b>"]
    DI("Isolated environment<br/><b>T13</b><br/>M2, M21")
  end
  AI -->|"attests itself before it<br/>receives keys: M23"| K
  AI -->|"update"| H
  H -->|"passes on"| DI
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  classDef grp fill:none,stroke:#999999
  classDef trust fill:#ffffff,stroke:#c0392b,stroke-width:3px,stroke-dasharray:6 4,color:#000
  class K,H ent
  class AI,DI trust
  class AU,DV grp
```

Here the trusted parts are the two boxes with the dashed red border, one on each side, and nothing around them. **The device trusts** only its isolated environment. **What remains** are side channels ([T13](threats.md#t13)), and a measurement that is made only at boot time.

### 2c. The decision is taken off the device

*[S13](../../studies.md#s13), [S16](../../studies.md#s16), [S28](../../studies.md#s28) and [S32](../../studies.md#s32).*

```mermaid
flowchart LR
  subgraph TR["What the device must trust"]
    R[("D1 Device<br/>records")]
    S("★ Authorization<br/>service<br/><b>T12</b>")
  end
  D["Target device<br/><b>T19</b> (false quarantine)"]
  V["Variant: the device checks<br/>the origin signature<br/>M32"]
  R --- S
  D -->|"enrollment, authentication<br/><b>T1, T3, T9</b><br/>M14, M15, M16, M35"| S
  S -->|"release<br/><b>T11</b> · M16, M17"| D
  D -.- V
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  classDef alt fill:#d5f5e3,stroke:#1e8449,color:#000
  class D ent
  class S proc
  class R store
  class V alt
  class TR tb
```

**The device checks** nothing ([S16](../../studies.md#s16)) or the signature of the origin ([S28](../../studies.md#s28)). **It cannot detect** a service that releases to the wrong device. The drawing shows only the exchange between the service and the device, so the release authority is left out.

### 2d. The device trusts a ledger or registry for its reference value

*[S04](../../studies.md#s04), [S17](../../studies.md#s17), [S19](../../studies.md#s19) and [S43](../../studies.md#s43).*

```mermaid
flowchart LR
  A["Release<br/>authority"]
  subgraph TR["What the device must trust"]
    L("★ Ledger or registry,<br/>and whoever answers<br/>the query")
  end
  D["Target device<br/>compares a hash"]
  V["Remedy: verify an issuer<br/>signature against a<br/>locally held key<br/>M32 (A4-R23)"]
  A -->|"publishes"| L
  L -->|"reference value<br/><b>T15</b>"| D
  D -->|"alert<br/><b>T19</b>"| L
  D -.- V
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  classDef alt fill:#d5f5e3,stroke:#1e8449,color:#000
  class A,D ent
  class L proc
  class V alt
  class TR tb
```

**The device checks** a hash against a value that it fetched. In [S17](../../studies.md#s17) it checks nothing, and a ledger node compares. **It cannot detect** a substituted reference value.

## Diagram 3: which mitigation answers which threat

The 54 links are those of the [mitigation list](mitigations.md#mitigation-list), split into three parts by threat. The status of each threat is in the [treatment table](mitigations.md#status-of-each-threat).

**Legend**

| Mark | Meaning |
| --- | --- |
| Light red box | Threat |
| Light green box | Mitigation |
| Solid arrow | The mitigation prevents |
| Dotted arrow | The mitigation detects ([M10](mitigations.md#m10), [M13](mitigations.md#m13), [M18](mitigations.md#m18)) or recovers ([M33](mitigations.md#m33)). It does not stop the threat by itself |
| Text on an arrow | The mitigation covers only this part of the threat, or only under this condition |

The mitigations belong to four groups, which follow diagram 2:

| Where the mitigation acts | Mitigations |
| --- | --- |
| Anchor in the vehicle | [M1](mitigations.md#m1) to [M4](mitigations.md#m4), [M27](mitigations.md#m27) to [M30](mitigations.md#m30) |
| Key or isolated environment held by the device | [M5](mitigations.md#m5) to [M7](mitigations.md#m7), [M19](mitigations.md#m19), [M21](mitigations.md#m21) to [M23](mitigations.md#m23) |
| Decision off the device | [M8](mitigations.md#m8) to [M18](mitigations.md#m18), [M20](mitigations.md#m20), [M24](mitigations.md#m24) to [M26](mitigations.md#m26), [M31](mitigations.md#m31), [M33](mitigations.md#m33) to [M35](mitigations.md#m35) |
| Origin check on the device | [M32](mitigations.md#m32) |

### 3a. Identity and freshness

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 14, "rankSpacing": 120, "padding": 6, "wrappingWidth": 300}}}%%
flowchart LR
  T1["<b>T1</b> Impersonation"]
  T3["<b>T3</b> Replay"]
  T2["<b>T2</b> Cloning, stolen credentials,<br/>exposed reference data"]
  M11["<b>M11</b> Device key pair,<br/>registered"]
  M14["<b>M14</b> Signed single-use<br/>nonce"]
  M16["<b>M16</b> Server-side<br/>trust score"]
  M25["<b>M25</b> Mutual authentication<br/>through the gateway"]
  M31["<b>M31</b> PUF challenge-<br/>response"]
  M35["<b>M35</b> Tier admission<br/>by shared key"]
  M1["<b>M1</b> Policy-gated change<br/>of attestation state"]
  M6["<b>M6</b> Reject old<br/>session identifiers"]
  M15["<b>M15</b> Counter and<br/>timestamp"]
  M22["<b>M22</b> Nonce in each<br/>request and reply"]
  M27["<b>M27</b> Anchor verifies,<br/>then derives key"]
  M2["<b>M2</b> Attestation key from<br/>measured firmware"]
  M12["<b>M12</b> Fingerprint at enrollment,<br/>quarantine"]
  M13["<b>M13</b> Drift check at<br/>authentication"]
  M21["<b>M21</b> ECU key in a<br/>secure world"]
  M24["<b>M24</b> Bus-timing<br/>fingerprint"]
  T1 --> M11
  T1 --> M14
  T1 --> M16
  T1 --> M25
  T1 --> M31
  T1 -->|outsiders only| M35
  T3 --> M1
  T3 --> M6
  T3 --> M14
  T3 --> M15
  T3 --> M22
  T3 -->|handshake| M25
  T3 --> M27
  T2 -->|inferred| M2
  T2 --> M12
  T2 -.-> M13
  T2 --> M16
  T2 -->|key extraction| M21
  T2 -->|at enrollment only| M24
  T2 -->|claimed| M31
  classDef thr fill:#fde2e1,stroke:#c0392b,color:#000
  classDef mit fill:#d5f5e3,stroke:#1e8449,color:#000
  class T1,T3,T2 thr
  class M14,M15,M12,M25,M6,M11,M16,M1,M22,M27,M2,M13,M21,M31,M35,M24 mit
```

*[T1](threats.md#t1) and [T3](threats.md#t3) are mitigated in at least one design, and [T2](threats.md#t2) only in part.*

### 3b. Keys, anchors, reference value and consent

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 14, "rankSpacing": 120, "padding": 6, "wrappingWidth": 300}}}%%
flowchart LR
  T5["<b>T5</b> Credentials leaked in<br/>provisioning or renewal"]
  T6["<b>T6</b> Abuse of renewal<br/>requests"]
  T16["<b>T16</b> Device keys held<br/>by an authority"]
  T17["<b>T17</b> Forgery by a holder<br/>of a shared key"]
  T4["<b>T4</b> Compromised in-vehicle<br/>anchor or intermediary"]
  T15["<b>T15</b> Substituted<br/>reference value"]
  T18["<b>T18</b> Forged consent or<br/>criticality class"]
  M7["<b>M7</b> Signed, wrapped<br/>key renewal"]
  M30["<b>M30</b> Secret only in ECU<br/>and anchor"]
  M33["<b>M33</b> Group-key registry<br/>with revocation"]
  M8["<b>M8</b> Token with<br/>issuance limit"]
  M9["<b>M9</b> Token reuse<br/>blocked by log"]
  M11["<b>M11</b> Device key pair,<br/>registered"]
  M5["<b>M5</b> Unique key,<br/>key per update"]
  M32["<b>M32</b> Device verifies<br/>hash and signature"]
  M29["<b>M29</b> Signed confirmations<br/>of components"]
  M34["<b>M34</b> Consent on a<br/>paired phone"]
  T5 --> M7
  T5 --> M30
  T5 -.->|after a leak| M33
  T6 --> M8
  T6 --> M9
  T16 --> M11
  T16 --> M30
  T17 --> M5
  T17 --> M30
  T4 -->|update path| M5
  T4 -->|broker link only| M32
  T15 -->|if the device<br/>holds the key| M32
  T18 -->|partial| M29
  T18 -->|policy only| M34
  classDef thr fill:#fde2e1,stroke:#c0392b,color:#000
  classDef mit fill:#d5f5e3,stroke:#1e8449,color:#000
  class T5,T6,T16,T17,T4,T15,T18 thr
  class M33,M32,M7,M5,M30,M11,M34,M8,M9,M29 mit
```

*[T17](threats.md#t17) is mitigated in at least one design, the others only in part.*

### 3c. Insiders, device state, release and service

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 14, "rankSpacing": 120, "padding": 6, "wrappingWidth": 300}}}%%
flowchart LR
  T7["<b>T7</b> Insider misuse,<br/>repudiation"]
  T8["<b>T8</b> Hostile operating<br/>system"]
  T9["<b>T9</b> Forged attestation or<br/>false device state"]
  T10["<b>T10</b> Stale policy"]
  T11["<b>T11</b> Release to the<br/>wrong device"]
  T12["<b>T12</b> Service unavailable"]
  M10["<b>M10</b> Central audit"]
  M18["<b>M18</b> Audit logging"]
  M20["<b>M20</b> Recipient list<br/>checked in enclave"]
  M1["<b>M1</b> Policy-gated change<br/>of attestation state"]
  M2["<b>M2</b> Attestation key from<br/>measured firmware"]
  M19["<b>M19</b> Server keys<br/>in an enclave"]
  M21["<b>M21</b> ECU key in a<br/>secure world"]
  M23["<b>M23</b> Attestation of the<br/>server enclave"]
  M27["<b>M27</b> Anchor verifies,<br/>then derives key"]
  M4["<b>M4</b> Drive state only<br/>after attestation"]
  M16["<b>M16</b> Server-side<br/>trust score"]
  M3["<b>M3</b> Policy counter<br/>in the anchor"]
  M28["<b>M28</b> Installation policy<br/>with counter"]
  M17["<b>M17</b> Release gate"]
  M26["<b>M26</b> Gateway checks<br/>target ECUs"]
  M8["<b>M8</b> Token with<br/>issuance limit"]
  T7 -.-> M10
  T7 -.-> M18
  T7 -->|administrator only| M20
  T8 -->|host only| M1
  T8 --> M2
  T8 -->|server| M19
  T8 --> M21
  T8 -->|server, partial| M23
  T8 -->|host only| M27
  T9 --> M1
  T9 --> M2
  T9 --> M4
  T9 -->|self-reported score| M16
  T10 --> M3
  T10 --> M28
  T11 --> M16
  T11 --> M17
  T11 --> M20
  T11 --> M26
  T12 -->|key service| M8
  classDef thr fill:#fde2e1,stroke:#c0392b,color:#000
  classDef mit fill:#d5f5e3,stroke:#1e8449,color:#000
  class T7,T8,T9,T10,T11,T12 thr
  class M18,M20,M1,M2,M19,M21,M27,M4,M16,M3,M28,M17,M26,M10,M23,M8 mit
```

*All six threats are mitigated only in part.*

### Threats that no mitigation answers

[T13](threats.md#t13) (side channels), [T14](threats.md#t14) (loss of privacy) and [T19](threats.md#t19) (forged alerts and false quarantine) have no link, so they are not drawn.
