# Diagrams

This file shows the whole update pipeline in three ways: where the data flows (diagram 1, in four parts), which STRIDE categories the five stages cover (diagram 2), and which barrier stops which compromise (diagram 3). [Back to the overview of this folder](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. TEE: trusted execution environment, an isolated part of a processor. OTA master: the in-vehicle unit that receives updates over the air and hands them to other controllers. OBD-II: the standard diagnostic port of a vehicle. Assets (AS), trust boundaries (TB), trust levels (TL), entry points (EP), exit points (XP) and external dependencies (ED) are defined in [system-model.md](system-model.md), threats (T) in [threats.md](threats.md) and mitigations (M) in [mitigations.md](mitigations.md).

## Diagram 1: data flow of the whole update pipeline

This is the system-level view, from source code to an installed image. The stage folders refine its parts: [A1](../a1-production-release/diagrams.md), [A2](../a2-backend-distribution/diagrams.md), [A3](../a3-delivery-path/diagrams.md), [A4](../a4-device-identity-attestation/diagrams.md) and [A5](../a5-installation-recovery/diagrams.md).

**Legend.** Blue rectangle: external entity (E). White rounded box: process (P). Yellow cylinder: data store (DS). Arrow: data flow (F); a dashed arrow marks the attacker's own way in ([F21](#f21)), or certificate status that is trusted at its source ([F13](#f13)). Dashed red frame: trust boundary (TB). Gray frame: the four services that form [P4](#p4). In the detail views, each label also lists the trust level (TL), the external dependency (ED), the entry (EP) or exit point (XP), and in **bold** the threats that strike there. The mitigations beside each threat are in the [table of threats](#where-each-threat-is-drawn) below the diagrams, because all of them are designs and several threats have many.

### 1a. Overview

```mermaid
flowchart TB
  E1["<b>E1</b> Suppliers and<br/>OEM developers"]
  E3["<b>E3</b> Fleet operator"]
  subgraph TB1["TB1 Producer (OEM)"]
    P1("<b>P1</b> Build and release<br/>pipeline (store DS1)<br/><i>A1</i>")
    P2("<b>P2</b> Signing service<br/>(key store DS2)<br/><i>A1</i>")
    P3("<b>P3</b> Version and<br/>release-list service<br/>(store DS3)<br/><i>A1</i>")
    P4("<b>P4</b> Update orchestration<br/>services<br/><i>A2</i>")
  end
  E4["<b>E4</b> External download<br/>or diagnostic tool"]
  subgraph TB3["TB3 Passive repository"]
    DS4[("<b>DS4</b> Update package<br/>repository<br/><i>A2</i>")]
  end
  E2["<b>E2</b> Certificate<br/>authority"]
  subgraph TB4["TB4 Vehicle"]
    P5("<b>P5</b> Gateway with<br/>download agent<br/>(storage DS5)<br/><i>A3</i>")
    subgraph TB5["TB5"]
      P6("<b>P6</b> Vehicle security<br/>module (DS7)<br/><i>A4</i>")
    end
    P7("<b>P7</b> Installation agent<br/>(log DS6)<br/><i>A5</i>")
    subgraph TB6["TB6 End nodes"]
      P8("<b>P8, P8'</b> Target ECUs<br/><i>A5</i>")
    end
  end
  E5["<b>E5</b> Physical attacker<br/>or owner"]
  E1 -->|"F1 code"| P1
  P1 -->|"F3 artifact"| P2
  P2 -->|"F5 signed release"| P3
  P3 <-->|"F8 software list"| P4
  E3 -->|"F6 request"| P4
  P4 -->|"F9 package"| DS4
  DS4 -->|"F10 download"| P5
  E4 -->|"F11 push"| P5
  E2 -.->|"F13 status"| P5
  E2 -.->|"F13"| P6
  P5 <-->|"F14 key calls"| P6
  P5 -->|"F15 package"| P7
  P6 <-->|"F16 key calls"| P7
  P7 -->|"F17 install"| P8
  P8 -->|"F18 status"| P7
  P5 -->|"F7 request and readout"| P4
  P7 -->|"F20 report"| P4
  E5 -.->|"F21 access"| P8
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class E1,E2,E3,E4,E5 ent
  class P1,P2,P3,P4,P5,P6,P7,P8 proc
  class DS4 store
  class TB1,TB3,TB4,TB5,TB6 tb
```

*The update pipeline at a glance. The code in italics gives the stage that refines each element. [TB1](system-model.md#tb1) separates the suppliers from the producer, [TB3](system-model.md#tb3) the passive repository, [TB4](system-model.md#tb4) the vehicle, [TB5](system-model.md#tb5) the security module and [TB6](system-model.md#tb6) the target ECUs. [TB2](system-model.md#tb2), which surrounds each producer entity, and [TB7](system-model.md#tb7), the physical surface of the vehicle, are in the detail views.*

The overview names each data store inside the element that uses it. The flows between them ([F2](#f2), [F4](#f4), [F12](#f12), [F19](#f19)) are in the detail views.

### 1b. Detail: the producer

```mermaid
flowchart TB
  E1["<b>E1</b> Software suppliers<br/>and OEM developers<br/>TL3"]
  subgraph TB1["TB1 Producer · TL2 · ED7"]
    DS1[("<b>DS1</b> Source and<br/>component repository<br/>TL1, TL2, TL3<br/><b>T4, T15</b>")]
    P1("<b>P1</b> Build and<br/>release pipeline<br/>TL1<br/><b>T4, T12</b>")
    DS2[("<b>DS2</b> Producer key store<br/>TL1, TL2 · ED2<br/><b>T3</b>")]
    subgraph TB2a["TB2"]
      P2("<b>P2</b> Signing service<br/>TL1<br/><b>T3</b>")
    end
    subgraph TB2b["TB2"]
      P3("<b>P3</b> Version and<br/>release-list service<br/>TL1<br/><b>T1</b>")
    end
    DS3[("<b>DS3</b> Vehicle configuration<br/>and version database<br/>TL1<br/><b>T1</b>")]
    subgraph P4["P4 Orchestration services"]
      N4["All four services:<br/>TL1 · ED5, ED6<br/><b>T1</b> (one of them)<br/><b>T2</b> (several)<br/><b>T10, T14</b>"]
      subgraph TB2f["TB2"]
        P44("<b>P4.4</b><br/>Key service")
      end
      subgraph TB2c["TB2"]
        P41("<b>P4.1</b><br/>Request queue")
      end
      subgraph TB2d["TB2"]
        P42("<b>P4.2</b> Download-<br/>instruction service")
      end
      subgraph TB2e["TB2"]
        P43("<b>P4.3</b> Installation-<br/>instruction service")
      end
    end
  end
  E3["<b>E3</b> Fleet operator<br/>(campaign console)<br/>TL10<br/><b>T14</b>"]
  E1 -->|"<b>F1</b> source code, third-<br/>party components<br/>EP5<br/><b>T4</b>"| DS1
  DS1 -->|"<b>F2</b> source for build<br/><b>T4</b>"| P1
  P1 -->|"<b>F3</b> release artifact,<br/>signing request"| P2
  DS2 -->|"<b>F4</b> signing keys<br/>(used, not exported)<br/><b>T3</b>"| P2
  DS2 -->|"<b>F4</b> wrapped<br/>vehicle keys<br/><b>T3</b>"| P44
  P2 -->|"<b>F5</b> signed release"| P3
  P3 <-->|"<b>F8</b> version query,<br/>signed software list"| DS3
  P3 <-->|"<b>F8</b> version query,<br/>signed software list"| P41
  E3 -->|"<b>F6</b> campaign or<br/>update request<br/>EP4"| P41
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class E1,E3 ent
  class P1,P2,P3,P41,P42,P43,P44 proc
  class DS1,DS2,DS3 store
  class TB1,TB2a,TB2b,TB2c,TB2d,TB2e,TB2f tb
  style P4 fill:none,stroke:#666666,stroke-width:1px
  style N4 fill:none,stroke:none
```

*From source code to the services that prepare an update. Each producer entity is meant to have its own keys and its own boundary [TB2](system-model.md#tb2). [T1](threats.md#t1) is the compromise of any one entity and [T2](threats.md#t2) of several together. The vendor platform [ED5](system-model.md#ed5) covers [P4](#p4), the repository [DS4](#ds4) and the cloud side of [F10](#f10). [ED7](system-model.md#ed7), the hosting of the entities, and [TL2](system-model.md#tl2), the insider, apply to the whole producer.*

### 1c. Detail: from the producer to the vehicle

```mermaid
flowchart TB
  subgraph TB1["TB1 Producer"]
    P4("<b>P4</b> Orchestration services<br/><b>P4.1</b> request queue (F7, F20)<br/><b>P4.2</b> download-instruction<br/>service (F9)<br/>TL1 · ED5, ED6<br/><b>T1, T2, T10, T14</b>")
  end
  subgraph TB3["TB3 Passive repository"]
    DS4[("<b>DS4</b> Update package<br/>repository<br/>TL4 · ED5<br/><b>T10, T12, T15</b>")]
  end
  E4["<b>E4</b> External download<br/>or diagnostic tool<br/>(workshop)<br/>TL6<br/><b>T5, T14</b>"]
  E2["<b>E2</b> Certificate authority<br/>and revocation-<br/>status service<br/>ED1"]
  subgraph TB4["TB4 Vehicle"]
    P5("<b>P5</b> Vehicle gateway or<br/>telematics unit with<br/>download agent (OTA master)<br/>TL7<br/><b>T7, T14</b>")
    DS5[("<b>DS5</b> Local update<br/>storage<br/>TL7")]
    DS6[("<b>DS6</b> Reports and log<br/>TL7, TL8 · XP2<br/><b>T11</b>")]
    subgraph TB5["TB5"]
      P6("<b>P6</b> Vehicle security<br/>module<br/>TL8 · ED3<br/><b>T8</b>")
    end
  end
  P4 -->|"<b>F9</b> vehicle-unique<br/>layered package<br/>XP4<br/><b>T5, T15</b>"| DS4
  DS4 -->|"<b>F10</b> package (signed URL)<br/>and software files<br/>EP1 · TL5 · ED5<br/><b>T5, T6, T10, T15</b>"| P5
  E4 -->|"<b>F11</b> package pushed by<br/>an authenticated tool<br/>EP2<br/><b>T5</b>"| DS5
  P5 -->|"<b>F12</b> validated<br/>package"| DS5
  E2 -.->|"<b>F13</b> certificate and<br/>revocation status<br/>EP6 · TL5"| P5
  E2 -.->|"<b>F13</b>"| P6
  P5 -->|"<b>F7</b> update request with<br/>signed software readout<br/>EP1, EP4 · XP1 · TL5 · ED6<br/><b>T6</b>"| P4
  DS6 -->|"<b>F20</b> report and full<br/>software readout<br/>XP1 · TL5<br/><b>T6, T11</b>"| P4
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class E2,E4 ent
  class P4,P5,P6 proc
  class DS4,DS5,DS6 store
  class TB1,TB3,TB4,TB5 tb
```

*What crosses the vehicle perimeter [TB4](system-model.md#tb4). A package arrives over the air ([EP1](system-model.md#ep1)) or from a workshop tool ([EP2](system-model.md#ep2)). [TL5](system-model.md#tl5), the unauthenticated party, may act on [F7](#f7), [F10](#f10), [F13](#f13) and [F20](#f20). [T6](threats.md#t6) on [F7](#f7) and [F20](#f20) concerns the readout and the report, which decide what the backend sends next. The dashed arrows of [F13](#f13) mark status data that [S37](../../studies.md#s37) assumes to be trusted at its source ([ED1](system-model.md#ed1)).*

### 1d. Detail: inside the vehicle

```mermaid
flowchart TB
  subgraph TB4["TB4 Vehicle"]
    P5("<b>P5</b> Vehicle gateway with<br/>download agent<br/>TL7<br/><b>T7, T14</b>")
    DS5[("<b>DS5</b> Local update<br/>storage<br/>TL7")]
    subgraph TB5["TB5 · ED3"]
      P6("<b>P6</b> Vehicle security<br/>module (TEE)<br/>TL8<br/><b>T8</b>")
      DS7[("<b>DS7</b> Trust anchor and<br/>pre-stored certificates<br/>TL8")]
    end
    P7("<b>P7</b> Installation agent<br/>(diagnostic client)<br/>TL7<br/><b>T7</b>")
    DS6[("<b>DS6</b> Installation reports<br/>and security-event log<br/>TL7, TL8 · XP2<br/><b>T11</b>")]
    subgraph TB6["TB6 End nodes"]
      P8("<b>P8</b> Target ECU with<br/>end-node verification<br/>TL9 · ED4<br/><b>T9, T12</b>")
      P8L("<b>P8'</b> Legacy target ECU,<br/>no verification<br/>TL9<br/><b>T13</b>")
    end
  end
  E5["<b>E5</b> Physical attacker or<br/>owner with diagnostic<br/>access<br/>TL11"]
  P5 <-->|"<b>F14</b> key initiation,<br/>decrypt download<br/>instructions"| P6
  P5 -->|"<b>F12</b> validated<br/>package"| DS5
  DS5 -->|"<b>F15</b> package and<br/>installation instructions"| P7
  P6 <-->|"<b>F16</b> decrypt software,<br/>use unlock keys"| P7
  P7 -->|"<b>F17</b> unlock, transfer in<br/>chunks, activation<br/>EP3.2 · XP3<br/><b>T9</b>"| P8
  P7 -->|"<b>F17</b>"| P8L
  P8 -->|"<b>F18</b> version<br/>readout, status"| P7
  P7 -->|"<b>F19</b> signed report,<br/>events<br/><b>T11</b>"| DS6
  E5 -.->|"<b>F21</b> physical or<br/>diagnostic access<br/>crosses TB7 · EP3.1<br/><b>T8</b>"| P8
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class E5 ent
  class P5,P6,P7,P8,P8L proc
  class DS5,DS6,DS7 store
  class TB4,TB5,TB6 tb
```

*What happens after the package arrives. [F14](#f14) and [F16](#f16) are authenticated calls, and the keys are used inside the security module without leaving it. [T9](threats.md#t9) is drawn on [F17](#f17) because the protections of the target are lowered only while an installation runs. [TB7](system-model.md#tb7), the physical and diagnostic surface, is crossed by [F21](#f21) only. [ED4](system-model.md#ed4), secure boot and signature checks, is present on [P8](#p8) and absent from [P8'](#p8-legacy). The log can also be read through the diagnostic interface ([XP2](system-model.md#xp2), [EP3.1](system-model.md#ep3-1)).*

[M29](mitigations.md#m29) and [M30](mitigations.md#m30) are process frameworks and are not placed in the diagram.

### Elements

| ID | Element | Role in the model | Stage | Trust level | External dependency |
| --- | --- | --- | --- | --- | --- |
| <a id="e1"></a>E1 | Software suppliers and OEM developers | Provide third-party and in-house code | A1 | [TL3](system-model.md#tl3) | |
| <a id="e2"></a>E2 | Certificate authority and revocation-status service | Issues certificates and says which are revoked; trusted by assumption | A1 and A2 | | [ED1](system-model.md#ed1) |
| <a id="e3"></a>E3 | Fleet operator (campaign console) | Starts update campaigns | A2 | [TL10](system-model.md#tl10) | |
| <a id="e4"></a>E4 | External download or diagnostic tool (workshop) | Alternative to the download over the air | A3 | [TL6](system-model.md#tl6) | |
| <a id="e5"></a>E5 | Physical attacker or owner with diagnostic access (OBD-II, debug port, bus) | Way in of the attacker, not an element to protect | A5 | [TL11](system-model.md#tl11) | |
| <a id="p1"></a>P1 | Build and release pipeline | Produces the release artifact | A1 | [TL1](system-model.md#tl1) | |
| <a id="p2"></a>P2 | Signing service | Signs the release, the layers of the package and requests | A1 | [TL1](system-model.md#tl1) | |
| <a id="p3"></a>P3 | Version and release-list service | Builds the signed software list for each vehicle | A1 | [TL1](system-model.md#tl1) | |
| <a id="p4"></a>P4 | Update orchestration services: request queue ([P4.1](#p4-1)), download-instruction service ([P4.2](#p4-2)), installation-instruction service ([P4.3](#p4-3)) and key service ([P4.4](#p4-4)) | Prepare the package for one vehicle; each service has its own keys | A2 | [TL1](system-model.md#tl1) | [ED5](system-model.md#ed5), [ED6](system-model.md#ed6) |
| <a id="p5"></a>P5 | Vehicle gateway or telematics unit with download agent (OTA master) | Requests, downloads and validates the package | A3, vehicle side | [TL7](system-model.md#tl7) | |
| <a id="p6"></a>P6 | Vehicle security module (TEE) | Holds the vehicle-unique decryption key and uses it on authenticated calls | A4 | [TL8](system-model.md#tl8) | [ED3](system-model.md#ed3) |
| <a id="p7"></a>P7 | Installation agent (diagnostic client) | Runs the installation on the target ECUs | A5 | [TL7](system-model.md#tl7) | |
| <a id="p8"></a>P8 | Target ECU (bootloader with end-node verification) | Validates the software again and installs it | A5 | [TL9](system-model.md#tl9) | [ED4](system-model.md#ed4) |
| <a id="p8-legacy"></a>P8' | Legacy target ECU (no end-node verification) | Installs what it receives | A5 | [TL9](system-model.md#tl9) | |
| <a id="ds1"></a>DS1 | Source and component repository | Holds code before the build | A1 | [TL1](system-model.md#tl1), [TL2](system-model.md#tl2), [TL3](system-model.md#tl3) | |
| <a id="ds2"></a>DS2 | Producer key store (hardware-protected) | Holds signing keys and wrapped vehicle keys | A1 and A2 | [TL1](system-model.md#tl1), [TL2](system-model.md#tl2) | [ED2](system-model.md#ed2) |
| <a id="ds3"></a>DS3 | Vehicle configuration and version database | Holds what each vehicle has and may receive | A2 | [TL1](system-model.md#tl1) | |
| <a id="ds4"></a>DS4 | Update package repository (cloud storage, workshop drive) | Passive storage, not trusted for confidentiality | A2 | [TL4](system-model.md#tl4) | [ED5](system-model.md#ed5) |
| <a id="ds5"></a>DS5 | Local update storage in the vehicle | Holds the package before installation | A3, vehicle side | [TL7](system-model.md#tl7) | |
| <a id="ds6"></a>DS6 | Installation reports and security-event log | Record of installations and security events | A5 | [TL7](system-model.md#tl7), [TL8](system-model.md#tl8) | |
| <a id="ds7"></a>DS7 | Trust anchor and pre-stored certificates | Root of the checks in the vehicle; inside [TB5](system-model.md#tb5) with [P6](#p6) | A4 | [TL8](system-model.md#tl8) | [ED3](system-model.md#ed3) |

<a id="p4-1"></a><a id="p4-2"></a><a id="p4-3"></a><a id="p4-4"></a>The four services of [P4](#p4) are the names used in this folder for parts that [S37](../../studies.md#s37) describes as separate entities.

### Flows

| ID | From and to | What flows | Entry or exit point | Boundary crossed |
| --- | --- | --- | --- | --- |
| <a id="f1"></a>F1 | [E1](#e1) to [DS1](#ds1) | Source code and third-party components | [EP5](system-model.md#ep5) | [TB1](system-model.md#tb1) |
| <a id="f2"></a>F2 | [DS1](#ds1) to [P1](#p1) | Source for the build | | |
| <a id="f3"></a>F3 | [P1](#p1) to [P2](#p2) | Release artifact and signing request | | [TB2](system-model.md#tb2) |
| <a id="f4"></a>F4 | [DS2](#ds2) to [P2](#p2) and to [P4](#p4) ([P4.4](#p4-4)) | Signing keys and wrapped vehicle keys (use of keys, not export) | | [TB2](system-model.md#tb2) |
| <a id="f5"></a>F5 | [P2](#p2) to [P3](#p3) | Signed release | | [TB2](system-model.md#tb2) |
| <a id="f6"></a>F6 | [E3](#e3) to [P4](#p4) ([P4.1](#p4-1)) | Campaign or update request | [EP4](system-model.md#ep4) | [TB2](system-model.md#tb2) |
| <a id="f7"></a>F7 | [P5](#p5) to [P4](#p4) ([P4.1](#p4-1)) | Update request with the signed software readout of the vehicle | [EP1](system-model.md#ep1), [EP4](system-model.md#ep4), [XP1](system-model.md#xp1) | [TB2](system-model.md#tb2), [TB4](system-model.md#tb4) |
| <a id="f8"></a>F8 | [P4](#p4) and [P3](#p3), [P3](#p3) and [DS3](#ds3), both ways | Version query and signed software list | | [TB2](system-model.md#tb2) |
| <a id="f9"></a>F9 | [P4](#p4) ([P4.2](#p4-2)) to [DS4](#ds4) | Vehicle-unique update package, each layer signed and encrypted at its source | [XP4](system-model.md#xp4) | [TB2](system-model.md#tb2), [TB3](system-model.md#tb3) |
| <a id="f10"></a>F10 | [DS4](#ds4) to [P5](#p5) | Download of the package (by signed URL) and of the software files, over cellular or Wi-Fi | [EP1](system-model.md#ep1) | [TB3](system-model.md#tb3), [TB4](system-model.md#tb4) |
| <a id="f11"></a>F11 | [E4](#e4) to [DS5](#ds5) | Package pushed by an external tool (mutually authenticated) | [EP2](system-model.md#ep2) | [TB4](system-model.md#tb4) |
| <a id="f12"></a>F12 | [P5](#p5) to [DS5](#ds5) | Validated package | | |
| <a id="f13"></a>F13 | [E2](#e2) to [P5](#p5) and to [P6](#p6) | Certificate and revocation status | [EP6](system-model.md#ep6) | [TB4](system-model.md#tb4), [TB5](system-model.md#tb5) |
| <a id="f14"></a>F14 | [P5](#p5) and [P6](#p6), both ways | Key initiation and decryption of the download instructions (authenticated calls) | | [TB5](system-model.md#tb5) |
| <a id="f15"></a>F15 | [DS5](#ds5) to [P7](#p7) | Package and installation instructions | | |
| <a id="f16"></a>F16 | [P7](#p7) and [P6](#p6), both ways | Decryption of the software and use of the unlock keys (authenticated calls) | | [TB5](system-model.md#tb5) |
| <a id="f17"></a>F17 | [P7](#p7) to [P8](#p8) and to [P8'](#p8-legacy) | Diagnostic unlock, transfer in chunks and activation, over the in-vehicle bus | [EP3.2](system-model.md#ep3-2), [XP3](system-model.md#xp3) | [TB6](system-model.md#tb6) |
| <a id="f18"></a>F18 | [P8](#p8) to [P7](#p7) | Readout of the software version, and status | | [TB6](system-model.md#tb6) |
| <a id="f19"></a>F19 | [P7](#p7) to [DS6](#ds6) | Signed installation report and events | | |
| <a id="f20"></a>F20 | [DS6](#ds6) to [P4](#p4) ([P4.1](#p4-1)) | Report and full software readout to the backend | [XP1](system-model.md#xp1) | [TB2](system-model.md#tb2), [TB4](system-model.md#tb4) |
| <a id="f21"></a>F21 | [E5](#e5) to [P8](#p8) | Physical or diagnostic access | [EP3.1](system-model.md#ep3-1) | [TB7](system-model.md#tb7) |

The threats to each element and flow, by category, are in the [STRIDE table](threats.md#stride-per-element).

### Where each threat is drawn

Only the main places of each threat are marked in the diagrams.

| Threat | Drawn on | Mitigations beside it |
| --- | --- | --- |
| [T1](threats.md#t1) | [P4](#p4) (one service), [P3](#p3), [DS3](#ds3) | [M1](mitigations.md#m1), [M2](mitigations.md#m2), [M3](mitigations.md#m3), [M6](mitigations.md#m6), [M7](mitigations.md#m7), [M8](mitigations.md#m8), [M9](mitigations.md#m9), [M17](mitigations.md#m17) |
| [T2](threats.md#t2) | [P4](#p4) (several services together) | [M2](mitigations.md#m2), [M6](mitigations.md#m6), [M7](mitigations.md#m7), [M8](mitigations.md#m8), [M9](mitigations.md#m9) |
| [T3](threats.md#t3) | [P2](#p2), [DS2](#ds2), [F4](#f4) | [M3](mitigations.md#m3), [M6](mitigations.md#m6), [M10](mitigations.md#m10), [M11](mitigations.md#m11), [M12](mitigations.md#m12), [M13](mitigations.md#m13), [M17](mitigations.md#m17) |
| [T4](threats.md#t4) | [P1](#p1), [DS1](#ds1), [F1](#f1), [F2](#f2) | [M27](mitigations.md#m27), [M28](mitigations.md#m28) |
| [T5](threats.md#t5) | [F9](#f9), [F10](#f10) (download instructions), [F11](#f11), [E4](#e4) | [M1](mitigations.md#m1), [M13](mitigations.md#m13), [M16](mitigations.md#m16), [M25](mitigations.md#m25) |
| [T6](threats.md#t6) | [F7](#f7), [F10](#f10), [F20](#f20) | [M1](mitigations.md#m1), [M12](mitigations.md#m12), [M18](mitigations.md#m18) (freeze only), [M24](mitigations.md#m24) |
| [T7](threats.md#t7) | [P5](#p5), [P7](#p7) | [M4](mitigations.md#m4), [M5](mitigations.md#m5), [M6](mitigations.md#m6), [M16](mitigations.md#m16) |
| [T8](threats.md#t8) | [P6](#p6) ([TB5](system-model.md#tb5)), [F21](#f21) ([TB7](system-model.md#tb7)) | [M4](mitigations.md#m4), [M5](mitigations.md#m5), [M6](mitigations.md#m6), [M11](mitigations.md#m11), [M13](mitigations.md#m13) |
| [T9](threats.md#t9) | [P8](#p8), [F17](#f17) (while protections are lowered) | [M15](mitigations.md#m15) |
| [T10](threats.md#t10) | [P4](#p4), [DS4](#ds4), [F10](#f10) | [M3](mitigations.md#m3), [M21](mitigations.md#m21), [M22](mitigations.md#m22), [M23](mitigations.md#m23) |
| [T11](threats.md#t11) | [DS6](#ds6), [F19](#f19), [F20](#f20) | [M14](mitigations.md#m14) |
| [T12](threats.md#t12) | [P1](#p1) (build host), [DS4](#ds4) (stored data), [P8](#p8) (hardware) | [M19](mitigations.md#m19), [M20](mitigations.md#m20) |
| [T13](threats.md#t13) | [P8'](#p8-legacy) | none; [S37](../../studies.md#s37) accepts the risk |
| [T14](threats.md#t14) | [E3](#e3), [E4](#e4), [P4](#p4), [P5](#p5) | [M11](mitigations.md#m11), [M13](mitigations.md#m13), [M25](mitigations.md#m25), [M26](mitigations.md#m26) |
| [T15](threats.md#t15) | [DS1](#ds1), [DS4](#ds4), [F9](#f9), [F10](#f10) | [M1](mitigations.md#m1), [M4](mitigations.md#m4), [M27](mitigations.md#m27) |

## Diagram 2: STRIDE categories covered by each stage

This map is an image, because Mermaid has no heat maps. The table below it holds the same data. It counts the threats of the five stages, not only those of this folder. The tags are the classification of this review.

![Heat map with one row for each STRIDE category and one column for each stage, a column of totals and a column for the cross-stage threats. Tampering is the darkest row, with 46 threats, followed by spoofing with 28. Repudiation is the lightest, with 9. One cell is hatched because it has no threat: information disclosure in stage A5.](images/REF-D2.svg)

*Coverage of the STRIDE categories by stage, counted from the tags of the 84 threats of the five stages. Each cell gives the number of threats and their identifiers, which are local to the stage of the column. A threat with several tags counts once in each row. A1 has 15 threats, but one of them ([A1-T11](../a1-production-release/threats.md#t11), an exposure window without an attacker) has no tag. The shading follows the number of threats, also in the columns of totals and of cross-stage threats: light for 1 or 2, medium for 3 to 5, dark for 6 or more. The hatched cell has no threat; every other cell has at least one. The last column lists the threats of this folder for comparison, and they are not part of the total.*

| STRIDE category | A1 Production and release | A2 Backend and distribution | A3 Delivery path | A4 Device identity | A5 Installation and recovery | Total A1 to A5 | Cross-stage threats (this folder) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S Spoofing | **3**: [T1](../a1-production-release/threats.md#t1), [T4](../a1-production-release/threats.md#t4), [T7](../a1-production-release/threats.md#t7) | **6**: [T1](../a2-backend-distribution/threats.md#t1), [T4](../a2-backend-distribution/threats.md#t4), [T8](../a2-backend-distribution/threats.md#t8), [T10](../a2-backend-distribution/threats.md#t10), [T12](../a2-backend-distribution/threats.md#t12), [T15](../a2-backend-distribution/threats.md#t15) | **8**: [T1](../a3-delivery-path/threats.md#t1), [T4](../a3-delivery-path/threats.md#t4), [T6](../a3-delivery-path/threats.md#t6), [T8](../a3-delivery-path/threats.md#t8), [T10](../a3-delivery-path/threats.md#t10), [T14](../a3-delivery-path/threats.md#t14), [T16](../a3-delivery-path/threats.md#t16), [T17](../a3-delivery-path/threats.md#t17) | **9**: [T1](../a4-device-identity-attestation/threats.md#t1), [T2](../a4-device-identity-attestation/threats.md#t2), [T3](../a4-device-identity-attestation/threats.md#t3), [T9](../a4-device-identity-attestation/threats.md#t9), [T15](../a4-device-identity-attestation/threats.md#t15), [T16](../a4-device-identity-attestation/threats.md#t16), [T17](../a4-device-identity-attestation/threats.md#t17), [T18](../a4-device-identity-attestation/threats.md#t18), [T19](../a4-device-identity-attestation/threats.md#t19) | **2**: [T5](../a5-installation-recovery/threats.md#t5), [T11](../a5-installation-recovery/threats.md#t11) | **28** | **2**: [T3](threats.md#t3), [T14](threats.md#t14) |
| T Tampering | **10**: [T1](../a1-production-release/threats.md#t1), [T2](../a1-production-release/threats.md#t2), [T3](../a1-production-release/threats.md#t3), [T5](../a1-production-release/threats.md#t5), [T8](../a1-production-release/threats.md#t8), [T9](../a1-production-release/threats.md#t9), [T10](../a1-production-release/threats.md#t10), [T12](../a1-production-release/threats.md#t12), [T13](../a1-production-release/threats.md#t13), [T14](../a1-production-release/threats.md#t14) | **12**: [T1](../a2-backend-distribution/threats.md#t1), [T2](../a2-backend-distribution/threats.md#t2), [T3](../a2-backend-distribution/threats.md#t3), [T4](../a2-backend-distribution/threats.md#t4), [T5](../a2-backend-distribution/threats.md#t5), [T6](../a2-backend-distribution/threats.md#t6), [T9](../a2-backend-distribution/threats.md#t9), [T10](../a2-backend-distribution/threats.md#t10), [T11](../a2-backend-distribution/threats.md#t11), [T12](../a2-backend-distribution/threats.md#t12), [T15](../a2-backend-distribution/threats.md#t15), [T17](../a2-backend-distribution/threats.md#t17) | **7**: [T1](../a3-delivery-path/threats.md#t1), [T4](../a3-delivery-path/threats.md#t4), [T6](../a3-delivery-path/threats.md#t6), [T8](../a3-delivery-path/threats.md#t8), [T9](../a3-delivery-path/threats.md#t9), [T12](../a3-delivery-path/threats.md#t12), [T19](../a3-delivery-path/threats.md#t19) | **9**: [T3](../a4-device-identity-attestation/threats.md#t3), [T4](../a4-device-identity-attestation/threats.md#t4), [T5](../a4-device-identity-attestation/threats.md#t5), [T7](../a4-device-identity-attestation/threats.md#t7), [T9](../a4-device-identity-attestation/threats.md#t9), [T10](../a4-device-identity-attestation/threats.md#t10), [T15](../a4-device-identity-attestation/threats.md#t15), [T17](../a4-device-identity-attestation/threats.md#t17), [T18](../a4-device-identity-attestation/threats.md#t18) | **8**: [T1](../a5-installation-recovery/threats.md#t1), [T5](../a5-installation-recovery/threats.md#t5), [T6](../a5-installation-recovery/threats.md#t6), [T7](../a5-installation-recovery/threats.md#t7), [T9](../a5-installation-recovery/threats.md#t9), [T10](../a5-installation-recovery/threats.md#t10), [T11](../a5-installation-recovery/threats.md#t11), [T12](../a5-installation-recovery/threats.md#t12) | **46** | **11**: [T1](threats.md#t1), [T2](threats.md#t2), [T4](threats.md#t4), [T5](threats.md#t5), [T6](threats.md#t6), [T7](threats.md#t7), [T8](threats.md#t8), [T9](threats.md#t9), [T11](threats.md#t11), [T12](threats.md#t12), [T13](threats.md#t13) |
| R Repudiation | **4**: [T5](../a1-production-release/threats.md#t5), [T6](../a1-production-release/threats.md#t6), [T10](../a1-production-release/threats.md#t10), [T15](../a1-production-release/threats.md#t15) | **1**: [T18](../a2-backend-distribution/threats.md#t18) | **1**: [T19](../a3-delivery-path/threats.md#t19) | **2**: [T7](../a4-device-identity-attestation/threats.md#t7), [T9](../a4-device-identity-attestation/threats.md#t9) | **1**: [T10](../a5-installation-recovery/threats.md#t10) | **9** | **1**: [T11](threats.md#t11) |
| I Information disclosure | **1**: [T4](../a1-production-release/threats.md#t4) | **5**: [T1](../a2-backend-distribution/threats.md#t1), [T14](../a2-backend-distribution/threats.md#t14), [T15](../a2-backend-distribution/threats.md#t15), [T17](../a2-backend-distribution/threats.md#t17), [T19](../a2-backend-distribution/threats.md#t19) | **10**: [T2](../a3-delivery-path/threats.md#t2), [T3](../a3-delivery-path/threats.md#t3), [T4](../a3-delivery-path/threats.md#t4), [T5](../a3-delivery-path/threats.md#t5), [T11](../a3-delivery-path/threats.md#t11), [T12](../a3-delivery-path/threats.md#t12), [T14](../a3-delivery-path/threats.md#t14), [T16](../a3-delivery-path/threats.md#t16), [T17](../a3-delivery-path/threats.md#t17), [T18](../a3-delivery-path/threats.md#t18) | **8**: [T2](../a4-device-identity-attestation/threats.md#t2), [T5](../a4-device-identity-attestation/threats.md#t5), [T6](../a4-device-identity-attestation/threats.md#t6), [T8](../a4-device-identity-attestation/threats.md#t8), [T11](../a4-device-identity-attestation/threats.md#t11), [T13](../a4-device-identity-attestation/threats.md#t13), [T14](../a4-device-identity-attestation/threats.md#t14), [T16](../a4-device-identity-attestation/threats.md#t16) | 0 | **24** | **5**: [T2](threats.md#t2), [T3](threats.md#t3), [T6](threats.md#t6), [T8](threats.md#t8), [T15](threats.md#t15) |
| D Denial of service | **2**: [T10](../a1-production-release/threats.md#t10), [T12](../a1-production-release/threats.md#t12) | **7**: [T7](../a2-backend-distribution/threats.md#t7), [T9](../a2-backend-distribution/threats.md#t9), [T10](../a2-backend-distribution/threats.md#t10), [T12](../a2-backend-distribution/threats.md#t12), [T13](../a2-backend-distribution/threats.md#t13), [T16](../a2-backend-distribution/threats.md#t16), [T17](../a2-backend-distribution/threats.md#t17) | **4**: [T7](../a3-delivery-path/threats.md#t7), [T12](../a3-delivery-path/threats.md#t12), [T13](../a3-delivery-path/threats.md#t13), [T15](../a3-delivery-path/threats.md#t15) | **3**: [T6](../a4-device-identity-attestation/threats.md#t6), [T12](../a4-device-identity-attestation/threats.md#t12), [T19](../a4-device-identity-attestation/threats.md#t19) | **6**: [T2](../a5-installation-recovery/threats.md#t2), [T3](../a5-installation-recovery/threats.md#t3), [T4](../a5-installation-recovery/threats.md#t4), [T6](../a5-installation-recovery/threats.md#t6), [T8](../a5-installation-recovery/threats.md#t8), [T9](../a5-installation-recovery/threats.md#t9) | **22** | **5**: [T1](threats.md#t1), [T5](threats.md#t5), [T6](threats.md#t6), [T7](threats.md#t7), [T10](threats.md#t10) |
| E Elevation of privilege | **2**: [T1](../a1-production-release/threats.md#t1), [T3](../a1-production-release/threats.md#t3) | **6**: [T1](../a2-backend-distribution/threats.md#t1), [T2](../a2-backend-distribution/threats.md#t2), [T4](../a2-backend-distribution/threats.md#t4), [T8](../a2-backend-distribution/threats.md#t8), [T15](../a2-backend-distribution/threats.md#t15), [T17](../a2-backend-distribution/threats.md#t17) | **3**: [T12](../a3-delivery-path/threats.md#t12), [T14](../a3-delivery-path/threats.md#t14), [T17](../a3-delivery-path/threats.md#t17) | **8**: [T4](../a4-device-identity-attestation/threats.md#t4), [T7](../a4-device-identity-attestation/threats.md#t7), [T8](../a4-device-identity-attestation/threats.md#t8), [T9](../a4-device-identity-attestation/threats.md#t9), [T10](../a4-device-identity-attestation/threats.md#t10), [T11](../a4-device-identity-attestation/threats.md#t11), [T17](../a4-device-identity-attestation/threats.md#t17), [T18](../a4-device-identity-attestation/threats.md#t18) | **2**: [T7](../a5-installation-recovery/threats.md#t7), [T12](../a5-installation-recovery/threats.md#t12) | **21** | **6**: [T2](threats.md#t2), [T3](threats.md#t3), [T7](threats.md#t7), [T8](threats.md#t8), [T9](threats.md#t9), [T13](threats.md#t13) |
| Attacker capabilities, with the number of threats | KEY 11, BACK 5, NET 1, INT 1 | BACK 11, INT 10, NET 6, KEY 5 | NET 14, INT 8, DEV 7, KEY 1, BACK 1 | DEV 12, NET 11, INT 9, BACK 7, KEY 6 | INT 6, DEV 6, NET 5, KEY 2, BACK 2 | not counted | not counted |
| Threats with a STRIDE tag, of all threats | 14 of 15 | 19 of 19 | 19 of 19 | 19 of 19 | 12 of 12 | 83 of 84 | 15 of 15 |

A threat with several capabilities counts once for each. Four threats of A5 also have accidental causes ([A5-T2](../a5-installation-recovery/threats.md#t2), [A5-T3](../a5-installation-recovery/threats.md#t3), [A5-T4](../a5-installation-recovery/threats.md#t4), [A5-T9](../a5-installation-recovery/threats.md#t9)), and [A1-T11](../a1-production-release/threats.md#t11) and [A2-T16](../a2-backend-distribution/threats.md#t16) have no attacker.

**What it shows.**

- Tampering is the category with the most threats (46) and is present in every stage. Spoofing (28), information disclosure (24), denial of service (22) and elevation of privilege (21) follow.
- Repudiation is the thinnest (9). A1 carries 4 of them: misuse by insiders, unrecorded signing, misbehavior of the log and anonymous signers. A2, A3 and A5 carry one each, and A4 two.
- Information disclosure is absent at installation, because no primary study of A5 considers it, and A5 lists it as a gap. A1 carries only one such threat, the theft of a key.
- Spoofing is thin at the two ends (A1: 3, A5: 2) and heavy in the middle (A2: 6, A3: 8, A4: 9).
- Elevation of privilege is concentrated in A4 (8), and thin in A1 and A5 (2 each).
- The cross-stage threats of this folder carry repudiation only once ([T11](threats.md#t11)), which matches the view of the stages. They carry spoofing only twice ([T3](threats.md#t3), [T14](threats.md#t14)), although it is the second most frequent tag in the stages, so the two studies under-represent it.

## Diagram 3: which barrier stops which compromise

The central argument of the reference architecture is defense in depth: a forged or unauthorized update must pass a chain of independent barriers. The diagram shows where each compromise is stopped, and where the chain ends. It is the argument behind [REF-R03](requirements.md#ref-r03) and behind the threats [T1](threats.md#t1), [T2](threats.md#t2), [T5](threats.md#t5), [T7](threats.md#t7), [T8](threats.md#t8) and [T13](threats.md#t13).

**Legend.** Green box, solid border: a barrier (B) that prevents. White box, dashed amber border: a barrier that only detects, after the fact. Gray arrows: the order in which an update meets the barriers. Pink box: a compromise scenario (a1 to a6). Red arrow: leads to the barrier that stops the scenario, and its label says which barriers the scenario gets past. The darker red arrow is the scenario that no barrier stops. All barriers are designs on paper.

```mermaid
flowchart TB
  a1["<b>a1</b> · T1<br/>One producer entity<br/>compromised"]
  a4["<b>a4</b> · T5, T7<br/>Download or installation<br/>agent compromised"]
  a2["<b>a2</b> · T2<br/>Download- and installation-<br/>instruction services<br/>compromised together"]
  a3["<b>a3</b> · T2<br/>As a2, plus the key service:<br/>keys leak, signed list<br/>no longer enforced"]
  a5["<b>a5</b> · T8<br/>Security module<br/>compromised (physical)"]
  a6["<b>a6</b> · T13<br/>As a3 or a5, against<br/>a legacy ECU"]
    B1["<b>B1</b> Separate<br/>producer entities<br/>M2"]
    B2["<b>B2</b> Package<br/>validated layer<br/>by layer<br/>M1"]
    B3["<b>B3</b> Check<br/>against the<br/>signed list<br/>M7"]
    B4["<b>B4</b> Security<br/>module does not<br/>expose keys<br/>M4"]
    B5["<b>B5</b> End-node<br/>verification<br/>M6"]
    B6["<b>B6</b> Readout<br/>and signed<br/>report<br/>M8, M9, M14"]
    B1 --> B2 --> B3 --> B4 --> B5 --> B6
  LEG["Legacy ECU<br/>without B5"]
  a1 -->|"past B1"| B2
  a4 -->|"starts after B2"| B4
  a2 -->|"past B1 to B4"| B5
  a3 -->|"past B1 to B4"| B5
  a5 -->|"past B4"| B5
  a6 ==>|"past B1 to B4"| LEG
  LEG -.->|"detected<br/>afterwards only"| B6
  linkStyle 0,1,2,3,4 stroke:#999999,stroke-width:2px
  linkStyle 5,6,7,8,9 stroke:#c0392b,stroke-width:2px
  linkStyle 10 stroke:#7b241c,stroke-width:4px
  linkStyle 11 stroke:#b9770e,stroke-width:2px
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,stroke-width:2px,color:#000
  classDef det fill:#ffffff,stroke:#b9770e,stroke-width:2px,stroke-dasharray:5 3,color:#000
  classDef open fill:#f5b7b1,stroke:#7b241c,stroke-width:3px,stroke-dasharray:5 3,color:#000
  class a1,a2,a3,a4,a5,a6 atk
  class B1,B2,B3,B4,B5 def
  class B6 det
  class LEG open
```

*Defense in depth in the reference architecture. Each scenario stops at the first barrier that blocks it. Every scenario that gets past the producer side, except a4, ends at the check of the end node. Legacy ECUs without that check are reached, and the compromise is only detected afterwards. The target of all scenarios is the safety-relevant functions of the vehicle ([AS10](system-model.md#as10)).*

| Barrier | What it does | Mitigation | Stage | Effect |
| --- | --- | --- | --- | --- |
| B1 | Separate producer entities, each with its own keys | [M2](mitigations.md#m2) | A1, A2 | Prevents |
| B2 | Package validated as a whole and layer by layer at the vehicle | [M1](mitigations.md#m1) | A3, A4 | Prevents |
| B3 | Consistency check against the signed software list before installation, with an automatic block on a deviation. [S37](../../studies.md#s37) only warns; the block is a requirement of this review ([REF-R10](requirements.md#ref-r10)) | [M7](mitigations.md#m7) | A4, A5 | Prevents |
| B4 | The security module uses keys only for authenticated calls and does not expose them | [M4](mitigations.md#m4) | A4 | Prevents |
| B5 | End-node verification with a second, different key, plus secure boot | [M6](mitigations.md#m6) | A5 | Prevents |
| B6 | Software readout after installation and signed report, followed by further updates from a redundant system | [M8](mitigations.md#m8), [M9](mitigations.md#m9), [M14](mitigations.md#m14) | A5 | Detects, then recovers |

| Scenario | Threat | Gets past | Stops at |
| --- | --- | --- | --- |
| a1: one producer entity compromised | [T1](threats.md#t1) | B1 | B2 (invalid signature or mismatch). If the entity is the key service, its leaked keys and physical access lead to B5, as in a3 |
| a2: download- and installation-instruction services compromised together | [T2](threats.md#t2) | B1 to B4: the attacker unlocks ECUs with authentic data and then leaves the normal installation flow | B5; also detected at B6 |
| a3: as a2, plus the key service, so that keys leak and the signed list is no longer enforced | [T2](threats.md#t2) | B1 to B4 | B5, reached with physical access; also detected at B6 |
| a4: in-vehicle download or installation agent compromised | [T5](threats.md#t5), [T7](threats.md#t7) | None; it starts after B2 | B4 |
| a5: security module compromised, with physical access | [T8](threats.md#t8) | B4 | B5, for one vehicle only; also detected at B6 |
| a6: legacy ECU | [T13](threats.md#t13) | B1 to B4, as in a3 or a5 | Nothing: these ECUs have no B5. B6 detects it afterwards |
