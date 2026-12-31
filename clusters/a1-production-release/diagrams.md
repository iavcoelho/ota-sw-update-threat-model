# Diagrams

This file shows the threat model of the stage in three views: how a release moves and where trust changes (diagram 1), when each control acts (diagram 2), and which mitigation answers which threat (diagram 3). Dense diagrams are split into parts, which together show everything. [Back to the stage overview](README.md).

**Abbreviations.** CI/CD: continuous integration and continuous delivery, the automated chain that builds and publishes software. SBOM: software bill of materials, the list of components inside a piece of software.

The diagrams show only what the primary studies ground. Parts of other stages (transport, devices, installation) appear only in gray at the edge. Threats (T) are explained in [threats.md](threats.md), mitigations (M) in [mitigations.md](mitigations.md), and the other identifiers in [system-model.md](system-model.md).

## Diagram 1: Data-flow diagram of the release stage

It shows how a release moves from a source change to a signed, logged and assessed bundle that is handed to distribution, which parties are trusted, and where every threat and mitigation attaches. The notation is that of a level-1 data-flow diagram as recommended by OWASP, the Open Worldwide Application Security Project.

**Legend**

| Mark | Meaning |
| --- | --- |
| Blue rectangle | External entity (E), or an external service |
| White rounded box | Process (P) |
| Yellow cylinder | Data store (DS) |
| Gray box | Run by a separate party that may be compromised ([P6](#p6)), or part of another stage ([E6](#e6)) |
| Arrow | Data flow (F) |
| Dashed red frame | Trust boundary (TB) |
| Dashed gray frame | Edge of this stage ([TB6](system-model.md#tb6)) |
| Dashed red box or red arrow | What an attacker adds or leaves out |
| "T3 / M10" on an arrow | Threats on that flow, then the mitigations placed there |

### Overview

The arrows carry only their number; the [table of flows](#data-flows) names them.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8, "subGraphTitleMargin": {"top": 4, "bottom": 14}}}}%%
flowchart TB
  E5["<b>E5</b> Vulnerability<br/>sources"]
  DS6[("<b>DS6</b> Published<br/>verification key")]
  E2["<b>E2</b> Component<br/>suppliers"]
  E4["<b>E4</b> Log monitors<br/>and auditors"]
  subgraph TB3["TB3 External assessor"]
    E3["<b>E3</b> Assessment<br/>service"]
    DS3[("<b>DS3</b> Assessment<br/>repository")]
    ED2["<b>ED2</b> Certificate-<br/>status service"]
  end
  subgraph TB1["TB1 Release authority"]
    E1["<b>E1</b> Developer or<br/>integrator"]
    DS1[("<b>DS1</b> Source<br/>repository")]
    P1("<b>P1</b> Build<br/>pipeline")
    subgraph TB2["TB2 Signing zone"]
      DS2[("<b>DS2</b> Signing-<br/>key store")]
      P2("<b>P2</b> Sign and<br/>package")
    end
    P4("<b>P4</b> Release<br/>gate")
    DS5[("<b>DS5</b> Release and<br/>audit records")]
    P5("<b>P5</b> Status checker<br/>and notifier")
  end
  subgraph TB4["TB4 Log operator"]
    P3("<b>P3</b> Transparency<br/>log service")
    DS4[("<b>DS4</b> Append-<br/>only log")]
  end
  subgraph TB5["TB5 Distribution"]
    P6("<b>P6</b> Distribution<br/>server")
  end
  subgraph TB6["TB6 Other stages"]
    E6["<b>E6</b> Device<br/>fleet"]
  end
  E1 -->|F1| DS1
  E2 -->|F2| DS1
  DS1 -->|F3| P1
  P1 -->|F4| P2
  DS2 -->|F5| P2
  P2 -->|F6| E3
  E3 -->|F7| DS3
  E5 -->|F8| E3
  P2 -->|F9| P3
  P3 -->|F10| DS4
  P3 -->|F11| P2
  P2 -->|F12| P4
  DS3 -->|F13| P4
  P4 -->|F14| P6
  P4 -->|F15| DS5
  DS4 -->|F16| E4
  E4 -->|F17| E1
  DS3 -->|F18| P5
  P5 -->|F19| E1
  P6 -->|F20| E1
  E1 -->|F21| DS2
  P6 -->|F22| E6
  DS6 --->|F23| E6
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef out fill:#e5e7e9,stroke:#777,color:#000
  classDef bad fill:#fde2e1,stroke:#c0392b,stroke-dasharray:4 3,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-dasharray:6 4
  classDef edge fill:none,stroke:#999,stroke-dasharray:6 4
  class E1,E2,E3,E4,E5,ED2 ent
  class P1,P2,P3,P4,P5 proc
  class DS1,DS2,DS3,DS4,DS5,DS6 store
  class E6,P6 out
  class TB1,TB2,TB3,TB4,TB5 tb
  class TB6 edge
```

*Level-1 data-flow diagram of software production and release. Every primary study trusts the release authority, and none mitigates the source and build threats inside its boundary; one study treats the signing key inside it as stealable.*

### Detail: build, sign and log

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8, "subGraphTitleMargin": {"top": 4, "bottom": 14}}}}%%
flowchart TB
  subgraph TB1["TB1 Release authority"]
    E1["<b>E1</b> Developer or integrator"]
    DS1[("<b>DS1</b> Source repository<br/>and components<br/>Threat: T1")]
    P1("<b>P1</b> Build pipeline<br/>Threat: T3")
    subgraph TB2["TB2 Signing zone"]
      DS2[("<b>DS2</b> Signing-key store<br/>Threat: T4<br/>Mitigation: M1")]
      P2("<b>P2</b> Sign and package<br/>Threats: T5, T6, T15")
    end
  end
  E2["<b>E2</b> Component suppliers"]
  NR["No log entry"]
  subgraph TB4["TB4 Log operator"]
    P3("<b>P3</b> Transparency log service<br/>Threat: T10<br/>Mitigation: M2")
    DS4[("<b>DS4</b> Append-only log")]
  end
  E4["<b>E4</b> Log monitors and auditors<br/>Mitigation: M3"]
  E2 -->|"<b>F2</b> component<br/>T2"| DS1
  E1 -->|"<b>F1</b> source change<br/>T1"| DS1
  DS1 -->|"<b>F3</b> checkout<br/>T1"| P1
  P1 -->|"<b>F4</b> built binary<br/>T3 / M10"| P2
  DS2 -->|"<b>F5</b> signing key<br/>T4 / M9"| P2
  P2 -->|"<b>F9</b> signed manifest<br/>M2, M15"| P3
  P3 -->|"<b>F11</b> proof of inclusion<br/>T10 / M4"| P2
  P3 -->|"<b>F10</b> statement"| DS4
  DS4 -->|"<b>F16</b> new entries<br/>M2"| E4
  E4 -->|"<b>F17</b> alert<br/>T12 / M2"| E1
  E1 -->|"<b>F21</b> revoke release,<br/>rotate key<br/>M12"| DS2
  P2 -.->|"signature without F9<br/>T6"| NR
  linkStyle 11 stroke:#c0392b
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef out fill:#e5e7e9,stroke:#777,color:#000
  classDef bad fill:#fde2e1,stroke:#c0392b,stroke-dasharray:4 3,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-dasharray:6 4
  classDef edge fill:none,stroke:#999,stroke-dasharray:6 4
  class E1,E2,E4 ent
  class P1,P2,P3 proc
  class DS1,DS2,DS4 store
  class NR bad
  class TB1,TB2,TB4 tb
```

*From the source change to the signed statement in the log. [T6](threats.md#t6) is a signature that never reaches the log. [T1](threats.md#t1), [T3](threats.md#t3) and [T12](threats.md#t12) have no mitigation: [M10](mitigations.md#m10) only supports an investigation, and [M2](mitigations.md#m2) on [F17](#f17) is the alert that T12 attacks. [F21](#f21) also reaches [P2](#p2).*

### Detail: assess, release and check

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8, "subGraphTitleMargin": {"top": 4, "bottom": 14}}}}%%
flowchart TB
  E5["<b>E5</b> Vulnerability sources"]
  subgraph TB3["TB3 External assessor"]
    E3["<b>E3</b> Assessment service<br/>Mitigation: M5"]
    DS3[("<b>DS3</b> Assessment repository<br/>Exposure window: T11<br/>Mitigation: M6")]
    ED2["<b>ED2</b> Certificate-<br/>status service"]
  end
  subgraph TB1["TB1 Release authority"]
    P2("<b>P2</b> Sign and package")
    P4("<b>P4</b> Release gate<br/>Threats: T5, T14<br/>Mitigations: M8, M14")
    DS5[("<b>DS5</b> Release and<br/>audit records<br/>Threat: T15<br/>Mitigation: M11")]
    P5("<b>P5</b> Status checker<br/>and notifier<br/>Mitigation: M6")
    E1["<b>E1</b> Developer or<br/>integrator<br/>Mitigation: M7"]
  end
  subgraph TB5["TB5 Distribution"]
    P6("<b>P6</b> Distribution<br/>server<br/>Threat: T8")
  end
  G("Unauthorized server<br/>Threat: T7")
  subgraph TB6["TB6 Other stages"]
    E6["<b>E6</b> Device fleet<br/>(checks the proof of inclusion)"]
  end
  DS6[("<b>DS6</b> Published<br/>verification key")]
  E5 -->|"<b>F8</b> announcement<br/>T11"| E3
  P2 -->|"<b>F6</b> package"| E3
  E3 -->|"<b>F7</b> signed result"| DS3
  P2 -->|"<b>F12</b> bundle<br/>T13, T14 / M11"| P4
  DS3 -->|"<b>F13</b> result, status<br/>T13 / M8"| P4
  P4 -->|"<b>F14</b> approved<br/>release<br/>M13"| P6
  P4 -->|"<b>F15</b> record"| DS5
  DS3 -->|"<b>F18</b> revocation,<br/>new result"| P5
  P5 -->|"<b>F19</b> notification<br/>T12 / M6"| E1
  P6 -->|"<b>F20</b> publisher's check<br/>T9"| E1
  P6 -->|"<b>F22</b> release bundle<br/>T9"| E6
  DS6 -->|"<b>F23</b> verification key"| E6
  G -->|"malicious<br/>release<br/>T7"| E6
  linkStyle 12 stroke:#c0392b
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef out fill:#e5e7e9,stroke:#777,color:#000
  classDef bad fill:#fde2e1,stroke:#c0392b,stroke-dasharray:4 3,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-dasharray:6 4
  classDef edge fill:none,stroke:#999,stroke-dasharray:6 4
  class E1,E3,E5,ED2 ent
  class P2,P4,P5 proc
  class DS3,DS5,DS6 store
  class E6,P6 out
  class G bad
  class TB1,TB3,TB5 tb
  class TB6 edge
```

*From the finished package to distribution, and back to the release owner. The gate and the status checker query [ED2](system-model.md#ed2) for the certificate status together with [F13](#f13) and [F18](#f18). [T7](threats.md#t7) uses a server that is not [P6](#p6). In [T9](threats.md#t9), the server sends different content on [F20](#f20) and [F22](#f22). [T11](threats.md#t11) is a window of exposure and not an attack.*

### External entities

| ID | Entity | Notes |
| --- | --- | --- |
| <a id="e1"></a>E1 | Developer / integrator (release owner) | Writes source; owns the release decision; receives alerts; triggers revocation and key rotation. |
| <a id="e2"></a>E2 | Third-party component and module suppliers | Open-source, commercial and supplier modules. |
| <a id="e3"></a>E3 | Independent assessment service | External party that assesses packages and signs results. |
| <a id="e4"></a>E4 | Log monitors and auditors | Watch the log for statements under the publisher's identity, and check log consistency. |
| <a id="e5"></a>E5 | Public vulnerability sources | Announce newly found vulnerabilities. |
| <a id="e6"></a>E6 | Device fleet | Outside this stage. Shown only as the destination of the release and the holder of the verification key. |

### Processes

| ID | Process | Assets and notes |
| --- | --- | --- |
| <a id="p1"></a>P1 | Build pipeline | [AS02](system-model.md#as02) |
| <a id="p2"></a>P2 | Sign and package | Uses [AS03](system-model.md#as03); produces [AS04](system-model.md#as04) (signed manifest) and [AS05](system-model.md#as05) (artifact) |
| <a id="p3"></a>P3 | Transparency log service | [AS07](system-model.md#as07) |
| <a id="p4"></a>P4 | Release gate | Checks integrity and completeness, that the assessed status is unchanged since approval, and the validity and revocation status of the signed assessment result before release ([AS08](system-model.md#as08)) |
| <a id="p5"></a>P5 | Post-release status checker and notifier | Re-evaluates assessment and certificate status; sends notifications ([AS11](system-model.md#as11)) |
| <a id="p6"></a>P6 | Distribution server | [AS09](system-model.md#as09). Run by a separate party and assumed compromisable. |

### Data stores

| ID | Store | Asset |
| --- | --- | --- |
| <a id="ds1"></a>DS1 | Source repository and incorporated components | [AS01](system-model.md#as01) |
| <a id="ds2"></a>DS2 | Signing-key store (secret store or hardware-protected storage) | [AS03](system-model.md#as03) |
| <a id="ds3"></a>DS3 | Assessment repository (signed results and certificates) | [AS08](system-model.md#as08) |
| <a id="ds4"></a>DS4 | Append-only log of signed release statements | [AS07](system-model.md#as07) |
| <a id="ds5"></a>DS5 | Release and audit records | [AS10](system-model.md#as10) |
| <a id="ds6"></a>DS6 | Published verification key / trust anchor | [AS06](system-model.md#as06) |

### Data flows

| ID | From | To | What flows |
| --- | --- | --- | --- |
| <a id="f1"></a>F1 | [E1](#e1) | [DS1](#ds1) | source change (commit) |
| <a id="f2"></a>F2 | [E2](#e2) | [DS1](#ds1) | third-party component / module |
| <a id="f3"></a>F3 | [DS1](#ds1) | [P1](#p1) | checkout at commit |
| <a id="f4"></a>F4 | [P1](#p1) | [P2](#p2) | built binary + commit and build identifier |
| <a id="f5"></a>F5 | [DS2](#ds2) | [P2](#p2) | signing key (available to the signing step only) |
| <a id="f6"></a>F6 | [P2](#p2) | [E3](#e3) | package for assessment |
| <a id="f7"></a>F7 | [E3](#e3) | [DS3](#ds3) | signed assessment result |
| <a id="f8"></a>F8 | [E5](#e5) | [E3](#e3) | new vulnerability announcement |
| <a id="f9"></a>F9 | [P2](#p2) | [P3](#p3) | signed manifest (release statement) |
| <a id="f10"></a>F10 | [P3](#p3) | [DS4](#ds4) | append statement |
| <a id="f11"></a>F11 | [P3](#p3) | [P2](#p2) | signed proof of inclusion |
| <a id="f12"></a>F12 | [P2](#p2) | [P4](#p4) | bundle (artifact + signed manifest + proof of inclusion + SBOM) |
| <a id="f13"></a>F13 | [DS3](#ds3) | [P4](#p4) | assessment result + certificate status |
| <a id="f14"></a>F14 | [P4](#p4) | [P6](#p6) | approved release |
| <a id="f15"></a>F15 | [P4](#p4) | [DS5](#ds5) | release record |
| <a id="f16"></a>F16 | [DS4](#ds4) | [E4](#e4) | new log entries |
| <a id="f17"></a>F17 | [E4](#e4) | [E1](#e1) | alert: statement under your identity |
| <a id="f18"></a>F18 | [DS3](#ds3) | [P5](#p5) | revocation / new assessment result |
| <a id="f19"></a>F19 | [P5](#p5) | [E1](#e1) | notification: deployed release no longer valid |
| <a id="f20"></a>F20 | [P6](#p6) | [E1](#e1) | publisher's periodic verification download |
| <a id="f21"></a>F21 | [E1](#e1) | [P2](#p2), [DS2](#ds2) | revoke release; rotate signing key |
| <a id="f22"></a>F22 | [P6](#p6) | [E6](#e6) | release bundle |
| <a id="f23"></a>F23 | [DS6](#ds6) | [E6](#e6) | verification key (provisioned earlier) |

### Where the other identifiers sit

| Identifier | Name | Element or flow |
| --- | --- | --- |
| [ED1](system-model.md#ed1) | Independent assessment service and its assessment repository | [E3](#e3) and [DS3](#ds3) |
| [ED2](system-model.md#ed2) | Certificate-status service | Beside [DS3](#ds3) in [TB3](system-model.md#tb3); queried over [F13](#f13) and [F18](#f18) |
| [ED3](system-model.md#ed3) | Hosted CI/CD runner and platform secret store | [P1](#p1) and [DS2](#ds2) |
| [ED4](system-model.md#ed4) | Log or ledger operator | [P3](#p3) and [DS4](#ds4) |
| [ED5](system-model.md#ed5) | Public vulnerability sources | [E5](#e5) |
| [TL1](system-model.md#tl1) to [TL10](system-model.md#tl10) | Trust levels | TL1 on [E1](#e1); [TL2](system-model.md#tl2) on [P1](#p1); [TL3](system-model.md#tl3) on [P2](#p2) and [DS2](#ds2); [TL4](system-model.md#tl4) on [E3](#e3); [TL5](system-model.md#tl5) on [P3](#p3); [TL6](system-model.md#tl6) on [E4](#e4); [TL7](system-model.md#tl7) on [P4](#p4); [TL8](system-model.md#tl8) on [P6](#p6); [TL9](system-model.md#tl9) on [E2](#e2); TL10 on the unauthorized server |
| [EP1](system-model.md#ep1), [EP1.1](system-model.md#ep1-1) | Source commit; automatic pipeline trigger | [F1](#f1); [F3](#f3) |
| [EP2](system-model.md#ep2) | Component and module intake | [F2](#f2) |
| [EP3](system-model.md#ep3) | Signing request | [F4](#f4) |
| [EP4](system-model.md#ep4) | Assessment-result intake | [F7](#f7) |
| [EP5](system-model.md#ep5) | Log submission | [F9](#f9) and [F11](#f11) |
| [EP6](system-model.md#ep6) | Hand-over to distribution | [F14](#f14) |
| [EP7](system-model.md#ep7) | Vulnerability announcement intake | [F8](#f8) |
| [EP8](system-model.md#ep8) | Revocation and key-rotation command | [F21](#f21) |
| [XP1](system-model.md#xp1) | Release bundle to the device fleet | [F22](#f22) |
| [XP2](system-model.md#xp2) | Alerts and notifications | [F17](#f17) and [F19](#f19) |
| [XP3](system-model.md#xp3) | Verification key to devices | [F23](#f23) |
| [XP4](system-model.md#xp4) | Package for assessment | [F6](#f6) |
| [XP5](system-model.md#xp5) | Publisher's verification download | [F20](#f20) |
| [XP6](system-model.md#xp6) | Log entries to monitors | [F16](#f16) |

### Where each threat and mitigation sits

| Threat | Element or flow |
| --- | --- |
| [T1](threats.md#t1) | [F1](#f1), [DS1](#ds1) and [F3](#f3) (a push into the automatically signed build) |
| [T2](threats.md#t2) | [F2](#f2) |
| [T3](threats.md#t3) | [P1](#p1) and [F4](#f4) |
| [T4](threats.md#t4) | [DS2](#ds2) and [F5](#f5) |
| [T5](threats.md#t5) | [P2](#p2) and [P4](#p4), inside [TB1](system-model.md#tb1) |
| [T6](threats.md#t6) | [P2](#p2): a signature that never becomes [F9](#f9) |
| [T7](threats.md#t7) | An unauthorized server outside [TB5](system-model.md#tb5) that imitates [P6](#p6) and sends to [E6](#e6) |
| [T8](threats.md#t8) | [P6](#p6) |
| [T9](threats.md#t9) | Between [F20](#f20) and [F22](#f22): the server shows different content on the two flows |
| [T10](threats.md#t10) | [P3](#p3) and [F11](#f11) |
| [T11](threats.md#t11) | [F8](#f8) and [DS3](#ds3) (exposure window) |
| [T12](threats.md#t12) | [F17](#f17) and [F19](#f19) |
| [T13](threats.md#t13) | [F12](#f12) and [F13](#f13), between approval and release |
| [T14](threats.md#t14) | [F12](#f12) and [P4](#p4) |
| [T15](threats.md#t15) | [P2](#p2) (ring-signed statement, no individual signer) and [DS5](#ds5) |

| Mitigation | Element or flow | Addresses |
| --- | --- | --- |
| [M1](mitigations.md#m1) | [DS2](#ds2) | [T4](threats.md#t4) |
| [M2](mitigations.md#m2) | [P3](#p3), [F9](#f9) and [F16](#f16) and [F17](#f17) | [T6](threats.md#t6), [T4](threats.md#t4), [T7](threats.md#t7), [T8](threats.md#t8), [T9](threats.md#t9). It works only if the device checks the proof of inclusion ([F22](#f22), another stage) |
| [M3](mitigations.md#m3) | [E4](#e4) | [T10](threats.md#t10); [T9](threats.md#t9) if the log equivocates |
| [M4](mitigations.md#m4) | [F11](#f11) | [T10](threats.md#t10) |
| [M5](mitigations.md#m5) | [E3](#e3) | [T2](threats.md#t2) |
| [M6](mitigations.md#m6) | [DS3](#ds3), [P5](#p5) and [F19](#f19) | [T2](threats.md#t2), [T11](threats.md#t11) |
| [M7](mitigations.md#m7) | [E1](#e1) | [T2](threats.md#t2), [T11](threats.md#t11) |
| [M8](mitigations.md#m8) | [P4](#p4) and [F13](#f13) | [T2](threats.md#t2), [T13](threats.md#t13), [T11](threats.md#t11) (known before release), [T4](threats.md#t4) (assessment key) |
| [M9](mitigations.md#m9) | [F5](#f5) | [T4](threats.md#t4), partial |
| [M10](mitigations.md#m10) | [F4](#f4) (supports an investigation only) | [T1](threats.md#t1), [T3](threats.md#t3) |
| [M11](mitigations.md#m11) | [F12](#f12) and [DS5](#ds5) | [T11](threats.md#t11), [T2](threats.md#t2) |
| [M12](mitigations.md#m12) | [F21](#f21) | [T4](threats.md#t4), [T8](threats.md#t8) |
| [M13](mitigations.md#m13) | [F14](#f14) | [T7](threats.md#t7), [T5](threats.md#t5) (partial), [T15](threats.md#t15) (partial) |
| [M14](mitigations.md#m14) | [P4](#p4) | [T14](threats.md#t14) |
| [M15](mitigations.md#m15) | [F9](#f9) | [T14](threats.md#t14) (partial) |

[T1](threats.md#t1), [T3](threats.md#t3) and [T12](threats.md#t12) have no mitigation that prevents, detects or recovers.

## Diagram 2: Sequence of a release

It shows when each control acts and where the windows of exposure lie. This explains why several mitigations only detect. The 24 messages keep one numbering across the four parts.

**Legend.** Solid arrows are messages and dashed arrows are replies or later messages. After a slash come the mitigations that act on the message. A frame marked `alt` shows alternatives, `loop` something repeated, and `opt` something that happens only under a condition. Yellow bars mark phases, threats and the opening and closing of a window.

### Overview: phases and windows of exposure

```mermaid
flowchart LR
  A["<b>A. Build and sign</b><br/>messages 1 to 5<br/>T1, T3, T4, T5, T15"]
  B["<b>B. Log</b><br/>messages 6 to 8<br/>T6, T10"]
  C["<b>C. Assess and gate</b><br/>messages 9 to 14<br/>T13, T14"]
  D["<b>D. Publish and monitor</b><br/>messages 15 to 19<br/>T7, T8, T9, T12"]
  E["<b>E. Post-deployment</b><br/>messages 20 to 24<br/>T11, T12"]
  A --> B --> C --> D --> E
  W1(["T10: inclusion only promised"]) -.- B
  W2(["T13: approval to release"]) -.- C
  W3(["T8: until the publisher's next check"]) -.- D
  W4(["T11: disclosure to patched release"]) -.- E
  classDef ph fill:#ffffff,stroke:#333,color:#000
  classDef win fill:#fde2e1,stroke:#c0392b,color:#000
  class A,B,C,D,E ph
  class W1,W2,W3,W4 win
```

*Release flow over time. Prevention acts at signing and at the release gate (phases A to C). The log is written and the package assessed before release, but alerts and responses come only after publication (phases D and E). The red shapes are windows in which a malicious or vulnerable release can reach devices before it is detected, or in which a control does not hold yet.*

### Phases A and B: build, sign and log

```mermaid
sequenceDiagram
  autonumber 1
  participant E1 as E1 Developer<br/>or integrator
  participant DS1 as DS1 Source<br/>repository
  participant P1 as P1 Build<br/>pipeline
  participant P2 as P2 Signing step<br/>(key store DS2)
  participant P3 as P3 Transparency<br/>log (DS4)
  Note over E1,P3: Phase A. Build and sign
  E1->>DS1: Commit source change<br/>T1 / EP1
  DS1->>P1: Trigger build<br/>EP1.1
  Note over P1: T3
  P1->>P2: Binary, commit and<br/>build identifier / M10
  P2->>P2: Key released to the<br/>signing step<br/>T4 / M1, M9<br/> 
  P2->>P2: Sign manifest: version,<br/>target, hash (A1-R14)<br/>M13, M15<br/> 
  Note over P2: T5, T15
  Note over E1,P3: Phase B. Log
  alt Signing is logged
    P2->>P3: Submit signed manifest
    P3-->>P2: Signed proof of inclusion / M2
    Note over P3: T10: the proof may be<br/>only a promise, inclusion<br/>follows minutes later
    P2-->>P3: Later: follow-up<br/>inclusion check / M4
  else Not submitted (T6)
    Note over P2,P3: The signing leaves no record
  end
```

### Phase C: assess and gate

```mermaid
sequenceDiagram
  autonumber 9
  participant P2 as P2 Signing step
  participant E3 as E3 Assessment service<br/>and repository (DS3)
  participant P4 as P4 Release gate
  participant P6 as P6 Distribution<br/>server
  Note over P2,P6: Phase C. Assess and gate
  P2->>E3: Package for assessment
  E3->>E3: Store signed assessment<br/>result in DS3 / M5<br/> 
  Note over P2,P6: T13 window opens: the release owner approves
  P2->>P4: Bundle: artifact, signed manifest, proof, SBOM<br/>T14 / M11, M14
  P4->>E3: Fetch result and certificate status / M8
  P4->>P4: Compare with the status<br/>at approval / M8<br/> 
  alt Result valid, not revoked and unchanged since approval (A1-R12)
    P4->>P6: Approved release / M13
  else Any check fails
    Note over P4: Release blocked / M8
  end
  Note over P2,P6: T13 window closes: release handed over
```

The automatic block in the second alternative is an extension made by this review: in [S03](../../studies.md#s03), a human decides after the check.

### Phase D: publish and monitor

```mermaid
sequenceDiagram
  autonumber 15
  participant E1 as E1 Developer<br/>or integrator
  participant P2 as P2 Signing step<br/>(key store DS2)
  participant P3 as P3 Transparency<br/>log (DS4)
  participant E4 as E4 Log monitor
  participant P6 as P6 Distribution<br/>server
  participant E6 as E6 Device fleet<br/>(other stages)
  Note over E1,E6: Phase D. Publish and monitor
  alt Legitimate server
    P6->>E6: Release bundle
    Note over P6: T8: the server may<br/>be compromised
  else Unauthorized server (T7)
    Note over P6,E6: The bundle comes from<br/>a server that is not P6
  end
  Note over E1,P6: T8 window opens: until the publisher's next check
  P3->>E4: New entries / M2, M3
  E4->>E1: Alert: statement under your identity<br/>T12
  loop Publisher's periodic check
    alt Same reply to publisher and devices
      P6->>E1: Verification download
    else Split view (T9)
      Note over E1,E6: The publisher gets the valid release,<br/>the devices get another one
    end
  end
  Note over E1,P6: T8 window closes
  E1->>P2: Revoke release, rotate key / M12
```

The monitor ([M2](mitigations.md#m2)) and the auditors ([M3](mitigations.md#m3)) read the log, not the server. The alert is worth something only if it arrives ([T12](threats.md#t12)).

### Phase E: after deployment

```mermaid
sequenceDiagram
  autonumber 20
  participant E5 as E5 Vulnerability<br/>sources
  participant E3 as E3 Assessment service<br/>and repository (DS3)
  participant P5 as P5 Status checker
  participant E1 as E1 Developer<br/>or integrator
  Note over E5,E1: Phase E. Post-deployment
  E5->>E3: Vulnerability announcement
  Note over E5,E1: T11 exposure window opens
  E3->>E3: Revoke certificate of the old<br/>result, store new result (DS3)<br/> 
  loop Repeated status check
    P5->>E3: Poll certificate status / M6
  end
  P5->>E1: Notify<br/>T12
  opt Response policy agreed in advance
    E1->>P5: Pre-agreed response / M7
  end
  Note over E5,E1: T11 exposure window closes: patched release
```

## Diagram 3: Which mitigation answers which threat

It shows which threats are prevented, which are only detected, and which have no mitigation. The 30 links are those of the [mitigation list](mitigations.md#mitigation-list), split into two halves by threat. The same data is in the [coverage table](mitigations.md#coverage-at-a-glance).

**Legend**

| Mark | Meaning |
| --- | --- |
| Light red box | Threat with at least one mitigation |
| Dark red box with a thick border | Threat with no mitigation |
| Green box, solid arrow | Mitigation that prevents |
| Blue box, dotted arrow | Mitigation that detects |
| Orange box, dotted arrow | Mitigation that recovers, or only supports an investigation ([M10](mitigations.md#m10)) |
| Text on an arrow | Restriction: the mitigation covers only part of the threat |
| Dashed red frame | Trust boundary of the release authority ([TB1](system-model.md#tb1)) |

### Source, build, release gate and post-deployment

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 110, "padding": 8, "wrappingWidth": 300, "subGraphTitleMargin": {"top": 2, "bottom": 8}}}}%%
flowchart LR
  subgraph TB1["TB1 Release authority"]
    subgraph SO["Source"]
      T1["<b>T1</b> Source manipulation"]
      T2["<b>T2</b> Vulnerable or malicious<br/>third-party component"]
    end
    subgraph BU["Build"]
      T3["<b>T3</b> Build or CI/CD<br/>compromise"]
    end
    subgraph RG["Release gate"]
      T13["<b>T13</b> Change between<br/>approval and release"]
      T14["<b>T14</b> Mismatched, missing or<br/>incompatible components"]
    end
  end
  subgraph PD["Post-deployment"]
    T11["<b>T11</b> Vulnerability found<br/>after release"]
  end
  M10["<b>M10</b> Artifacts bound to<br/>commit and build"]
  M5["<b>M5</b> Independent signed<br/>assessment"]
  M6["<b>M6</b> Certificate-status polling<br/>with notification"]
  M7["<b>M7</b> Pre-agreed response policy"]
  M11["<b>M11</b> SBOM stored with<br/>each release"]
  M8["<b>M8</b> Automatic release gate"]
  M14["<b>M14</b> Registration gate"]
  M15["<b>M15</b> Signed release manifest"]
  T1 -.->|investigation only| M10
  T3 -.->|investigation only| M10
  T2 -.-> M5
  T2 -.-> M6
  T2 -.-> M7
  T2 -.-> M11
  T2 --> M8
  T11 -.-> M6
  T11 -.-> M7
  T11 -.-> M11
  T11 -->|known before release| M8
  T13 -->|partial| M8
  T14 --> M14
  T14 -.->|partial| M15
  classDef thr fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f1948a,stroke:#922b21,stroke-width:3px,color:#000
  classDef prev fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef rec fill:#fdebd0,stroke:#b9770e,color:#000
  classDef grp fill:none,stroke:#999
  classDef tb fill:none,stroke:#c0392b,stroke-dasharray:6 4
  class T2,T11,T13,T14 thr
  class T1,T3 open
  class M8,M14 prev
  class M5,M6,M11,M15 det
  class M7,M10 rec
  class SO,BU,RG,PD grp
  class TB1 tb
```

### Sign, store, log and monitoring

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 110, "padding": 8, "wrappingWidth": 300, "subGraphTitleMargin": {"top": 2, "bottom": 8}}}}%%
flowchart LR
  subgraph TB1["TB1 Release authority"]
    subgraph SI["Sign"]
      T4["<b>T4</b> Signing key stolen<br/>by an outsider"]
      T5["<b>T5</b> Signing authority misused<br/>by an insider"]
      T15["<b>T15</b> Anonymous signer cannot<br/>be held to account"]
      T6["<b>T6</b> Signing leaves<br/>no verifiable record"]
    end
  end
  subgraph ST["Store"]
    T7["<b>T7</b> Stolen key and<br/>fake server"]
    T8["<b>T8</b> Stolen key and compromised<br/>legitimate server"]
    T9["<b>T9</b> Split view by the server"]
  end
  subgraph LO["Log"]
    T10["<b>T10</b> Log misbehavior"]
  end
  subgraph MO["Monitoring"]
    T12["<b>T12</b> Monitor or<br/>notification failure"]
  end
  M1["<b>M1</b> Hardware-protected<br/>key storage"]
  M9["<b>M9</b> Key only in the<br/>signing step"]
  M8["<b>M8</b> Automatic release gate"]
  M13["<b>M13</b> Allowlist of signers<br/>and publishers"]
  M12["<b>M12</b> Revocation and<br/>key rotation"]
  M2["<b>M2</b> Transparency log<br/>with monitoring"]
  M3["<b>M3</b> Independent auditors"]
  M4["<b>M4</b> Follow-up check<br/>of the inclusion"]
  NO["No mitigation"]
  T4 --> M1
  T4 -->|partial| M9
  T4 -->|assessment key only| M8
  T4 -.-> M12
  T4 -.-> M2
  T5 -->|partial| M13
  T15 -->|partial| M13
  T6 -.-> M2
  T7 --> M13
  T7 -.-> M2
  T8 -.-> M12
  T8 -.-> M2
  T9 -.-> M2
  T9 -.->|if the log also equivocates| M3
  T10 -.-> M3
  T10 -.-> M4
  T12 ~~~ NO
  classDef thr fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f1948a,stroke:#922b21,stroke-width:3px,color:#000
  classDef prev fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef rec fill:#fdebd0,stroke:#b9770e,color:#000
  classDef grp fill:none,stroke:#999
  classDef tb fill:none,stroke:#c0392b,stroke-dasharray:6 4
  classDef none fill:none,stroke:#999,stroke-dasharray:3 3
  class T4,T5,T6,T7,T8,T9,T10,T15 thr
  class T12 open
  class M1,M8,M9,M13 prev
  class M2,M3,M4 det
  class M12 rec
  class NO none
  class SI,ST,LO,MO grp
  class TB1 tb
```

*Coverage of the threats by the mitigations found in the primary studies. The threats without a mitigation are source manipulation ([T1](threats.md#t1)), build compromise ([T3](threats.md#t3)) and the monitoring channel on which detection depends ([T12](threats.md#t12)).*
