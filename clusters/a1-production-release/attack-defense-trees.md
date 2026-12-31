# Attack-defense trees

This file shows, in four trees, how an attacker may reach a goal at the production and release stage, and what stands in the way. The trees add no new threats or mitigations: they arrange the [threats](threats.md) and [mitigations](mitigations.md) of this stage by goal. Together they cover all 15 threats. [Back to the stage overview](README.md).

**Abbreviations.** CI/CD: continuous integration and continuous delivery, the automated chain that builds and publishes software. SBOM: software bill of materials, the list of components inside a piece of software.

## How to read the trees

A tree is read from left to right. It starts with the goal of the attacker and splits it into steps. A defense is attached to the step it answers, and a further attack may defeat that defense.

| Mark | Meaning |
| --- | --- |
| Red rounded box | Attack: a goal or a step |
| Dark red box, thick dashed border | Attack that no mitigation of this stage answers |
| Light orange box, dashed border | Precondition of the attack |
| Green box | Defense that prevents, or a group with at least one that does |
| White box, green border | Defense that only detects or recovers |
| Gray box | Drawn in another part of the same tree |
| Solid arrow | A step or a defense is made of these parts |
| Dotted line that ends in a dot | The box on the right answers the box on the left: a defense against an attack, or an attack against a defense |
| **OR** | Any one of the parts is enough |
| **AND** | All parts are needed |

**A defense that detects or recovers does not stop the attack by itself.** It makes the attack visible or repairs its effect later. Where such a defense is the only one, the attacker still reaches the goal, at least for some time.

The word *partial* in parentheses marks a defense that covers only part of the threat, and *checked on the device* one that lies outside this stage.

## <a id="a1-adt1"></a>A1-ADT1: Malicious or vulnerable code in a legitimately signed release

**Threats covered:** [T1](threats.md#t1), [T2](threats.md#t2), [T3](threats.md#t3), [T13](threats.md#t13), [T14](threats.md#t14).

The attacker wants bad content to reach a release before or at the point where it is signed. Most entry routes have no defense: manipulated source code, a push to the branch that is signed automatically, a compromise of the build, and incompatible modules from different suppliers. The defenses that exist either detect (assessment, status polling, component list, signed manifest) or act only at the release gate and the registration gate. A package that was built wrongly before the gate, or replaced after approval, is not stopped by them.

[M10](mitigations.md#m10), which binds an artifact to a commit and a build, is not drawn. It only supports an investigation of [T1](threats.md#t1) and [T3](threats.md#t3), and neither prevents nor detects them.

### Part 1: overview

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 16, "rankSpacing": 28, "padding": 8, "wrappingWidth": 170}}}%%
flowchart LR
  n1(["<b>OR</b> Get malicious or vulnerable code into a release that is legitimately signed"])
  class n1 atk
  n2(["<b>OR</b> Introduce malicious code before signing"])
  class n2 atk
  n3(["Manipulate source code or a component as a supplier or insider<br/><i>T1</i>"])
  class n3 open
  n4(["Push a change to the branch that is signed automatically<br/><i>T1</i>"])
  class n4 open
  n5(["Include a vulnerable or malicious third-party component<br/><i>T2, in part 2</i>"])
  class n5 part
  n6(["Compromise the build or CI/CD pipeline so a malicious binary is signed<br/><i>T3</i>"])
  class n6 open
  n7(["Swap the package or assessment result between approval and release<br/><i>T13</i>"])
  class n7 atk
  n8["Automatic release gate checks the assessed status is unchanged since approval<br/><i>M8 · Prevents</i>"]
  class n8 def
  n9(["Replace the package itself after approval<br/><i>T13</i>"])
  class n9 atk
  n10(["Release components that are mismatched, incomplete or incompatible<br/><i>T14, in part 3</i>"])
  class n10 part
  n2 --> n3
  n2 --> n4
  n1 --> n2
  n1 --> n5
  n1 --> n6
  n8 -.-o n9
  n7 -.-o n8
  n1 --> n7
  n1 --> n10
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f1948a,stroke:#922b21,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef part fill:#e5e7e9,stroke:#777,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### Part 2: third-party components (T2)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 16, "rankSpacing": 28, "padding": 8, "wrappingWidth": 170}}}%%
flowchart LR
  n1(["<b>OR</b> Include a vulnerable or malicious third-party component"])
  class n1 atk
  n2(["Ship a package containing a known-vulnerable component<br/><i>T2</i>"])
  class n2 atk
  n3["<b>OR</b> Independent assessment and automatic release gate"]
  class n3 def
  n4["Independent third-party vulnerability assessment with signed result<br/><i>M5 · Detects</i>"]
  class n4 det
  n5["Automatic release gate validating assessment result and certificate status<br/><i>M8 · Prevents</i>"]
  class n5 def
  n6(["Keep deploying a component later found vulnerable<br/><i>T2</i>"])
  class n6 atk
  n7["<b>OR</b> Post-release assessment status polling and response"]
  class n7 det
  n8["Poll assessment-certificate status and notify responsible parties<br/><i>M6 · Detects</i>"]
  class n8 det
  n9["Pre-agreed per-package response policy<br/><i>M7 · Recovers</i>"]
  class n9 det
  n10["SBOM stored with each release for tracing affected releases<br/><i>M11 · Detects</i>"]
  class n10 det
  n3 --> n4
  n3 --> n5
  n2 -.-o n3
  n1 --> n2
  n7 --> n8
  n7 --> n9
  n7 --> n10
  n6 -.-o n7
  n1 --> n6
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f1948a,stroke:#922b21,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef part fill:#e5e7e9,stroke:#777,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### Part 3: mismatched or incompatible components (T14)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 16, "rankSpacing": 28, "padding": 8, "wrappingWidth": 170}}}%%
flowchart LR
  n1(["<b>OR</b> Release components that are mismatched, incomplete or incompatible"])
  class n1 atk
  n2(["Release an image, manifest or SBOM that do not match or are incomplete<br/><i>T14</i>"])
  class n2 atk
  n3["<b>OR</b> Integrity and completeness checks before storage, with signed manifest"]
  class n3 def
  n4["Registration gate checks image, manifest and SBOM before storage<br/><i>M14 · Prevents</i>"]
  class n4 def
  n5(["Registration gate not run, or run under no specified policy<br/><i>T14</i>"])
  class n5 atk
  n6["Signed release manifest with version, target and hash<br/><i>M15 · Detects<br/>(checked on the device)</i>"]
  class n6 det
  n7(["Release modules from different suppliers that are incompatible<br/><i>T14</i>"])
  class n7 open
  n4 -.-o n5
  n3 --> n4
  n3 --> n6
  n2 -.-o n3
  n1 --> n2
  n1 --> n7
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f1948a,stroke:#922b21,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef part fill:#e5e7e9,stroke:#777,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

