# Attack-defense trees

This file shows, as trees, how an attacker may reach three goals at installation, and which proposed defenses stand in the way. The trees add no new content: they arrange the [threats](threats.md) and [mitigations](mitigations.md) of the stage. The first two are drawn in parts, so that they can be read on the page. [Back to the stage overview](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. A/B pair: two copies of the system storage, one active and one inactive.

## Legend

| Drawing | Meaning |
| --- | --- |
| Pink rounded node | An attack step, or the goal of the attacker at the top. Under a defense, it shows where that defense falls short |
| Darker pink, thick dashed border | An attack step that the model marks as open: no proposed mitigation answers it |
| Light orange, thin dashed border | A precondition: it must hold for the attack to work |
| Green box | A defense that prevents the attack, or a group of defenses that work together |
| White box, green border | A defense that only **detects** the attack or **recovers** from it. It does not stop the attack by itself |
| Solid arrow | Breaks a node into its parts. **OR**: any part is enough. **AND**: all parts are needed |
| Dotted line with a circle | The lower node counters the upper one: a defense against an attack, or an attack that defeats a defense |

The identifiers under a label name the threat (T) or the mitigation (M). All of these defenses are only designs in the primary studies, so a defense in a tree does not mean that it was shown to work. Some steps, such as a power loss or a failed participant, are faults rather than deliberate actions. They are drawn as attack steps because they lead to the same result.

| Tree | Goal of the attacker | Threats | Mitigations |
| --- | --- | --- | --- |
| [Tree 1](#tree-1-activate-an-image-other-than-the-intended-working-one) | Activate an image other than the intended, working one | [T1](threats.md#t1), [T4](threats.md#t4), [T6](threats.md#t6), [T7](threats.md#t7), [T12](threats.md#t12) | [M2](mitigations.md#m2), [M4](mitigations.md#m4), [M6](mitigations.md#m6), [M7](mitigations.md#m7), [M9](mitigations.md#m9) |
| [Tree 2](#tree-2-leave-a-vehicle-bricked-unsafe-or-inconsistent) | Leave a vehicle bricked, unsafe or inconsistent | [T2](threats.md#t2), [T3](threats.md#t3), [T4](threats.md#t4), [T5](threats.md#t5), [T6](threats.md#t6), [T8](threats.md#t8), [T11](threats.md#t11) | [M1](mitigations.md#m1), [M3](mitigations.md#m3), [M4](mitigations.md#m4), [M5](mitigations.md#m5), [M9](mitigations.md#m9) |
| [Tree 3](#tree-3-keep-the-fleet-on-faulty-or-outdated-software-unnoticed) | Keep the fleet on faulty or outdated software, unnoticed | [T8](threats.md#t8), [T9](threats.md#t9), [T10](threats.md#t10) | [M8](mitigations.md#m8) |

Together, the three trees cover the 12 threats and the nine mitigations of the stage.

## Tree 1: Activate an image other than the intended, working one

Five routes lead to the activation of a wrong image: a downgrade ([T1](threats.md#t1)), a forced revert ([T6](threats.md#t6)), a faulty image that passes the checks before installation ([T4](threats.md#t4)), a swap of the staged image ([T7](threats.md#t7)), and tampering with the installer or the boot selection ([T12](threats.md#t12)). The defenses against the downgrade and the swap are partial and only designed. The forced revert and the tampering have no defense at all. The automatic revert, which recovers from a faulty image, is itself an open path to a forced revert.

### 1a. The five routes

```mermaid
flowchart TD
  n1(["<b>OR</b> Make the target activate an image other than the intended, working one"]):::atk
  n2(["Install an older, validly signed image<br/><i>T1</i>"]):::atk
  n3["Reject a package whose version is not higher than the installed one<br/><i>M6 · Prevents</i>"]:::def
  n4(["Downgrade through the revert, which the version check does not cover<br/><i>T6</i>"]):::open
  n5(["Force the device to revert to a vulnerable previous image<br/><i>T6</i>"]):::open
  n6(["Get a faulty image activated and kept<br/><i>T4 · tree 1b</i>"]):::atk
  n7(["Replace the staged image after it passed verification<br/><i>T7 · tree 1c</i>"]):::atk
  n8(["Alter the installer, bootloader, health-check logic or boot selection<br/><i>T12 · tree 1c</i>"]):::atk
  n1 --> n2
  n2 -.-o n3
  n3 -.-o n4
  n1 --> n5
  n1 --> n6
  n1 --> n7
  n1 --> n8
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

[T6](threats.md#t6) appears both as a route of its own and as the attack that defeats [M6](mitigations.md#m6) here and [M9](mitigations.md#m9) in tree 1b. This is intended, since the defense that recovers the device is also the path that is abused.

### 1b. A faulty image is activated and kept (T4)

```mermaid
flowchart TD
  n1(["<b>AND</b> Get a faulty image activated and kept"]):::atk
  n2(["A defective but validly signed image is released and installed<br/><i>T4</i>"]):::pre
  n3(["Commit the image with no post-activation check<br/><i>T4</i>"]):::atk
  n4["<b>AND</b> Health check after activation, with automatic revert and telemetry"]:::def
  n5["Health check on first boot, within a time window<br/><i>M4 · Detects</i>"]:::det
  n6["Automatic revert to the previous partition when the check fails<br/><i>M9 · Recovers</i>"]:::det
  n7(["Make the new image fail its check so the device reverts<br/><i>T6</i>"]):::open
  n8["Outcome and health telemetry to the backend<br/><i>M7 · Detects</i>"]:::det
  n1 --> n2
  n1 --> n3
  n3 -.-o n4
  n4 --> n5
  n4 --> n6
  n6 -.-o n7
  n4 --> n8
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

[M4](mitigations.md#m4), [M9](mitigations.md#m9) and [M7](mitigations.md#m7) are drawn as one group, because the health check only detects and the recovery depends on the revert. M7 informs the backend and does not stop the image by itself.

### 1c. The staged image is replaced (T7), or the target is altered (T12)

```mermaid
flowchart TD
  n1(["Replace the staged image after it passed verification<br/><i>T7</i>"]):::atk
  n2["Protected storage for packages held by the coordinator<br/><i>M2 · Prevents</i>"]:::def
  n3(["<b>OR</b> Change the image after the protected copy is checked"]):::atk
  n4(["Compromise the coordinator that holds the package<br/><i>T7</i>"]):::atk
  n5(["Swap the image between the hash check and activation<br/><i>T7</i>"]):::atk
  n1 -.-o n2
  n2 -.-o n3
  n3 --> n4
  n3 --> n5
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

```mermaid
flowchart TD
  n1(["<b>AND</b> Alter the installer, bootloader, health-check logic or boot selection"]):::atk
  n2(["Gain code execution with write access on the target<br/><i>T12</i>"]):::pre
  n3(["Alter the installer, bootloader, health-check logic or boot selection<br/><i>T12</i>"]):::open
  n1 --> n2
  n1 --> n3
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

[S27](../../studies.md#s27) names secure boot and partition isolation in a figure, without a mechanism (Fig. 3), so they are not drawn as defenses. No primary study describes a second check of the image at activation.

## Tree 2: Leave a vehicle bricked, unsafe or inconsistent

The attacker wants a target that no longer works, that was updated in an unsafe state, or that does not match the other targets of the same update. Recovery from an interrupted write or a failed boot rests on designed or claimed defenses and is not exercised by any primary study, and the revert can be forced ([T6](threats.md#t6)). The commit across several ECUs has no stated message authentication and no defined case for a failure after the commit ([T3](threats.md#t3), [T11](threats.md#t11)), and the readiness inputs are not authenticated ([T5](threats.md#t5)), so these branches stay open.

### 2a. The four branches

```mermaid
flowchart TD
  n1(["<b>OR</b> Leave a vehicle bricked, unsafe or inconsistent across its targets"]):::atk
  n2(["Brick a target during its installation<br/><i>T2 · tree 2b</i>"]):::atk
  n3(["Fail a participant or coordinator during a multi-ECU installation<br/><i>T3 · tree 2c</i>"]):::atk
  n4(["Install in an unsafe vehicle state or with forged readiness inputs<br/><i>T5 · tree 2d</i>"]):::atk
  n5(["<b>OR</b> Forge, alter or replay votes or commit decisions, or use a compromised coordinator"]):::atk
  n6(["Forge, alter or replay a vote or commit decision<br/><i>T11</i>"]):::open
  n7(["Use a compromised coordinator to select an inconsistent set of parts<br/><i>T11</i>"]):::open
  n1 --> n2
  n1 --> n3
  n1 --> n4
  n1 --> n5
  n5 --> n6
  n5 --> n7
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

The messages of the commit are assumed to be unprotected because [S08](../../studies.md#s08) describes no authentication for individual votes or decisions [review inference]. It only restricts which devices may communicate with a zone controller.

### 2b. A target is bricked (T2)

```mermaid
flowchart TD
  n1(["<b>AND</b> Brick a target during its installation<br/><i>T2</i>"]):::atk
  n2(["Leave no valid fallback image during the installation<br/><i>T2</i>"]):::pre
  n3["Install into the inactive partition of an A/B pair<br/><i>M3 · Prevents</i>"]:::def
  n4(["Interrupt the boot-selection switch, which no study tests<br/><i>T2</i>"]):::open
  n5(["<b>OR</b> Interrupt the installation or activate a defective image<br/><i>T2</i>"]):::atk
  n6(["Interrupt the image write or boot switch with power or link loss<br/><i>T2</i>"]):::atk
  n7["Pre-installation energy check before the write<br/><i>M5 · Prevents</i>"]:::def
  n8(["Lower the energy level after the one-time check<br/><i>T2</i>"]):::open
  n9(["Activate a defective image that fails to boot<br/><i>T2</i>"]):::atk
  n10["<b>AND</b> Health check detects, then the revert restores the previous image"]:::def
  n11["First-boot health check within a time window<br/><i>M4 · Detects</i>"]:::det
  n12(["Pass the first-boot health check with a defective image<br/><i>T4</i>"]):::open
  n13["Automatic revert to the previous partition on a failed check<br/><i>M9 · Recovers</i>"]:::det
  n14(["Make the health check fail so the device reverts to an old image<br/><i>T6</i>"]):::open
  n1 --> n2
  n2 -.-o n3
  n3 -.-o n4
  n1 --> n5
  n5 --> n6
  n6 -.-o n7
  n7 -.-o n8
  n5 --> n9
  n9 -.-o n10
  n10 --> n11
  n11 -.-o n12
  n10 --> n13
  n13 -.-o n14
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

[M7](mitigations.md#m7) is left out, since it reports the failure but stops neither the failure nor the revert.

### 2c. A multi-ECU installation fails halfway (T3)

```mermaid
flowchart TD
  n1(["Fail a participant or coordinator during a multi-ECU installation<br/><i>T3</i>"]):::atk
  n2["Two-phase commit across participants with hash check and vote<br/><i>M1 · Prevents</i>"]:::def
  n3(["<b>OR</b> Defeat the commit protocol after a fault or a forged message"]):::atk
  n4(["Crash the coordinator before the commit<br/><i>T3</i>"]):::open
  n5(["Leave a participant silent so it never votes<br/><i>T8</i>"]):::open
  n6(["Fail a participant after the commit<br/><i>T3</i>"]):::open
  n7(["Forge a vote or commit decision on the in-vehicle network<br/><i>T11</i>"]):::open
  n1 -.-o n2
  n2 -.-o n3
  n3 --> n4
  n3 --> n5
  n3 --> n6
  n3 --> n7
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

[M1](mitigations.md#m1) also covers [T2](threats.md#t2) when the failure comes before the commit. No defense is proposed for an ECU that stays on a different image than the others after the commit.

### 2d. The vehicle is in an unsafe state (T5)

```mermaid
flowchart TD
  n1(["<b>OR</b> Install in an unsafe vehicle state or with forged readiness inputs"]):::atk
  n2(["Start installation in a state the readiness check cannot verify<br/><i>T5</i>"]):::atk
  n3["Pre-installation check of energy, stationary and ignition state<br/><i>M5 · Prevents</i>"]:::def
  n4(["Forge an unauthenticated readiness input that the check trusts<br/><i>T5</i>"]):::open
  n5(["Start installation while the vehicle is moving<br/><i>T5</i>"]):::atk
  n6["Installation only when the vehicle is stationary<br/><i>M5 · Prevents</i>"]:::def
  n1 --> n2
  n2 -.-o n3
  n3 -.-o n4
  n1 --> n5
  n5 -.-o n6
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

[M5](mitigations.md#m5) appears twice because it answers both steps, but it trusts its inputs. The stationary condition can therefore be bypassed in the same way, by a forged input.

## Tree 3: Keep the fleet on faulty or outdated software, unnoticed

The attacker keeps the fleet on faulty or outdated software and hides it. Nothing proposed answers the blocking of installation ([T8](threats.md#t8)). A faulty update for the whole fleet ([T9](threats.md#t9)) is answered only by a staged rollout ([M8](mitigations.md#m8)), whose criteria and rollback on the vehicle are not described. Nothing protects the installation logs ([T10](threats.md#t10)), so the failure can go unnoticed.

```mermaid
flowchart TD
  n1(["<b>AND</b> Keep the fleet on faulty or outdated software, and let it go unnoticed"]):::atk
  n2(["<b>OR</b> Keep the fleet on faulty or outdated software"]):::atk
  n3(["Freeze or block installation indefinitely<br/><i>T8</i>"]):::open
  n4(["Deploy a faulty or malicious update to the whole fleet at once<br/><i>T9</i>"]):::atk
  n5["Two-phase fleet rollout with subset validation and automated rollback<br/><i>M8 · Prevents</i>"]:::def
  n6(["Defective release passes subset validation<br/><i>T9</i>"]):::atk
  n7(["Erase or alter installation logs so the failure is not noticed<br/><i>T10</i>"]):::open
  n1 --> n2
  n2 --> n3
  n2 --> n4
  n4 -.-o n5
  n5 -.-o n6
  n1 --> n7
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f5b7b1,stroke:#c0392b,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

The root is an AND because the goal includes that the failure goes unnoticed. The erasure of logs is not a precondition of the failure itself. [M7](mitigations.md#m7) is not drawn against the erasure of logs, since it reports only what the device says about itself. The step that defeats [M8](mitigations.md#m8) rests on the fact that no result shows a bad update caught in the test group.
