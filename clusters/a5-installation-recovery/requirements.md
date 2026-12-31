# Requirements

This file lists the 12 security requirements of the installation, activation and recovery stage (research question RQ1), each with the study sections it was derived from, how the studies support or contradict it, and which mitigations meet it. [Back to the stage overview](README.md).

**Abbreviations.** A/B partitions: two copies of the system storage, one active and one inactive. ECU: electronic control unit, one of the computers of a vehicle. HTTPS: the encrypted web protocol. CRC: cyclic redundancy check, a test for accidental errors in data. UN R156: the United Nations regulation on vehicle software updates.

## How to read the list

The words MUST and SHOULD mark what is mandatory and what is recommended. The **basis** says how each requirement relates to the primary studies:

- **Reported**: a primary study describes this property as part of its design.
- **Claimed**: a primary study asserts it, without showing how.
- **Inferred**: this review derived it from what the primary studies leave open or name as a threat. No study states it in this form.

Seven requirements are reported ([A5-R01](#a5-r01), [A5-R02](#a5-r02), [A5-R04](#a5-r04), [A5-R06](#a5-r06), [A5-R07](#a5-r07), [A5-R10](#a5-r10), [A5-R11](#a5-r11)) and five are inferred ([A5-R03](#a5-r03), [A5-R05](#a5-r05), [A5-R08](#a5-r08), [A5-R09](#a5-r09), [A5-R12](#a5-r12)). Two clauses of A5-R07 are also inferred. **Met by** names the mitigations that satisfy the requirement. "On paper" is a reminder that every one of these mitigations is only a design in the primary studies.

## Requirement list

| ID | Short name | Requirement | Basis | Met by |
| --- | --- | --- | --- | --- |
| <a id="a5-r01"></a>A5-R01 | A bootable image at every point | An installation failure, including power loss while the new image is written or the boot selection is switched, MUST NOT leave the device inoperable: a valid, bootable image MUST exist at every point. | Reported: [S27](../../studies.md#s27) §III-D;<br>Claimed: [S39](../../studies.md#s39) §III | Partly: [M3](mitigations.md#m3), [M9](mitigations.md#m9) |
| <a id="a5-r02"></a>A5-R02 | No downgrade at installation | The device or its in-vehicle trust anchor MUST keep an installed-version state that cannot be lowered or reset without authorization, and MUST refuse to install a lower version, comparing against version information that is authenticated with the package. A check at a gateway, server or owner does not satisfy this. | Reported: [S27](../../studies.md#s27) §III-B;<br>Claimed: [S39](../../studies.md#s39) §III | Yes, on paper: [M6](mitigations.md#m6) |
| <a id="a5-r03"></a>A5-R03 | Revert kept apart from downgrade | Reverting to the previous image after a failed activation MUST be distinguished from a downgrade. The anti-rollback state SHOULD advance only once the new image is confirmed healthy, and any deliberate fallback to an older version MUST be authorized by the release authority. | Inferred: [S27](../../studies.md#s27) §§III-B, III-D;<br>[S39](../../studies.md#s39) §III | No |
| <a id="a5-r04"></a>A5-R04 | All-or-nothing installation across controllers | Updates whose parts depend on each other across ECUs or devices MUST be installed atomically: every participant commits, or every participant keeps or restores its previous version. | Reported: [S08](../../studies.md#s08) Two Phase Commit subsection, Fig. 2 | Partly: [M1](mitigations.md#m1) |
| <a id="a5-r05"></a>A5-R05 | Commit protocol defined for failures and authenticated | The atomic-commit protocol MUST define what happens when the coordinator fails, when a participant never votes and when a participant fails after the commit. Votes and commit messages MUST be authenticated. | Inferred: [S08](../../studies.md#s08) | No |
| <a id="a5-r06"></a>A5-R06 | Health check and automatic revert | After activation, the device MUST check, against defined criteria and within a defined time, that the new image is healthy, and MUST revert automatically if the check fails. | Reported: [S27](../../studies.md#s27) §III-D;<br>Claimed: [S39](../../studies.md#s39) §III | Partly: [M4](mitigations.md#m4), [M9](mitigations.md#m9) |
| <a id="a5-r07"></a>A5-R07 | Safe preconditions for the whole installation | Installation MUST start only when its preconditions hold for its whole duration: enough energy to finish, vehicle stationary, and ignition off for powertrain ECUs. The precondition inputs MUST be authenticated. | Reported: [S27](../../studies.md#s27) §III-D;<br>Inferred (duration and input authentication): S27 §III-D | Partly: [M5](mitigations.md#m5) |
| <a id="a5-r08"></a>A5-R08 | Interrupted transfer leaves the active image alone | An interrupted transfer MUST NOT change the active image. | Inferred: [S39](../../studies.md#s39) §III;<br>[S27](../../studies.md#s27) §III-D | Yes, on paper: [M3](mitigations.md#m3) |
| <a id="a5-r09"></a>A5-R09 | No activation of an altered staged image | A staged image that has changed since it was verified MUST NOT be activated. | Inferred: [S08](../../studies.md#s08) Table 1 | Partly: [M2](mitigations.md#m2) |
| <a id="a5-r10"></a>A5-R10 | Outcome reported to the backend | Installation success, failure and any revert MUST be reported to the backend. | Reported: [S27](../../studies.md#s27) §III-D;<br>[S08](../../studies.md#s08) §II | Yes, on paper: [M7](mitigations.md#m7) |
| <a id="a5-r11"></a>A5-R11 | Staged release to the fleet | Fleet updates SHOULD be released in stages: first to a subset under monitored conditions, then more widely on defined promotion criteria, with an automatic fleet-wide halt and rollback when failures exceed a threshold. | Reported: [S31](../../studies.md#s31) Abstract, §2.1, Figs. 1 and 2 | Partly: [M8](mitigations.md#m8) |
| <a id="a5-r12"></a>A5-R12 | Tamper-evident installation logs | Installation and recovery events MUST be logged so that the record cannot be erased or altered undetected, to support fault tracing and forensics. | Inferred: [S08](../../studies.md#s08) Table 1;<br>[S27](../../studies.md#s27) Fig. 3, §V-C | No |

## Support, counter-examples and limits

In this section, "no study" means none of the 12 studies of the stage. The label [review inference] marks what this review concluded and no study states.

### A5-R01: A bootable image at every point

A/B partitions: [S27](../../studies.md#s27) design; [S39](../../studies.md#s39) claims a dual partition, described in text but not shown. [S08](../../studies.md#s08) erases the new image if any participant fails before the commit, and does not say whether the old image survives the commit. [S31](../../studies.md#s31)'s "dual-redundant" modules are not described. Supported by [S10](../../studies.md#s10) and [S28](../../studies.md#s28) (dual partition or bank swap), [S03](../../studies.md#s03) (A/B, design) and [S29](../../studies.md#s29) (rotating slots that keep a copy of the current version, with no stated recovery for a power cut during the write to the application slot). No study cuts power during a write or a switch, none shows how the switch of the boot selection is made atomic (S03 claims atomic A/B updates, §III-D), and none boots a faulty image to exercise the fallback; S29 shows one fallback after a failed transfer (Fig. 6). [S25](../../studies.md#s25) notes that UN R156 accepts a safe state instead of a restored version, Appendix B.

### A5-R02: No downgrade at installation

Described: [S27](../../studies.md#s27), which keeps the version in tamper-resistant memory. Claimed, not shown: [S39](../../studies.md#s39). Not addressed: [S08](../../studies.md#s08), [S31](../../studies.md#s31). Supported by [S10](../../studies.md#s10) (on the device, with signature-protected version metadata), [S28](../../studies.md#s28) (version comparison not described), [S26](../../studies.md#s26) (hardware counter, specified inconsistently) and [S11](../../studies.md#s11). Server-level rule only: [S03](../../studies.md#s03). Gateway only: [S29](../../studies.md#s29).

### A5-R03: Revert kept apart from downgrade

[S27](../../studies.md#s27) and [S39](../../studies.md#s39) pair a strict version rule with an automatic revert without saying when the version state advances, and S39 uses "rollback" for both. No study meets this requirement. Counter-cases among the secondaries: [S11](../../studies.md#s11) stores the version state after integrity validation, with no confirmation step, and [S03](../../studies.md#s03)'s revocation fallback moves a device to an older version without a device-side check.

### A5-R04: All-or-nothing installation across controllers

Described by [S08](../../studies.md#s08), across zone controllers. Not addressed: [S27](../../studies.md#s27) (one system per partition pair), [S39](../../studies.md#s39) (single device). [S31](../../studies.md#s31) names fleet-level rollback coordination without a protocol. Supported by [S03](../../studies.md#s03) (group synchronization) and [S13](../../studies.md#s13) (a central update coordinator, named without a protocol); [S25](../../studies.md#s25) blocks driving until all ECUs attest, which detects an inconsistent install afterwards but does not prevent it.

### A5-R05: Commit protocol defined for failures and authenticated

[S08](../../studies.md#s08) defines none of the failure cases. It lets only certified and authorized devices communicate with a zone controller (Table 2), without a protocol, and describes no authentication of individual votes or decisions.

### A5-R06: Health check and automatic revert

Watchdog without criteria or a timeout value: [S27](../../studies.md#s27). Revert when the device becomes "unstable", with no criterion: [S39](../../studies.md#s39). Diagnostic after restart, with no criteria or action: [S08](../../studies.md#s08). Supported by [S03](../../studies.md#s03) (coarse criteria with a retry limit and a group time-out, design) and [S28](../../studies.md#s28) (self-test, claimed). No study gives a numeric timeout.

### A5-R07: Safe preconditions for the whole installation

[S27](../../studies.md#s27) states no input authentication, and its text and its Fig. 2 disagree on when the conditions are checked: the text says before activation, the figure before the write to the inactive partition; neither shows that they hold for the whole duration. Not addressed: [S08](../../studies.md#s08), [S31](../../studies.md#s31), [S39](../../studies.md#s39). Supported by [S26](../../studies.md#s26) (signed condition answers, checked once at authorization) and [S25](../../studies.md#s25) (driving inhibited for the whole update). Counter-example: [S13](../../studies.md#s13), where the administrator may mark updates as installable while moving.

### A5-R08: Interrupted transfer leaves the active image alone

[S39](../../studies.md#s39) halts the update when Wi-Fi or the HTTPS session fails. [S27](../../studies.md#s27) writes to the inactive partition while the vehicle runs. Supported by [S10](../../studies.md#s10), for a Wi-Fi cut during download. Counter-case: [S29](../../studies.md#s29), whose failed transfer leaves an invalid application slot that is reflashed from slot 1 (Fig. 6) [review inference]. [S31](../../studies.md#s31)'s contribution on "partial network failures" is not described.

### A5-R09: No activation of an altered staged image

[S08](../../studies.md#s08) names tampering with packages stored in the central vehicle computer, protects that storage by undisclosed means, and has the zone controller compare only a hash of unstated source. Not addressed: [S31](../../studies.md#s31), [S39](../../studies.md#s39). [S27](../../studies.md#s27) names secure boot and partition isolation in Fig. 3 without a mechanism. [S10](../../studies.md#s10) assumes secure boot without showing it, and [S25](../../studies.md#s25)'s boot-time measurement detects a swapped image only after activation.

### A5-R10: Outcome reported to the backend

Telemetry of the outcome and health: [S27](../../studies.md#s27). A diagnostic system that reports through the telematics unit: [S08](../../studies.md#s08). [S31](../../studies.md#s31) names health reporting by the vehicles without detail. Not addressed: [S39](../../studies.md#s39). Supported by [S28](../../studies.md#s28), [S29](../../studies.md#s29) and [S03](../../studies.md#s03) (status reports) and [S25](../../studies.md#s25) (attested state).

### A5-R11: Staged release to the fleet

[S31](../../studies.md#s31) outlines a rollout to a 30% test group, a check of performance metrics that gates the rest of the fleet, and a rollback when validation fails or monitoring finds problems. It names no metric and no threshold; the defined criteria, the threshold and the fleet-wide halt are this review's inference. [S27](../../studies.md#s27) names "progressive update staging" only, §II-C.

### A5-R12: Tamper-evident installation logs

[S08](../../studies.md#s08) names repudiation as a threat and stores diagnostic data in protected storage by undisclosed means (Table 2), without mentioning logs there; [S27](../../studies.md#s27) names audit logging against repudiation (Fig. 3), shows error logs in its post-update telemetry block (Fig. 1) and claims audit logging in §V-C, without a mechanism. Supported by [S11](../../studies.md#s11) and [S28](../../studies.md#s28) (on-chain records).

## What the requirements show together

The primary designs that address recovery agree that a valid image must stay available and that installation must not leave the device unusable ([A5-R01](#a5-r01)). [S27](../../studies.md#s27) states a rule against lower versions and [S39](../../studies.md#s39) claims one. Two secondary studies refuse an older version: [S10](../../studies.md#s10) on the device, and [S28](../../studies.md#s28) without a described version comparison ([A5-R02](#a5-r02)).

Three things remain largely unspecified:

- how recovery and the protection against downgrades fit together ([A5-R03](#a5-r03));
- what "healthy" means after activation ([A5-R06](#a5-r06)), which only the secondary study [S03](../../studies.md#s03) defines, and only coarsely;
- how several controllers commit together ([A5-R04](#a5-r04), [A5-R05](#a5-r05)).

Nine requirements are met by a mitigation, three of them in full ([A5-R02](#a5-r02), [A5-R08](#a5-r08), [A5-R10](#a5-r10)) and six in part. Three are met by none ([A5-R03](#a5-r03), [A5-R05](#a5-r05), [A5-R12](#a5-r12)). The gaps behind them are in [gaps.md](gaps.md).