The studies do not say who runs the registration gate or under what policy, so the gate itself can be skipped.

## <a id="a1-adt2"></a>A1-ADT2: An unapproved release is published as genuine

**Threats covered:** [T4](threats.md#t4), [T5](threats.md#t5), [T7](threats.md#t7), [T8](threats.md#t8), [T9](threats.md#t9), [T10](threats.md#t10), [T12](threats.md#t12), [T15](threats.md#t15).

The attacker either obtains the signing key and publishes through one of three server paths, or is an insider who abuses legitimate authority. The first path is open at its first step: the key can be taken from the build machine or its secret store, which the source study places out of scope. Every detecting defense on the server paths fails if the monitor or its alert fails ([T12](threats.md#t12)). The insider path has only an allowlist, which does not stop an insider who is on it, and no defense that detects.

### Part 1: overview

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 16, "rankSpacing": 28, "padding": 8, "wrappingWidth": 130}}}%%
flowchart LR
  n1(["<b>OR</b> Get a release the release authority did not approve signed and published as genuine"])
  class n1 atk
  n2(["<b>AND</b> Sign and publish a malicious release with a stolen signing key"])
  class n2 atk
  n3(["Obtain the release signing key<br/><i>T4</i>"])
  class n3 pre
  n4["<b>OR</b> Keep the signing key out of reach"]
  class n4 def
  n5["Hardware-protected key storage<br/><i>M1 · Prevents</i>"]
  class n5 def
  n6["Signing key released only to the signing step<br/><i>M9 · Prevents<br/>(partial)</i>"]
  class n6 def
  n7(["Steal the key from the runner or its secret store<br/><i>T4</i>"])
  class n7 atk
  n8(["Publish the malicious release through a server<br/><i>T7, T8, T9, in part 2</i>"])
  class n8 part
  n9(["Sign and publish a release with legitimate signing authority<br/><i>T5</i>"])
  class n9 atk
  n10["On-chain allowlist of signer and publisher accounts<br/><i>M13 · Prevents<br/>(partial)</i>"]
  class n10 def
  n11(["<b>OR</b> Sign while staying inside the allowlist"])
  class n11 atk
  n12(["Sign as an allowlisted insider<br/><i>T5</i>"])
  class n12 atk
  n13(["Sign anonymously so the signer cannot be identified<br/><i>T15</i>"])
  class n13 atk
  n4 --> n5
  n6 -.-o n7
  n4 --> n6
  n3 -.-o n4
  n2 --> n3
  n2 --> n8
  n1 --> n2
  n11 --> n12
  n11 --> n13
  n10 -.-o n11
  n9 -.-o n10
  n1 --> n9
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f1948a,stroke:#922b21,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef part fill:#e5e7e9,stroke:#777,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### Part 2: the three server paths

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 16, "rankSpacing": 28, "padding": 8, "wrappingWidth": 170}}}%%
flowchart LR
  n1(["<b>OR</b> Publish the malicious release through a server"])
  class n1 atk
  n2(["Publish through an unapproved server<br/><i>T7</i>"])
  class n2 atk
  n3["<b>OR</b> Signer and server allowlist with logged-signing detection"]
  class n3 def
  n4["On-chain allowlist of signer and publisher accounts<br/><i>M13 · Prevents<br/>(partial)</i>"]
  class n4 def
  n5(["Sign with an allowlisted account or skip the allowlist<br/><i>T7</i>"])
  class n5 atk
  n6["Transparency log with monitoring and notification<br/><i>M2 · Detects</i>"]
  class n6 det
  n7(["Monitor or notification fails or is delayed<br/><i>T12</i>"])
  class n7 open
  n8(["Publish the malicious release on the legitimate server<br/><i>T8</i>"])
  class n8 atk
  n9["<b>AND</b> Detect the malicious release and revoke it after detection"]
  class n9 det
  n10["Transparency log with monitoring and notification<br/><i>M2 · Detects</i>"]
  class n10 det
  n11(["Monitor or notification fails or is delayed<br/><i>T12</i>"])
  class n11 open
  n12["Revoke the firmware and rotate the publisher signing key<br/><i>M12 · Recovers</i>"]
  class n12 det
  n13(["Forge the key-replacement update with the stolen key<br/><i>T4</i>"])
  class n13 atk
  n14(["Serve valid firmware to the publisher and malicious firmware to devices<br/><i>T9</i>"])
  class n14 atk
  n15["<b>AND</b> Detect split view through the log and its auditors"]
  class n15 det
  n16["Transparency log with monitoring and notification<br/><i>M2 · Detects</i>"]
  class n16 det
  n17(["Monitor or notification fails or is delayed<br/><i>T12</i>"])
  class n17 open
  n18["Independent auditors with gossip or consensus<br/><i>M3 · Detects</i>"]
  class n18 det
  n19(["Log equivocates and hides the split view<br/><i>T10</i>"])
  class n19 atk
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
  n16 -.-o n17
  n15 --> n16
  n18 -.-o n19
  n15 --> n18
  n14 -.-o n15
  n1 --> n14
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f1948a,stroke:#922b21,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef part fill:#e5e7e9,stroke:#777,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

