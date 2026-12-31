# Data-flow, state and sequence diagrams

This file shows the stage in three ways: where the data flows (diagram 1, in four parts), the life of one update on one target (diagram 2, in two parts), and the commit across several targets (diagram 3). The diagrams show only what the primary studies [S08](../../studies.md#s08), [S27](../../studies.md#s27), [S31](../../studies.md#s31) and [S39](../../studies.md#s39) ground. [Back to the stage overview](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. Assets (AS), trust boundaries (TB), trust levels (TL), entry points (EP), exit points (XP) and external dependencies (ED) are defined in [system-model.md](system-model.md), threats (T) in [threats.md](threats.md) and mitigations (M) in [mitigations.md](mitigations.md).

## Diagram 1: level-1 data-flow diagram

**Legend.** Blue rectangle: external entity (E). White rounded box: process (P). Yellow cylinder: data store (DS). Arrow: data flow (F). Dashed red frame: trust boundary (TB). [TB3](system-model.md#tb3) separates the vehicle-state sources from the installation manager and is crossed by [F3](#f3) only.

In the three detail views, each label lists what applies there: trust level (TL) and external dependency (ED), entry (EP) or exit point (XP), and threats in **bold** with their mitigation beside them. A threat without a mitigation beside it has none at that place. Only the main place of each threat is marked, and the [STRIDE table](threats.md#stride-per-element) checks every element and flow. "Detects" and "recovers" mark the mitigations that do not stop the threat by themselves.

### 1a. Overview

```mermaid
flowchart TB
  E4["<b>E4</b> Incoming<br/>package"]
  E2["<b>E2</b> Fleet rollout<br/>management<br/>(store DS7)"]
  subgraph TB1["TB1 Vehicle"]
    E3["<b>E3</b> Vehicle-state<br/>sources"]
    P1("<b>P1</b> Installation manager<br/>(coordinator)<br/>stores DS1a, DS5")
    subgraph TB2["TB2 Target"]
      P2("<b>P2</b> Target installer<br/>store DS1b")
      subgraph TB4["TB4"]
        P3("<b>P3</b> Boot and health monitor<br/>stores DS2, DS3, DS4")
      end
    end
    DS6[("<b>DS6</b> Logs")]
    P4("<b>P4</b> Diagnostics<br/>and reporting")
    E5["<b>E5</b> Vehicle<br/>functions"]
  end
  E1["<b>E1</b> Backend"]
  E4 -->|"F1 package"| P1
  E2 -->|"F15 rollout order"| P1
  E3 -->|"F3 vehicle state<br/>(crosses TB3)"| P1
  P1 -->|"F5 package<br/>F8 decision"| P2
  P2 -->|"F7 vote"| P1
  P1 <-->|"F4 version"| P3
  P2 -->|"F9a switch"| P3
  P3 -->|"F17 running<br/>software"| E5
  P3 -->|"F12 health"| P4
  P3 -->|"F14 events<br/>(also P1, P2)"| DS6
  P4 -->|"F13 outcome"| E1
  P4 -->|"F16 health reports"| E2
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class E1,E2,E3,E4,E5 ent
  class P1,P2,P3,P4 proc
  class DS6 store
  class TB1,TB2,TB4 tb
```

*Installation, activation and recovery at a glance. [TB1](system-model.md#tb1) is the vehicle perimeter, [TB2](system-model.md#tb2) separates the coordinator from the targets, [TB3](system-model.md#tb3) the vehicle-state inputs, and [TB4](system-model.md#tb4) the boot, recovery and version side of each target.*

The overview names each data store inside the element that holds it. The flows that stay inside an element ([F2](#f2), [F6](#f6), [F9b](#f9b), [F10](#f10) and [F11](#f11)) are in the detail views.

For a single device, with one target and no coordinator, [P1](#p1) and [P2](#p2) merge into one process and [TB2](system-model.md#tb2) disappears.

### 1b. Detail: what reaches the installation manager

```mermaid
flowchart TB
  E4["<b>E4</b> Incoming package<br/>TL1 · ED1"]
  E2["<b>E2</b> Fleet rollout<br/>management<br/>TL2 · ED7"]
  DS7[("<b>DS7</b> Policy and fleet<br/>state (AS09) · ED7<br/><b>T9</b>")]
  subgraph TB1["TB1 Vehicle perimeter"]
    subgraph TB3["TB3"]
      E3["<b>E3</b> Vehicle-state<br/>sources (AS06)<br/>TL7 · ED3<br/><b>T5</b>"]
    end
    P1("<b>P1</b> Installation manager<br/>(coordinator)<br/>TL3")
    DS1a[("<b>DS1a</b> Package storage<br/>(AS02)<br/><b>T7</b> · M2")]
  end
  E2 <-->|"policy, fleet state"| DS7
  E4 -->|"<b>F1</b> package and version<br/>EP1 · TL8<br/><b>T1</b> · M6"| P1
  E2 -->|"<b>F15</b> rollout stage,<br/>rollback order<br/>EP5<br/><b>T9</b> · M8"| P1
  E3 -->|"<b>F3</b> vehicle state<br/>EP2<br/><b>T5</b> · M5"| P1
  P1 -->|"<b>F2</b> store<br/><b>T7</b>"| DS1a
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class E2,E3,E4 ent
  class P1 proc
  class DS1a,DS7 store
  class TB1,TB3 tb
```

*Arrival of the package, vehicle state and rollout order. The dashed frame of [TB3](system-model.md#tb3) surrounds the state sources, and [P1](#p1) is on its other side. [TL8](system-model.md#tl8), the unauthenticated party, may act on [F1](#f1). [M2](mitigations.md#m2) is only named, without a mechanism.*

### 1c. Detail: dispatch, votes and commit

```mermaid
flowchart TB
  P1("<b>P1</b> Installation manager<br/>(coordinator)<br/>TL3<br/><b>T3</b> · M1<br/><b>T11</b>")
  DS5[("<b>DS5</b> Votes and decision<br/>(AS05)<br/><b>T3, T8, T11</b>")]
  subgraph TB2["TB2 Target (ED6)"]
    P2("<b>P2</b> Target installer<br/>TL4<br/><b>T12</b>")
    subgraph TB4["TB4"]
      DS4[("<b>DS4</b> Installed version<br/>(AS04)<br/>ED4<br/><b>T1</b> · M6<br/><b>T6</b>")]
    end
  end
  P1 <-->|"votes, decision"| DS5
  P1 -->|"<b>F5</b> dispatch<br/>EP3.1 · TL8"| P2
  P1 -->|"<b>F8</b> commit or rollback<br/>EP3.2 · TL8<br/><b>T3</b> · M1<br/><b>T11</b>"| P2
  P2 -->|"<b>F7</b> vote<br/>EP4 · TL8<br/><b>T3</b> · M1<br/><b>T8, T11</b>"| P1
  P1 <-->|"<b>F4</b> read version,<br/>advance it<br/><b>T1</b> · M6"| DS4
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class P1,P2 proc
  class DS4,DS5 store
  class TB2,TB4 tb
```

*Between the coordinator and one target, inside the vehicle. [T6](threats.md#t6), [T8](threats.md#t8), [T11](threats.md#t11) and [T12](threats.md#t12) have no mitigation in the primary studies. [TL8](system-model.md#tl8) may act on [F5](#f5), [F7](#f7) and [F8](#f8). [EP3](system-model.md#ep3) groups [EP3.1](system-model.md#ep3-1) and [EP3.2](system-model.md#ep3-2).*

### 1d. Detail: write, activate, recover and report

```mermaid
flowchart TB
  subgraph TB2["TB2 Target"]
    P2("<b>P2</b> Target installer<br/>TL4<br/><b>T12</b>")
    DS1b[("<b>DS1b</b> Inactive slot (AS02)<br/><b>T7</b>")]
    subgraph TB4["TB4"]
      DS2[("<b>DS2</b> Active image and<br/>boot selection (AS01)<br/><b>T2, T12</b>")]
      P3("<b>P3</b> Boot and health<br/>monitor (AS07)<br/>TL5 · ED5<br/><b>T4</b> · M4 detects<br/><b>T12</b>")
      DS3[("<b>DS3</b> Previous image (AS03)")]
    end
  end
  P2 -->|"<b>F6</b> write image,<br/>compare hash<br/><b>T2</b> · M3<br/><b>T7</b>"| DS1b
  P2 -->|"<b>F9b</b> erase on<br/>rollback"| DS1b
  P2 -->|"<b>F9a</b> switch on commit<br/><b>T2, T12</b>"| DS2
  DS2 -->|"<b>F10</b> boot<br/><b>T4, T12</b>"| P3
  DS3 -->|"<b>F11</b> previous image<br/><b>T6</b>"| P3
  P3 -->|"<b>F11</b> revert<br/>M9 recovers<br/><b>T6</b>"| DS2
  E5["<b>E5</b> Vehicle functions<br/>(AS11)"]
  P4("<b>P4</b> Diagnostics<br/>and reporting<br/>TL6")
  DS6[("<b>DS6</b> Logs (AS10)<br/><b>T10</b>")]
  P1("<b>P1</b> Installation<br/>manager")
  DS2 -->|"<b>F17</b> running software"| E5
  P3 -->|"<b>F12</b> health result"| P4
  P2 -->|"<b>F14</b> events<br/><b>T10</b>"| DS6
  P3 -->|"<b>F14</b>"| DS6
  P1 -->|"<b>F14</b>"| DS6
  P4 -->|"<b>F13</b> outcome, health (AS08)<br/>crosses TB1 · XP1<br/>M7 detects"| E1["<b>E1</b> Backend<br/>TL1 · ED2"]
  P4 -->|"<b>F16</b> health reports<br/>crosses TB1 · XP2"| E2["<b>E2</b> Fleet rollout<br/>management<br/>TL2 · ED7"]
  classDef ent fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef proc fill:#ffffff,stroke:#333333,color:#000
  classDef store fill:#fef9e7,stroke:#7d6608,color:#000
  classDef tb fill:none,stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
  class E1,E2,E5 ent
  class P1,P2,P3,P4 proc
  class DS1b,DS2,DS3,DS6 store
  class TB2,TB4 tb
```

*What happens on a target after the package arrives, and what is reported. [T6](threats.md#t6), [T10](threats.md#t10) and [T12](threats.md#t12) have no mitigation in the primary studies. [M9](mitigations.md#m9) is the mechanism that T6 abuses, not a mitigation of it. [M3](mitigations.md#m3) covers [T2](threats.md#t2) on the write ([F6](#f6)) only: nothing covers a power loss during the write itself or the switch ([F9a](#f9a)). [M7](mitigations.md#m7) detects T2 and [T4](threats.md#t4) at the backend.*

### Elements

| ID | Element | Role in the model | Source | Asset | Trust level | External dependency |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="e1"></a>E1 | Backend | Receives installation outcomes and health telemetry | [S27](../../studies.md#s27) §III-D; [S08](../../studies.md#s08) §II |  | [TL1](system-model.md#tl1) | [ED2](system-model.md#ed2) |
| <a id="e2"></a>E2 | Fleet rollout management | Sets the pilot subset, promotes the update and orders rollback, through edge validation nodes | [S31](../../studies.md#s31) §2.1, Figs. 1 and 2 |  | [TL2](system-model.md#tl2) | [ED7](system-model.md#ed7) |
| <a id="e3"></a>E3 | Vehicle-state sources | Supply battery charge, motion and ignition state | [S27](../../studies.md#s27) §III-D | [AS06](system-model.md#as06) | [TL7](system-model.md#tl7) | [ED3](system-model.md#ed3) |
| <a id="e4"></a>E4 | Incoming package | Received and checked by the delivery and authorization stages; drawn only as the entry point | [S08](../../studies.md#s08) Table 2; [S27](../../studies.md#s27) §III-B |  | [TL1](system-model.md#tl1) for its origin; [TL8](system-model.md#tl8) may sit on its path | [ED1](system-model.md#ed1) |
| <a id="e5"></a>E5 | Vehicle functions | The safety-relevant functions that run on the updated controllers | [S08](../../studies.md#s08) Table 1 | [AS11](system-model.md#as11) |  |  |
| <a id="p1"></a>P1 | Installation manager (central update coordinator) | Checks the version and the preconditions, holds the package, dispatches it, runs the atomic commit and restarts the system | [S27](../../studies.md#s27) §III-D; [S08](../../studies.md#s08) Two Phase Commit |  | [TL3](system-model.md#tl3) |  |
| <a id="p2"></a>P2 | Target installer, one per target controller | Checks free space, writes the image to the inactive slot, compares its hash and votes. Then it switches the boot selection (commit) or erases the staged image (rollback) | [S08](../../studies.md#s08) Fig. 2; [S27](../../studies.md#s27) §III-D; [S39](../../studies.md#s39) §III |  | [TL4](system-model.md#tl4) |  |
| <a id="p3"></a>P3 | Boot and health monitor | Bootloader plus watchdog or health check: boots the selected image, watches the first boot and reverts on failure | [S27](../../studies.md#s27) §III-D; [S39](../../studies.md#s39) §III | [AS07](system-model.md#as07) | [TL5](system-model.md#tl5) | [ED5](system-model.md#ed5) |
| <a id="p4"></a>P4 | Diagnostics and reporting | Collects the outcome and health, sends them to the backend and writes logs | [S08](../../studies.md#s08) §II; [S27](../../studies.md#s27) §III-D |  | [TL6](system-model.md#tl6) |  |
| <a id="ds1a"></a>DS1a | Staging storage, coordinator side | Package storage beside the installation manager | [S08](../../studies.md#s08) Table 2 | [AS02](system-model.md#as02) |  |  |
| <a id="ds1b"></a>DS1b | Staging storage, target inactive slot | Where the target writes the new image | [S08](../../studies.md#s08) Fig. 2; [S27](../../studies.md#s27) §III-D | [AS02](system-model.md#as02) |  |  |
| <a id="ds2"></a>DS2 | Active image and boot selection | The image that runs, and the setting that selects it | [S08](../../studies.md#s08) Fig. 2; [S39](../../studies.md#s39) §III | [AS01](system-model.md#as01) |  |  |
| <a id="ds3"></a>DS3 | Previous known-good image | The slot that was active before the update | [S27](../../studies.md#s27) §III-D; [S39](../../studies.md#s39) §III | [AS03](system-model.md#as03) |  |  |
| <a id="ds4"></a>DS4 | Installed-version state | The version against which a new package is compared | [S27](../../studies.md#s27) §III-B | [AS04](system-model.md#as04) |  | [ED4](system-model.md#ed4) |
| <a id="ds5"></a>DS5 | Commit coordination state | Votes and decision | [S08](../../studies.md#s08) Fig. 2 | [AS05](system-model.md#as05) |  |  |
| <a id="ds6"></a>DS6 | Installation and diagnostic logs | Record of installation and recovery events | [S08](../../studies.md#s08) Table 1; [S27](../../studies.md#s27) Fig. 1 | [AS10](system-model.md#as10) |  |  |
| <a id="ds7"></a>DS7 | Rollout policy and fleet state | Held outside the vehicle, next to [E2](#e2) | [S31](../../studies.md#s31) §§1.2, 2.1 | [AS09](system-model.md#as09) |  | [ED7](system-model.md#ed7) |

DS1, the staging storage ([AS02](system-model.md#as02)), is split into [DS1a](#ds1a) on the side of the coordinator and [DS1b](#ds1b) on the side of the target.

### Flows

The threats are those of the [STRIDE table](threats.md#stride-per-element). "None grounded" means that no primary study names a threat to the flow.

| ID | From and to | What flows | Entry or exit point | Boundary crossed | Threats | Mitigations |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="f1"></a>F1 | [E4](#e4) to [P1](#p1) | Verified package and signed version metadata | [EP1](system-model.md#ep1) | [TB1](system-model.md#tb1) | [T1](threats.md#t1) | [M6](mitigations.md#m6) |
| <a id="f2"></a>F2 | [P1](#p1) to [DS1a](#ds1a) | Store the package |  |  | [T7](threats.md#t7) | none on the flow; [M2](mitigations.md#m2) on the store |
| <a id="f3"></a>F3 | [E3](#e3) to [P1](#p1) | Battery charge, stationary, ignition state | [EP2](system-model.md#ep2) | [TB3](system-model.md#tb3) | [T5](threats.md#t5) | [M5](mitigations.md#m5) (partial: the inputs are not authenticated) |
| <a id="f4"></a>F4 | [P1](#p1) and [DS4](#ds4), both ways | Read the installed version; advance it after confirmation |  | [TB2](system-model.md#tb2), [TB4](system-model.md#tb4) | [T1](threats.md#t1) | [M6](mitigations.md#m6) (at the comparison) |
| <a id="f5"></a>F5 | [P1](#p1) to [P2](#p2) | Dispatch the package over the in-vehicle network | [EP3.1](system-model.md#ep3-1) | [TB2](system-model.md#tb2) | [T8](threats.md#t8) | none |
| <a id="f6"></a>F6 | [P2](#p2) to [DS1b](#ds1b) | Write the image to the inactive slot; compare the hash |  |  | [T2](threats.md#t2), [T7](threats.md#t7) | [M3](mitigations.md#m3) ([T2](threats.md#t2)) |
| <a id="f7"></a>F7 | [P2](#p2) to [P1](#p1) | Vote: completion or failure | [EP4](system-model.md#ep4) | [TB2](system-model.md#tb2) | [T3](threats.md#t3), [T8](threats.md#t8), [T11](threats.md#t11) | [M1](mitigations.md#m1) ([T3](threats.md#t3)) |
| <a id="f8"></a>F8 | [P1](#p1) to [P2](#p2) | Commit or rollback decision | [EP3.2](system-model.md#ep3-2) | [TB2](system-model.md#tb2) | [T3](threats.md#t3), [T8](threats.md#t8), [T11](threats.md#t11) | [M1](mitigations.md#m1) ([T3](threats.md#t3)) |
| <a id="f9a"></a>F9a | [P2](#p2) to [DS2](#ds2) | Switch the boot selection to the new image, on commit |  | [TB4](system-model.md#tb4) | [T2](threats.md#t2), [T12](threats.md#t12) | none |
| <a id="f9b"></a>F9b | [P2](#p2) to [DS1b](#ds1b) | Erase the staged image, on rollback |  |  | none grounded | none |
| <a id="f10"></a>F10 | [DS2](#ds2) to [P3](#p3) | Boot the selected image |  |  | [T2](threats.md#t2), [T4](threats.md#t4), [T12](threats.md#t12) | [M4](mitigations.md#m4) detects ([T4](threats.md#t4)) |
| <a id="f11"></a>F11 | [DS3](#ds3) to [P3](#p3) to [DS2](#ds2) | Revert the boot selection to the previous image, on a failed first boot |  |  | [T6](threats.md#t6) | none for [T6](threats.md#t6); [M9](mitigations.md#m9) is this revert |
| <a id="f12"></a>F12 | [P3](#p3) to [P4](#p4) | Health result: healthy, unhealthy or timeout |  | [TB4](system-model.md#tb4) | none grounded | none |
| <a id="f13"></a>F13 | [P4](#p4) to [E1](#e1) | Installation outcome and health telemetry ([AS08](system-model.md#as08)) | [XP1](system-model.md#xp1) | [TB1](system-model.md#tb1) | none grounded | [M7](mitigations.md#m7) is this flow; it detects [T2](threats.md#t2) and [T4](threats.md#t4) |
| <a id="f14"></a>F14 | [P1](#p1), [P2](#p2) and [P3](#p3) to [DS6](#ds6) | Installation and recovery events |  | [TB4](system-model.md#tb4) (from [P3](#p3)) | [T10](threats.md#t10) | none |
| <a id="f15"></a>F15 | [E2](#e2) to [P1](#p1) | Rollout stage (pilot or wide); rollback order | [EP5](system-model.md#ep5) | [TB1](system-model.md#tb1) | [T9](threats.md#t9) | [M8](mitigations.md#m8) |
| <a id="f16"></a>F16 | [P4](#p4) to [E2](#e2) | Health reports | [XP2](system-model.md#xp2) | [TB1](system-model.md#tb1) | none grounded | none |
| <a id="f17"></a>F17 | [DS2](#ds2) to [E5](#e5) | Running software |  | [TB4](system-model.md#tb4) | [T2](threats.md#t2) | none |

In addition, [P1](#p1) reads and writes [DS5](#ds5) (votes and decision), and [E2](#e2) reads and writes [DS7](#ds7) (policy and fleet state).

## Diagram 2: state machine of one target

The diagram follows one update on one target, and shows the step at which each threat strikes. Several threats ([T2](threats.md#t2), [T6](threats.md#t6), [T7](threats.md#t7)) only make sense as attacks on one particular step.

**Legend.** Blue: states on the way to success, including normal operation. Orange: states of rejection, failure and recovery. The number on each arrow refers to the table of transitions below. Threats (T) and mitigations (M) are in parentheses.

### 2a. From the package to the switch

```mermaid
stateDiagram-v2
  state "Q0 Running (AS01, AS03)" as Q0
  state "Q1 Version check (AS04)" as Q1
  state "Q2 Writing (AS02)" as Q2
  state "Q3 Staged (AS05), T7, M2" as Q3
  state "Q4 Precondition check (AS06)" as Q4
  state "Q5 Switched (AS01)" as Q5
  state "R Rejected" as R
  state "Q9 Discarded" as Q9
  [*] --> Q0
  Q0 --> Q1: 1 package available
  Q1 --> R: 2 version not higher (T1, M6)
  Q1 --> Q2: 3 version higher
  Q2 --> Q9: 4 write interrupted (T2, M3)
  Q2 --> Q9: 5b hash mismatch
  Q2 --> Q3: 5a hash matches
  Q3 --> Q3: 6 no decision (T8)
  Q3 --> Q9: 7 rollback (M1)
  Q3 --> Q4: 8 commit (T3, T11, M1)
  Q4 --> Q3: 10 defer
  Q4 --> Q5: 11 met, switch (T5, T12, M5)
  classDef ok fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef bad fill:#fdebd0,stroke:#b9770e,color:#000
  class Q0,Q1,Q2,Q3,Q4,Q5 ok
  class R,Q9 bad
```

*Version check, write to the inactive slot, staging and commit. The way back from R and Q9 to Q0 is in part 2b.*

### 2b. Trial boot, confirmation and recovery

```mermaid
stateDiagram-v2
  state "Q5 Switched (AS01)" as Q5
  state "Q6 Trial boot (AS07)" as Q6
  state "Q7 Confirmed" as Q7
  state "Q8 Reverting" as Q8
  state "R Rejected" as R
  state "Q9 Discarded" as Q9
  state "Q0 Running (AS01, AS03)" as Q0
  Q5 --> Q6: 12 reboot (T2)
  Q6 --> Q7: 13 healthy in time (T4, M4)
  Q6 --> Q8: 14 unhealthy or timeout (T6, M4, M9)
  Q7 --> Q0: 16 report success (M7)
  Q8 --> Q0: 15 report revert (M7)
  R --> Q0: 17a report failure (M7)
  Q9 --> Q0: 17b report failure (M7)
  classDef ok fill:#eaf2f8,stroke:#1f618d,color:#000
  classDef bad fill:#fdebd0,stroke:#b9770e,color:#000
  class Q0,Q5,Q6,Q7 ok
  class Q8,Q9,R bad
```

*Trial boot, confirmation or revert, and return to normal operation.*

**When does the installed-version state advance?** The primary studies do not say ([A5-R03](requirements.md#a5-r03)). The question concerns Q1, Q5 and Q7. If the state advances at Q5 or earlier, transition 14 lands on a version that the counter forbids.

### States

| State | Meaning | Asset |
| --- | --- | --- |
| Q0 Running | The current image is active and the previous image is kept as recovery copy | [AS01](system-model.md#as01), [AS03](system-model.md#as03) |
| Q1 Version check | The version of the package is compared with the installed-version state | [AS04](system-model.md#as04) |
| Q2 Writing | The image is written to the inactive slot while the system keeps running | [AS02](system-model.md#as02) |
| Q3 Staged | The image is written and its hash compared. With several targets, the target has voted and waits for the decision | [AS05](system-model.md#as05) |
| Q4 Precondition check | Energy, stationary vehicle, ignition | [AS06](system-model.md#as06) |
| Q5 Switched | The boot selection points to the new image. This is the commit | [AS01](system-model.md#as01) |
| Q6 Trial boot | The new image runs under the watchdog or health check | [AS07](system-model.md#as07) |
| Q7 Confirmed | The new image is the baseline and the old image is the recovery copy | |
| Q8 Reverting | The boot selection is returned to the previous image | |
| Q9 Discarded | The staged image is erased and the active image is untouched | |
| R Rejected | The package is refused and nothing is written | |

### Transitions

| No. | From and to | Event, condition and action | Threats | Mitigations |
| --- | --- | --- | --- | --- |
| 1 | Q0 to Q1 | A package is available, verified upstream |  |  |
| 2 | Q1 to R | The version is not higher than the installed one: reject | [T1](threats.md#t1) | [M6](mitigations.md#m6) |
| 3 | Q1 to Q2 | The version is higher |  |  |
| 4 | Q2 to Q9 | The write is interrupted, the link is lost or there is not enough space | [T2](threats.md#t2) | [M3](mitigations.md#m3) |
| 5a | Q2 to Q3 | The write is complete and the hash matches |  |  |
| 5b | Q2 to Q9 | The hash does not match |  |  |
| 6 | Q3 to Q3 | No decision is received, and there is no timeout | [T8](threats.md#t8) | none |
| 7 | Q3 to Q9 | Rollback decision, because any target failed |  | [M1](mitigations.md#m1) |
| 8 | Q3 to Q4 | Commit decision. With a single device the decision is its own and immediate | [T11](threats.md#t11) (forged decision), [T3](threats.md#t3) (decision missing after a fault) | [M1](mitigations.md#m1) ([T3](threats.md#t3) only) |
| 9 | on Q3 | The staged image is altered before activation | [T7](threats.md#t7) | [M2](mitigations.md#m2) (copy of the coordinator only) |
| 10 | Q4 to Q3 | The preconditions fail: defer |  |  |
| 11 | Q4 to Q5 | The preconditions hold: switch the boot selection | [T5](threats.md#t5) (forged inputs), [T12](threats.md#t12) (boot selection altered) | [M5](mitigations.md#m5) ([T5](threats.md#t5), partial) |
| 12 | Q5 to Q6 | Reboot | [T2](threats.md#t2) (power loss during the switch or the reboot) | none |
| 13 | Q6 to Q7 | The new image is healthy within the timeout | [T4](threats.md#t4) (weak or undefined health criteria) | [M4](mitigations.md#m4) (detects) |
| 14 | Q6 to Q8 | The new image is unhealthy or the time runs out: revert | [T6](threats.md#t6) (an induced failure forces the revert) | [M4](mitigations.md#m4) (detects) and [M9](mitigations.md#m9) (recovers), for a bad image; none for [T6](threats.md#t6) |
| 15 | Q8 to Q0 | The previous image runs again: report the revert |  | [M7](mitigations.md#m7) (detects) |
| 16 | Q7 to Q0 | Report success. The new image becomes the current one |  | [M7](mitigations.md#m7) |
| 17a, 17b | R to Q0, Q9 to Q0 | Report the failure |  | [M7](mitigations.md#m7) |
| all | every transition | Every transition is logged ([AS10](system-model.md#as10)) | [T10](threats.md#t10) | none |

## Diagram 3: commit across several targets

This is the only primary design for all-or-nothing installation across several controllers ([S08](../../studies.md#s08)), with the points where it is undefined ([A5-R04](requirements.md#a5-r04), [A5-R05](requirements.md#a5-r05)).

**Legend.** Solid arrows are messages, and the numbers give their order. The `alt` frame shows the two possible outcomes. Notes give the threats (T) and mitigations (M) at that point.

```mermaid
sequenceDiagram
  participant C as P1 Coordinator<br/>and storage DS1a
  participant A as P2 Target A
  participant B as P2 Target B
  participant D as P4 Diagnostics
  participant K as E1 Backend
  Note over C,A: TB2 lies between coordinator and targets
  Note over D,K: TB1 lies between vehicle and backend
  Note over C: Stored package altered: T7 (M2)
  Note over C,B: M1 covers steps 1 to 7
  C->>A: 1 query to commit + package
  C->>B: 1 query to commit + package
  A->>A: 2 check space, write, compare hash
  B->>B: 2 check space, write, compare hash
  Note over A,B: Source of the reference<br/>hash not stated
  A->>C: 3 vote: completion or failure
  B->>C: 3 vote: completion or failure
  Note over C,B: Forged or replayed vote: T11<br/>Target never votes, no timeout: T8
  C->>C: 4 evaluate votes
  Note over C,B: Coordinator fails between phases,<br/>targets blocked: T3, T8
  alt All targets report completion
    C->>A: 5 commit
    C->>B: 5 commit
    A->>A: 6 switch program entry
    B->>B: 6 switch program entry
    Note over A,B: Active on the next reboot
  else Any failure
    C->>A: 5 rollback
    C->>B: 5 rollback
    A->>A: 6 erase staged image
    B->>B: 6 erase staged image
  end
  Note over C,B: Forged decision: T11<br/>(device-level access control only)
  A->>C: 7 acknowledgement
  B->>C: 7 acknowledgement
  C->>C: 8 restart system, run diagnostic
  Note over C,B: Diagnostic has no criteria or action: T4<br/>New image fails after commit, no revert: T2
  D->>K: 9 diagnostic data, outcome (M7 detects)
```

*Two-phase commit across several target controllers. [T11](threats.md#t11), [T8](threats.md#t8), [T4](threats.md#t4) and [T2](threats.md#t2) have no mitigation at the points shown: forged or missing votes and decisions, a silent target or failed coordinator, and a failure after the commit.*

The design lacks four things that [A5-R05](requirements.md#a5-r05) asks for: recovery of the coordinator, a timeout for votes, authenticated votes and decisions, and a defined action when a target fails after the commit. For votes and decisions, only access control per device is described.

## Not drawn

The staged rollout to the fleet is not drawn as a separate diagram. The only primary source ([S31](../../studies.md#s31)) outlines the sequence in its Figs. 1 and 2, without metrics or thresholds. It appears here as flow [F15](#f15).
