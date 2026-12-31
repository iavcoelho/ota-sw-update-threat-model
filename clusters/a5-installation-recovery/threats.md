# Threats

This file lists the 12 threats of the stage (research question RQ3), how each study treats them, and which element of the data-flow diagram each one reaches. [Back to the stage overview](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. A/B partitions: two copies of the system storage, one active and one inactive. CRC: cyclic redundancy check, a test for accidental errors in data. DoS: denial of service.

## How to read the table

**Capability** is what the attacker controls: **KEY**, a compromised signing key, an insider or the supply chain; **BACK**, a compromised backend or repository; **NET**, a network adversary on the delivery path; **INT**, a malicious intermediary (gateway, telematics unit, central vehicle computer, coordinator or edge node); **DEV**, a compromised or impersonated device or ECU. Failed installations are often accidents rather than attacks. Such cases carry the tag **fault**: power loss, a bad image or a lost link.

**STRIDE** letters: **S** spoofing, **T** tampering, **R** repudiation, **I** information disclosure, **D** denial of service, **E** elevation of privilege.

**Status** says whether the primary studies propose an answer. No threat of this stage is fully mitigated: seven are partially mitigated and five ([T6](#t6), [T8](#t8), [T10](#t10), [T11](#t11), [T12](#t12)) are not mitigated. The label [review inference] marks what this review concluded and no study states.

[T6](#t6) deserves a special note: it is an inference of this review, drawn from designs that pair a strict version rule with an automatic revert. It is not a published attack.

## Threat list

| ID | Threat | Assets | Capability | Attack type | STRIDE | Attack path and preconditions | Consequence | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="t1"></a>T1 | Downgrade to an older, validly signed image at install | [AS04](system-model.md#as04), [AS01](system-model.md#as01) | NET, INT, BACK | rollback | T | Attacker serves or replays an older package. Precondition: no monotonic version check on the device or its anchor. | Known vulnerabilities reinstalled. | [Partially mitigated](mitigations.md#t1-treatment) |
| <a id="t2"></a>T2 | Bricking by an interrupted or failed installation (power loss during flash or switch, corrupted write, image that fails to boot) | [AS01](system-model.md#as01), [AS03](system-model.md#as03), [AS11](system-model.md#as11) | fault; NET | bricking | D | Power or link lost while writing or switching, or a defective image activated. Precondition: no valid fallback image at that moment. | Device or ECU inoperable; vehicle functions lost. | [Partially mitigated](mitigations.md#t2-treatment) |
| <a id="t3"></a>T3 | Partial or inconsistent installation across ECUs after a participant or coordinator fault (some updated, some not) | [AS05](system-model.md#as05), [AS11](system-model.md#as11) | fault | bricking | D | A participant fails, the coordinator crashes, or a message is lost between the two phases of a multi-ECU update. Precondition: the update spans several ECUs and the protocol does not define the failure case. | Incompatible software mix; functions spanning several ECUs fail. | [Partially mitigated](mitigations.md#t3-treatment) |
| <a id="t4"></a>T4 | Activation of an image that is faulty but passes pre-install checks | [AS01](system-model.md#as01), [AS07](system-model.md#as07) | fault; KEY | bricking; arbitrary software | D | A validly signed but defective image is installed and committed with no post-activation check. | Device stays on a broken image. | [Partially mitigated](mitigations.md#t4-treatment) |
| <a id="t5"></a>T5 | Installation in an unsafe vehicle state, or with forged readiness inputs | [AS06](system-model.md#as06), [AS11](system-model.md#as11) | INT, DEV | spoofing/impersonation; bricking | S, T | Precondition inputs are forged or unchecked, or the policy allows installing while moving. | Installation while driving, or with too little energy to finish. | [Partially mitigated](mitigations.md#t5-treatment) |
| <a id="t6"></a>T6 | Forced revert to a vulnerable previous image | [AS03](system-model.md#as03), [AS07](system-model.md#as07), [AS04](system-model.md#as04) | DEV, NET | rollback | T, D | Attacker makes the new image fail its health check (crash, watchdog timeout, failed self-test, induced CRC failure) so the device reverts. Precondition: revert is automatic and unauthenticated. | The patched vulnerability returns without any downgrade being installed. The install-time version check ([M6](mitigations.md#m6)) does not apply, because a revert installs nothing. | [Not mitigated](mitigations.md#t6-treatment) |
| <a id="t7"></a>T7 | Tampering with the staged image between verification and activation | [AS02](system-model.md#as02) | DEV, INT | arbitrary software | T, E | An attacker with access to staging storage, including a compromised coordinator, swaps the image after it passed verification. | Unverified code activated. | [Partially mitigated](mitigations.md#t7-treatment) |
| <a id="t8"></a>T8 | Indefinite freeze or blocking of installation | [AS11](system-model.md#as11), [AS05](system-model.md#as05) | NET, INT, DEV | freeze; drop requests/DoS | D | The device is kept in an update-ready or waiting state, or a coordinator never commits. | Vehicle unusable or stuck on old software. | [Not mitigated](mitigations.md#t8-treatment) |
| <a id="t9"></a>T9 | Faulty or malicious update deployed fleet-wide at once | [AS09](system-model.md#as09), [AS11](system-model.md#as11) | KEY, BACK; fault | arbitrary software; bricking | D, T | Without staged rollout, one bad release reaches every vehicle together. | Fleet-wide outage or compromise. | [Partially mitigated](mitigations.md#t9-treatment) |
| <a id="t10"></a>T10 | Erasure or alteration of installation logs | [AS10](system-model.md#as10) | INT, DEV | tampering (logs) | R, T | Attacker deletes or edits logs after a successful attack. [S08](../../studies.md#s08) keeps diagnostic data in the central vehicle computer's storage. | Incident cannot be reconstructed. | [Not mitigated](mitigations.md#t10-treatment) |
| <a id="t11"></a>T11 | Forged, altered or replayed votes or commit decisions, or a compromised coordinator that selects an inconsistent set of parts or reports false votes | [AS05](system-model.md#as05), [AS11](system-model.md#as11) | INT, NET | spoofing/impersonation; mix-and-match | S, T | An attacker on the in-vehicle network, or a compromised coordinator or participant, forges or replays a vote or a commit or rollback decision. Precondition: a compromised authorized component, or a way past the zone controllers' device restriction, which has no stated protocol; no authentication of individual votes or decisions is described [review inference from [S08](../../studies.md#s08) Fig. 2, Table 2]. | Targets commit or discard against the true state: incompatible software mix; functions spanning several ECUs fail. | [Not mitigated](mitigations.md#t11-treatment) |
| <a id="t12"></a>T12 | Tampering with the installer, the bootloader, the health-check logic or the boot selection, so that a faulty image stays or an attacker-chosen image runs | [AS07](system-model.md#as07), [AS01](system-model.md#as01) | DEV | arbitrary software | T, E | An attacker with code execution on a target alters the code that installs, boots or recovers an image, or the boot selection itself. Precondition: a foothold with write access to that code or state. | A bad image is never reverted, or unverified code runs with the target's full privileges. | [Not mitigated](mitigations.md#t12-treatment) |

## How each study treats the threats

**Addressed**: the study describes an answer, in whole or in part. **Claimed**: asserted without a mechanism. **Named**: mentioned, not solved. **Excluded**: outside the attacker model of the study. Secondary studies are listed as support only.

| Threat | Primary studies | Secondary studies |
| --- | --- | --- |
| [T1](#t1) | Addressed: [S27](../../studies.md#s27). Claimed: [S39](../../studies.md#s39). Not addressed: [S08](../../studies.md#s08), [S31](../../studies.md#s31). | [S10](../../studies.md#s10) (on the device), [S28](../../studies.md#s28) (version comparison not described), [S26](../../studies.md#s26) (hardware counter specified inconsistently), [S11](../../studies.md#s11). [S03](../../studies.md#s03) (server-level rule only) and [S29](../../studies.md#s29) (gateway only) do not check on the device. |
| [T2](#t2) | Addressed: [S27](../../studies.md#s27) (A/B partitions with watchdog revert), [S08](../../studies.md#s08) (new image erased if a vote fails; nothing after the commit). Claimed: [S39](../../studies.md#s39), [S31](../../studies.md#s31) (automated rollback; the vehicle side is not described). | [S10](../../studies.md#s10) (a Wi-Fi cut during download, before switching), [S28](../../studies.md#s28) (revert claimed), [S03](../../studies.md#s03), [S29](../../studies.md#s29) (fallback after a repeated CRC failure, Fig. 6; handling of a power cut during the application-slot write not described). No study cuts power during a write or a switch. |
| [T3](#t3) | Addressed: [S08](../../studies.md#s08) (two-phase commit across zone controllers; coordinator crash and silent participant not covered [review inference]). Named, no protocol: [S31](../../studies.md#s31) (edge rollback coordination). Not addressed: [S27](../../studies.md#s27) (one system per partition pair), [S39](../../studies.md#s39) (single device). | [S03](../../studies.md#s03) (group synchronization), [S13](../../studies.md#s13) (a central update coordinator, not described). [S25](../../studies.md#s25) (driving blocked until all ECUs attest) detects a partial install only afterwards. |
| [T4](#t4) | Addressed: [S27](../../studies.md#s27) (watchdog). Claimed: [S39](../../studies.md#s39) ("unstable"). Named, not specified: [S08](../../studies.md#s08) (diagnostic after restart, with no criteria or action). Named, not described: [S31](../../studies.md#s31) (local validation checks and health monitoring). | [S03](../../studies.md#s03) (boot and functionality checks), [S28](../../studies.md#s28) (self-test, claimed). [S25](../../studies.md#s25) attests the expected version, not health. |
| [T5](#t5) | Addressed: [S27](../../studies.md#s27) (input source and authentication not stated). Not addressed: [S08](../../studies.md#s08), [S31](../../studies.md#s31), [S39](../../studies.md#s39). | [S26](../../studies.md#s26) (signed readiness answers, with compromise of the condition ECUs' trusted components excluded by assumption), [S25](../../studies.md#s25) (driving inhibited for the whole update). Allows installation while moving: [S13](../../studies.md#s13) (an administrator setting). |
| [T6](#t6) | Not addressed by any study [review inference]. | Related lever: [S03](../../studies.md#s03) (one failing device makes the group discard the update) [review inference]. The fallback of [S29](../../studies.md#s29) on repeated CRC failures reloads the version that was running (Fig. 5), so it blocks the update but does not lower the version [review inference]. |
| [T7](#t7) | Addressed: [S08](../../studies.md#s08) (names tampering with packages stored in the central vehicle computer; storage protected by undisclosed means; the zone controller compares a hash of unstated source). Named, no mechanism: [S27](../../studies.md#s27) (Fig. 3, secure boot and partition isolation, listed there against ECU compromise and code injection). Not addressed: [S31](../../studies.md#s31), [S39](../../studies.md#s39). | [S10](../../studies.md#s10) (secure boot assumed), [S25](../../studies.md#s25) (boot-time measurement detects a swap after activation; driving stays blocked). |
| [T8](#t8) | Not addressed: [S08](../../studies.md#s08) (no timeout for a participant that never votes) [review inference], [S27](../../studies.md#s27), [S31](../../studies.md#s31), [S39](../../studies.md#s39). | [S03](../../studies.md#s03) (the group synchronization times out and discards the package, no value given; freeze named, not solved). Excluded: [S25](../../studies.md#s25), [S26](../../studies.md#s26) (DoS). |
| [T9](#t9) | Addressed: [S31](../../studies.md#s31) (30% test group, metrics check and rollback outlined in Figs. 1 and 2; no metric or threshold). Named: [S27](../../studies.md#s27) (§I names the threat; §II-C names "progressive update staging"; §III has no staging mechanism, only telemetry that supports campaign monitoring, §III-D). Not addressed: [S08](../../studies.md#s08), [S39](../../studies.md#s39). | None. |
| [T10](#t10) | Named: [S08](../../studies.md#s08) (Table 1, repudiation; Table 2 protects stored diagnostic data by undisclosed means, without mentioning logs), [S27](../../studies.md#s27) (Fig. 3, audit logging against repudiation; Fig. 1, error logs; §V-C claims audit logging; no mechanism). Not named: [S31](../../studies.md#s31), [S39](../../studies.md#s39). | [S11](../../studies.md#s11) and [S28](../../studies.md#s28) (records on a ledger). |
| [T11](#t11) | Named, no mechanism: [S08](../../studies.md#s08) (only certified and authorized devices may communicate with a zone controller, Table 2; the votes and the coordinator are trusted [review inference]). Not addressed: [S27](../../studies.md#s27) (one system per partition pair), [S31](../../studies.md#s31), [S39](../../studies.md#s39). | None. |
| [T12](#t12) | Named, no mechanism: [S27](../../studies.md#s27) (Fig. 3, ECU compromise and code injection answered by secure boot and partition isolation). Not addressed: [S08](../../studies.md#s08), [S31](../../studies.md#s31), [S39](../../studies.md#s39). | [S10](../../studies.md#s10) (secure boot assumed). |

## What the studies say about the origin and the harm

These statements from the primary studies stand behind some of the threats:

- **[T1](#t1).** [S27](../../studies.md#s27) §IV-A describes replay attacks that use captured legitimate update sessions to deliver older firmware again.
- **[T2](#t2).** [S08](../../studies.md#s08) Table 1 says that the functions tied to a failed update "could cease to work properly".
- **[T3](#t3) and [T11](#t11).** [S08](../../studies.md#s08) (Two Phase Commit subsection) gives a braking update as its example, which may need four zone controllers to be updated together. A partial update would then leave a safety function inconsistent.
- **[T5](#t5).** [S27](../../studies.md#s27) §III-D requires the vehicle to be stationary, and trusts the inputs that say so.
- **[T7](#t7).** [S08](../../studies.md#s08) Table 1 names tampering with the packages stored in the central vehicle computer.
- **[T9](#t9).** [S27](../../studies.md#s27) §I says that one compromised update sent to millions of vehicles at once could cause widespread operational failure and safety hazards.
- **[T10](#t10).** [S08](../../studies.md#s08) Table 1 places the erasure of logs after a successful attack. It affects the investigation, not the operation of the vehicle.
- **[T12](#t12).** The attacker needs code execution on a target first, and then write access to the boot or recovery state [review inference].

## STRIDE per element

The rows are the elements and flows of the [level-1 data-flow diagram](diagrams.md). `n/a` means that the category does not apply to that type of element. External entities are checked for S and R, processes for all six, data stores for T, I and D (plus R for the log store [DS6](diagrams.md#ds6)), and data flows for T, I and D. `Gap` means that the category applies but no primary study grounds a threat.

Of the 113 cells that apply, 49 hold a threat and 64 are gaps (S 6, T 8, R 5, I 30, D 13, E 2). Every gap is discussed in [gaps.md](gaps.md).

| Element | Name | Type | S | T | R | I | D | E |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [E1](diagrams.md#e1) | Backend | External entity | Gap | n/a | Gap | n/a | n/a | n/a |
| [E2](diagrams.md#e2) | Fleet rollout management | External entity | Gap | n/a | Gap | n/a | n/a | n/a |
| [E3](diagrams.md#e3) | Vehicle-state sources | External entity | [T5](#t5) | n/a | Gap | n/a | n/a | n/a |
| [E4](diagrams.md#e4) | Incoming package | External entity | Gap | n/a | Gap | n/a | n/a | n/a |
| [E5](diagrams.md#e5) | Vehicle functions | External entity | Gap | n/a | Gap | n/a | n/a | n/a |
| [P1](diagrams.md#p1) | Installation manager / central update coordinator | Process | [T11](#t11) | [T7](#t7), [T11](#t11) | [T10](#t10) | Gap | [T3](#t3), [T8](#t8) | Gap |
| [P2](diagrams.md#p2) | Target installer | Process | [T11](#t11) | [T12](#t12) | [T10](#t10) | Gap | [T2](#t2), [T3](#t3), [T8](#t8) | [T12](#t12) |
| [P3](diagrams.md#p3) | Boot and health monitor | Process | Gap | [T12](#t12) | [T10](#t10) | Gap | [T2](#t2), [T4](#t4), [T6](#t6) | [T7](#t7), [T12](#t12) |
| [P4](diagrams.md#p4) | Diagnostics and reporting | Process | Gap | Gap | [T10](#t10) | Gap | Gap | Gap |
| [DS1a](diagrams.md#ds1a) | Staging storage, coordinator side | Data store | n/a | [T7](#t7) | n/a | Gap | Gap | n/a |
| [DS1b](diagrams.md#ds1b) | Staging storage, target inactive slot | Data store | n/a | [T7](#t7) | n/a | Gap | [T2](#t2) | n/a |
| [DS2](diagrams.md#ds2) | Active image and boot selection | Data store | n/a | [T1](#t1), [T12](#t12) | n/a | Gap | [T2](#t2), [T4](#t4) | n/a |
| [DS3](diagrams.md#ds3) | Previous known-good image | Data store | n/a | Gap | n/a | Gap | [T2](#t2) | n/a |
| [DS4](diagrams.md#ds4) | Installed-version state | Data store | n/a | [T1](#t1), [T6](#t6) | n/a | Gap | Gap | n/a |
| [DS5](diagrams.md#ds5) | Commit coordination state | Data store | n/a | [T11](#t11) | n/a | Gap | [T3](#t3), [T8](#t8) | n/a |
| [DS6](diagrams.md#ds6) | Installation and diagnostic logs | Data store | n/a | [T10](#t10) | [T10](#t10) | Gap | Gap | n/a |
| [DS7](diagrams.md#ds7) | Rollout policy and fleet state | Data store | n/a | [T9](#t9) | n/a | Gap | [T9](#t9) | n/a |
| [F1](diagrams.md#f1) | [E4](diagrams.md#e4) to [P1](diagrams.md#p1): verified package and signed version metadata | Data flow | n/a | [T1](#t1) | n/a | Gap | Gap | n/a |
| [F2](diagrams.md#f2) | [P1](diagrams.md#p1) to [DS1a](diagrams.md#ds1a): store package | Data flow | n/a | [T7](#t7) | n/a | Gap | Gap | n/a |
| [F3](diagrams.md#f3) | [E3](diagrams.md#e3) to [P1](diagrams.md#p1): battery charge, stationary, ignition state | Data flow | n/a | [T5](#t5) | n/a | Gap | Gap | n/a |
| [F4](diagrams.md#f4) | [P1](diagrams.md#p1) and [DS4](diagrams.md#ds4): read installed version, advance after confirmation | Data flow | n/a | [T1](#t1) | n/a | Gap | Gap | n/a |
| [F5](diagrams.md#f5) | [P1](diagrams.md#p1) to [P2](diagrams.md#p2): dispatch package | Data flow | n/a | Gap | n/a | Gap | [T8](#t8) | n/a |
| [F6](diagrams.md#f6) | [P2](diagrams.md#p2) to [DS1b](diagrams.md#ds1b): write image, compare hash | Data flow | n/a | [T7](#t7) | n/a | Gap | [T2](#t2) | n/a |
| [F7](diagrams.md#f7) | [P2](diagrams.md#p2) to [P1](diagrams.md#p1): vote | Data flow | n/a | [T11](#t11) | n/a | Gap | [T3](#t3), [T8](#t8) | n/a |
| [F8](diagrams.md#f8) | [P1](diagrams.md#p1) to [P2](diagrams.md#p2): commit or rollback decision | Data flow | n/a | [T11](#t11) | n/a | Gap | [T3](#t3), [T8](#t8) | n/a |
| [F9a](diagrams.md#f9a) | [P2](diagrams.md#p2) to [DS2](diagrams.md#ds2): switch boot selection | Data flow | n/a | [T12](#t12) | n/a | Gap | [T2](#t2) | n/a |
| [F9b](diagrams.md#f9b) | [P2](diagrams.md#p2) to [DS1b](diagrams.md#ds1b): erase staged image | Data flow | n/a | Gap | n/a | Gap | Gap | n/a |
| [F10](diagrams.md#f10) | [DS2](diagrams.md#ds2) to [P3](diagrams.md#p3): boot selected image | Data flow | n/a | [T12](#t12) | n/a | Gap | [T2](#t2), [T4](#t4) | n/a |
| [F11](diagrams.md#f11) | [DS3](diagrams.md#ds3) to [P3](diagrams.md#p3) to [DS2](diagrams.md#ds2): revert boot selection | Data flow | n/a | [T6](#t6) | n/a | Gap | [T6](#t6) | n/a |
| [F12](diagrams.md#f12) | [P3](diagrams.md#p3) to [P4](diagrams.md#p4): health result | Data flow | n/a | Gap | n/a | Gap | Gap | n/a |
| [F13](diagrams.md#f13) | [P4](diagrams.md#p4) to [E1](diagrams.md#e1): outcome and health telemetry | Data flow | n/a | Gap | n/a | Gap | Gap | n/a |
| [F14](diagrams.md#f14) | [P1](diagrams.md#p1), [P2](diagrams.md#p2), [P3](diagrams.md#p3) to [DS6](diagrams.md#ds6): installation and recovery events | Data flow | n/a | [T10](#t10) | n/a | Gap | Gap | n/a |
| [F15](diagrams.md#f15) | [E2](diagrams.md#e2) to [P1](diagrams.md#p1): rollout stage, rollback order | Data flow | n/a | [T9](#t9) | n/a | Gap | [T9](#t9) | n/a |
| [F16](diagrams.md#f16) | [P4](diagrams.md#p4) to [E2](diagrams.md#e2): health reports | Data flow | n/a | Gap | n/a | Gap | Gap | n/a |
| [F17](diagrams.md#f17) | [DS2](diagrams.md#ds2) to [E5](diagrams.md#e5): running software | Data flow | n/a | Gap | n/a | Gap | [T2](#t2) | n/a |