On the first path, only the allowlist ([M13](mitigations.md#m13)) prevents; the log ([M2](mitigations.md#m2)) makes the release visible. On the third path, the auditors ([M3](mitigations.md#m3)) help only if the log also shows different views to different parties. On all three, detection needs devices that refuse a release without a proof of inclusion.

## <a id="a1-adt3"></a>A1-ADT3: A known vulnerability stays deployed with no response

**Threats covered:** [T2](threats.md#t2), [T11](threats.md#t11).

The goal is that a release with a known vulnerability stays in use and nobody reacts. If the vulnerability is already known at release, the assessment and the gate stop it, but only if the assessment finds it. If it is disclosed after deployment, everything depends on the response, which detects and recovers but does not prevent. In both cases, the time between the disclosure and a patched package remains open.

### Part 1: overview

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 16, "rankSpacing": 28, "padding": 8, "wrappingWidth": 170}}}%%
flowchart LR
  n1(["<b>OR</b> Keep a known-vulnerable release deployed with no response"])
  class n1 atk
  n2(["<b>AND</b> Release a known-vulnerable package that passes the gate and is not answered"])
  class n2 atk
  n3(["Include a component already known to be vulnerable<br/><i>T2</i>"])
  class n3 atk
  n4["Independent third-party assessment with signed result<br/><i>M5 · Detects</i>"]
  class n4 det
  n5(["Vulnerability missed by the assessment<br/><i>T2</i>"])
  class n5 open
  n6(["Pass the release gate with the vulnerable package<br/><i>T2</i>"])
  class n6 atk
  n7["Automatic release gate on signed assessment result and certificate status<br/><i>M8 · Prevents</i>"]
  class n7 def
  n8(["Ship a vulnerability disclosed after the gate ran<br/><i>T11</i>"])
  class n8 atk
  n9(["Leave a disclosed vulnerability unanswered in the deployed release<br/><i>T2</i>"])
  class n9 atk
  n10["Detect revoked assessment and apply pre-agreed response<br/><i>M6, M7, M11, part 2</i>"]
  class n10 part
  n11(["<b>AND</b> Vulnerability is disclosed after deployment and no response follows in time"])
  class n11 atk
  n12(["Vulnerability disclosed after deployment<br/><i>T11</i>"])
  class n12 pre
  n13(["No response reaches the deployed release in time<br/><i>T11</i>"])
  class n13 atk
  n14["Detect revoked assessment and apply pre-agreed response<br/><i>M6, M7, M11, part 2</i>"]
  class n14 part
  n4 -.-o n5
  n3 -.-o n4
  n2 --> n3
  n7 -.-o n8
  n6 -.-o n7
  n2 --> n6
  n9 -.-o n10
  n2 --> n9
  n1 --> n2
  n11 --> n12
  n13 -.-o n14
  n11 --> n13
  n1 --> n11
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f1948a,stroke:#922b21,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef part fill:#e5e7e9,stroke:#777,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

### Part 2: the response to a disclosed vulnerability

This part belongs to both gray boxes above.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 16, "rankSpacing": 28, "padding": 8, "wrappingWidth": 170}}}%%
flowchart LR
  n1["<b>OR</b> Detect revoked assessment and apply pre-agreed response"]
  class n1 det
  n2["<b>AND</b> Poll assessment-certificate status and run the pre-agreed response"]
  class n2 det
  n3["Poll assessment-certificate status and notify responsible parties<br/><i>M6 · Detects</i>"]
  class n3 det
  n4["Pre-agreed per-package response policy<br/><i>M7 · Recovers</i>"]
  class n4 det
  n5["SBOM stored with each release to find affected releases<br/><i>M11 · Detects</i>"]
  class n5 det
  n6(["Patch window between disclosure and a patched package<br/><i>T11</i>"])
  class n6 open
  n2 --> n3
  n2 --> n4
  n1 --> n2
  n1 --> n5
  n1 -.-o n6
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f1948a,stroke:#922b21,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef part fill:#e5e7e9,stroke:#777,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

The component list ([M11](mitigations.md#m11)) only finds affected releases faster. It is not a response on its own. The disclosure itself has no defense; the defenses act on what follows.

## <a id="a1-adt4"></a>A1-ADT4: An unauthorized signing goes undetected or cannot be attributed

**Threats covered:** [T6](threats.md#t6), [T10](threats.md#t10), [T12](threats.md#t12), [T15](threats.md#t15).

Four routes lead to this goal, and any of them is enough:

- the signing leaves no verifiable record ([T6](threats.md#t6)), which is noticed only if devices check the proof of inclusion;
- the log misbehaves ([T10](threats.md#t10)): nothing protects the gateway through which a ledger is queried;
- the monitor or its alert fails or is delayed ([T12](threats.md#t12)), for which there is no defense;
- an anonymous signer cannot be held to account ([T15](threats.md#t15)), which the allowlist addresses only in part.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 16, "rankSpacing": 28, "padding": 8, "wrappingWidth": 170}}}%%
flowchart LR
  n1(["<b>OR</b> Unauthorized signing or release goes undetected or cannot be attributed"])
  class n1 atk
  n2(["Sign without leaving a verifiable record<br/><i>T6</i>"])
  class n2 atk
  n3["Transparency log with signed proof of inclusion, monitoring and publisher notification<br/><i>M2 · Detects</i>"]
  class n3 det
  n4(["Client accepts a release without checking its inclusion proof<br/><i>T6</i>"])
  class n4 atk
  n5(["<b>OR</b> Transparency log misbehaves"])
  class n5 atk
  n6(["Log presents different views of the release history to different parties<br/><i>T10</i>"])
  class n6 atk
  n7["Independent log auditors with gossip or consensus<br/><i>M3 · Detects</i>"]
  class n7 det
  n8(["Run the centralized log without working auditors<br/><i>T10</i>"])
  class n8 atk
  n9(["Log issues an inclusion proof for an entry it never includes<br/><i>T10</i>"])
  class n9 atk
  n10["Follow-up check that a promised inclusion appeared in the log<br/><i>M4 · Detects</i>"]
  class n10 det
  n11(["Compromise or take down the ledger query gateway<br/><i>T10</i>"])
  class n11 open
  n12(["<b>OR</b> Monitor or notification fails or is delayed"])
  class n12 atk
  n13(["Monitor is absent or compromised<br/><i>T12</i>"])
  class n13 open
  n14(["Alert is delayed, dropped or altered<br/><i>T12</i>"])
  class n14 open
  n15(["Anonymous signer cannot be held to account<br/><i>T15</i>"])
  class n15 atk
  n16["On-chain allowlist of signer accounts; unlisted requests rejected<br/><i>M13 · Prevents<br/>(partial)</i>"]
  class n16 def
  n17(["<b>OR</b> Attack that defeats the allowlist or the attribution"])
  class n17 atk
  n18(["Allowlisted developer signs anonymously<br/><i>T15</i>"])
  class n18 atk
  n19(["Off-chain identity governance leaves ring members unidentified<br/><i>T15</i>"])
  class n19 atk
  n3 -.-o n4
  n2 -.-o n3
  n1 --> n2
  n7 -.-o n8
  n6 -.-o n7
  n5 --> n6
  n9 -.-o n10
  n5 --> n9
  n5 --> n11
  n1 --> n5
  n12 --> n13
  n12 --> n14
  n1 --> n12
  n17 --> n18
  n17 --> n19
  n16 -.-o n17
  n15 -.-o n16
  n1 --> n15
  classDef atk fill:#fde2e1,stroke:#c0392b,color:#000
  classDef open fill:#f1948a,stroke:#922b21,stroke-width:3px,stroke-dasharray:5 3,color:#000
  classDef pre fill:#fdf2e9,stroke:#c0392b,stroke-dasharray:3 3,color:#000
  classDef part fill:#e5e7e9,stroke:#777,color:#000
  classDef def fill:#d5f5e3,stroke:#1e8449,color:#000
  classDef det fill:#ffffff,stroke:#1e8449,stroke-width:2px,color:#000
```

## Threats and mitigations by tree

| Tree | Threats | Mitigations |
| --- | --- | --- |
| [A1-ADT1](#a1-adt1) | [T1](threats.md#t1), [T2](threats.md#t2), [T3](threats.md#t3), [T13](threats.md#t13), [T14](threats.md#t14) | [M5](mitigations.md#m5), [M6](mitigations.md#m6), [M7](mitigations.md#m7), [M8](mitigations.md#m8), [M11](mitigations.md#m11), [M14](mitigations.md#m14), [M15](mitigations.md#m15) |
| [A1-ADT2](#a1-adt2) | [T4](threats.md#t4), [T5](threats.md#t5), [T7](threats.md#t7), [T8](threats.md#t8), [T9](threats.md#t9), [T10](threats.md#t10), [T12](threats.md#t12), [T15](threats.md#t15) | [M1](mitigations.md#m1), [M2](mitigations.md#m2), [M3](mitigations.md#m3), [M9](mitigations.md#m9), [M12](mitigations.md#m12), [M13](mitigations.md#m13) |
| [A1-ADT3](#a1-adt3) | [T2](threats.md#t2), [T11](threats.md#t11) | [M5](mitigations.md#m5), [M6](mitigations.md#m6), [M7](mitigations.md#m7), [M8](mitigations.md#m8), [M11](mitigations.md#m11) |
| [A1-ADT4](#a1-adt4) | [T6](threats.md#t6), [T10](threats.md#t10), [T12](threats.md#t12), [T15](threats.md#t15) | [M2](mitigations.md#m2), [M3](mitigations.md#m3), [M4](mitigations.md#m4), [M13](mitigations.md#m13) |

[M10](mitigations.md#m10) is the only mitigation in no tree, for the reason given with the first one. The role of [M8](mitigations.md#m8) against a stolen key of the assessment service ([T4](threats.md#t4)) is not drawn either; it is in the [mitigation list](mitigations.md#m8).
