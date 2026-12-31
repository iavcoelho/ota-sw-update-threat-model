# Mitigations

This file lists the nine mitigations that the primary studies propose for this stage (research question RQ4), the threats they answer, and what is left open for each threat. [Back to the stage overview](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. A/B pair: two copies of the system storage, one active and one inactive.

## How to read the table

**Type.** **Prevents**: stops the threat from succeeding. **Detects**: reveals it afterwards. **Recovers**: restores a good state afterwards. Six mitigations prevent ([M1](#m1), [M2](#m2), [M3](#m3), [M5](#m5), [M6](#m6), [M8](#m8)), two detect ([M4](#m4), [M7](#m7)) and one recovers ([M9](#m9)). A mitigation that detects or recovers does not stop the threat by itself.

**Protects** is the security property at stake, taken from the STRIDE category of the threat.

Each row is one mechanism. Items that a primary study only names, such as the secure boot, partition isolation and audit logging of [S27](../../studies.md#s27) Fig. 3, are recorded in [threats.md](threats.md) and are not counted as mitigations. Secondary studies appear only as support for a mechanism that a primary study proposes. The label [review inference] marks what this review concluded and no study states.

## Mitigation list

| ID | Mitigation | Type | Protects | Threats addressed | Requirements met |
| --- | --- | --- | --- | --- | --- |
| <a id="m1"></a>M1 | Two-phase commit across zone controllers: each participant writes the new image to a specific flash area, checks it against a hash and votes; on all completions the coordinator commits and each participant switches its program entry, otherwise each releases the resources (for example, erases the new image). The abort happens before any activation, so there is nothing to recover from. | Prevents | Availability | [T3](threats.md#t3), [T2](threats.md#t2) (failure before the commit) | [A5-R04](requirements.md#a5-r04) (partial) |
| <a id="m2"></a>M2 | Protected storage for update packages held by the central coordinator, by mechanisms the manufacturer keeps undisclosed | Prevents | Integrity | [T7](threats.md#t7) (partial) | [A5-R09](requirements.md#a5-r09) (partial) |
| <a id="m3"></a>M3 | Update written to the inactive partition of an A/B pair, so the running image is untouched until activation | Prevents | Availability | [T2](threats.md#t2) | [A5-R01](requirements.md#a5-r01) (partial: write phase only), [A5-R08](requirements.md#a5-r08) |
| <a id="m4"></a>M4 | Health check on the first boot after activation, within a time window (neither the criteria nor the value are given) | Detects | Availability | [T4](threats.md#t4), [T2](threats.md#t2) (image that fails to boot) | [A5-R06](requirements.md#a5-r06) (partial) |
| <a id="m5"></a>M5 | Pre-installation check of resources, battery state of charge and connectivity; installation only when the vehicle is stationary and, for powertrain ECUs, the ignition is off | Prevents | Availability | [T5](threats.md#t5), [T2](threats.md#t2) (too little energy to finish) | [A5-R07](requirements.md#a5-r07) (partial) |
| <a id="m6"></a>M6 | Installed version kept in tamper-resistant memory and compared with the version in the signed manifest; a package with an equal or lower version is rejected | Prevents | Integrity | [T1](threats.md#t1) | [A5-R02](requirements.md#a5-r02) |
| <a id="m7"></a>M7 | Post-installation telemetry of the outcome, health metrics and anomalies to the backend | Detects | Availability | [T2](threats.md#t2), [T4](threats.md#t4) (at the backend) | [A5-R10](requirements.md#a5-r10) |
| <a id="m8"></a>M8 | Two-phase fleet rollout: validation on a subset under controlled conditions, then gradual deployment with automated rollback, coordinated by edge validation nodes | Prevents | Availability | [T9](threats.md#t9) | [A5-R11](requirements.md#a5-r11) (partial) |
| <a id="m9"></a>M9 | Automatic revert to the previous partition when the first-boot health check fails | Recovers | Availability | [T2](threats.md#t2) (image that fails to boot), [T4](threats.md#t4) | [A5-R06](requirements.md#a5-r06) (partial), [A5-R01](requirements.md#a5-r01) (partial) |

## Sources and limits

| Mitigation | Source | Not covered |
| --- | --- | --- |
| [M1](#m1) | [S08](../../studies.md#s08) Two Phase Commit, Fig. 2; supported by [S03](../../studies.md#s03) §III-D (group synchronization) | Coordinator failure, a silent participant, message authentication and failure after the commit not covered ([A5-R05](requirements.md#a5-r05), [T8](threats.md#t8), [T11](threats.md#t11)); hash source unstated; the diagnostic after restart has no criteria or action ([T4](threats.md#t4)). |
| [M2](#m2) | [S08](../../studies.md#s08) Table 2 | Protection rests on secrecy; after storage only a hash of unstated source is checked, at the zone controller; a compromised coordinator is inside the boundary. |
| [M3](#m3) | [S27](../../studies.md#s27) §III-D; [S39](../../studies.md#s39) §III; supported by [S10](../../studies.md#s10) §§4.1, 4.2.5 (abort without partition switching on a Wi-Fi cut), [S28](../../studies.md#s28) §III-B (bank swap), [S29](../../studies.md#s29) §II-H (rotating slots keep a copy of the current version) | No study cuts power during the write or the switch, and none shows an atomic switch; [S39](../../studies.md#s39)'s description of where the image is staged is ambiguous ("memory or flash storage" in one place, an inactive partition in another). |
| [M4](#m4) | [S27](../../studies.md#s27) §III-D (watchdog with a defined timeout window); [S39](../../studies.md#s39) §III (device "becomes unstable"); supported by [S03](../../studies.md#s03) §III-D (boot and functionality checks), [S28](../../studies.md#s28) §§III-C, IV (self-test) | Health criteria and timeout value undefined; the check only detects, so a bad image is recovered only through [M9](#m9). |
| [M5](#m5) | [S27](../../studies.md#s27) §III-D; supported by [S26](../../studies.md#s26) §4.3.2 (signed condition answers), [S25](../../studies.md#s25) §3.1 (driving inhibited for the whole update) | Inputs trusted, not authenticated, so forged inputs ([T5](threats.md#t5)) are only partly covered; checked once, before activation. |
| [M6](#m6) | [S27](../../studies.md#s27) §III-B (the manifest also carries an expiry, as a complementary freshness check); [S39](../../studies.md#s39) §III (version check, claimed); supported by [S10](../../studies.md#s10) §4.2.5 (on the device; version metadata protected by the signature), [S28](../../studies.md#s28) Table IV (version comparison not described), [S26](../../studies.md#s26) §4.3.2 (hardware counter), [S11](../../studies.md#s11) §III-D (highest authorized version on a ledger) | Revert path not reconciled with the counter ([A5-R03](requirements.md#a5-r03)); [S39](../../studies.md#s39)'s check is not shown; rejecting an equal version also blocks reinstalling the current version to repair a corrupted image. |
| [M7](#m7) | [S27](../../studies.md#s27) §III-D; [S08](../../studies.md#s08) §II (diagnostic system reporting through the telematics unit); supported by [S03](../../studies.md#s03) §III-D (status kept in persistent memory and reported), [S28](../../studies.md#s28) §IV | Self-reported by the device; [S08](../../studies.md#s08) does not describe the report's content. |
| [M8](#m8) | [S31](../../studies.md#s31) Abstract, §2.1, Figs. 1 and 2; [S27](../../studies.md#s27) §II-C (named only) | The metrics, the thresholds and the vehicle-side rollback are not described; the test group is drawn from the best-positioned nodes, so it may not represent the fleet [review inference]; no result shows a bad update caught at the subset stage; the rollback success rate listed as a metric (§4.1) is not reported; the edge nodes run crash-fault consensus only [review inference]. |
| [M9](#m9) | [S27](../../studies.md#s27) §III-D (watchdog revert); [S39](../../studies.md#s39) §III (revert to the previous working firmware); supported by [S03](../../studies.md#s03) §III-D (fatal error cleans and rewrites partition B), [S28](../../studies.md#s28) §IV (revert on failed self-test, claimed) | When the version state advances is not stated, and an attacker who makes the check fail forces a revert ([A5-R03](requirements.md#a5-r03), [T6](threats.md#t6)); no study exercises a revert after an activated image fails to boot. |

## Status of each threat

**Mitigated**, **partially mitigated** and **not mitigated** are judged only on the mitigations above. No threat is fully mitigated. A threat that is not mitigated is an open gap. No primary study scopes one of these threats out as a whole. [S27](../../studies.md#s27) excludes only the physical variants, through the OBD-II port or direct ECU connections (§IV-B).

| Threat | Mitigations | Status | What remains |
| --- | --- | --- | --- |
| <a id="t1-treatment"></a> [T1](threats.md#t1) | [M6](#m6) | Partially mitigated | [S39](../../studies.md#s39) claims the check without describing it, and the revert path is not reconciled with it. |
| <a id="t2-treatment"></a> [T2](threats.md#t2) | [M3](#m3), [M1](#m1), [M5](#m5), [M4](#m4), [M9](#m9), [M7](#m7) | Partially mitigated | Power loss during the write or the switch, and failure after a commit, are not dealt with. |
| <a id="t3-treatment"></a> [T3](threats.md#t3) | [M1](#m1) | Partially mitigated | Coordinator failure and failure after the commit are not covered by [S08](../../studies.md#s08)'s sketch. |
| <a id="t4-treatment"></a> [T4](threats.md#t4) | [M4](#m4), [M9](#m9), [M7](#m7) | Partially mitigated | Health criteria and timeout are undefined. |
| <a id="t5-treatment"></a> [T5](threats.md#t5) | [M5](#m5) | Partially mitigated | The inputs are neither sourced nor authenticated. |
| <a id="t6-treatment"></a> [T6](threats.md#t6) | none | Not mitigated | No study considers an induced failure that forces a revert. |
| <a id="t7-treatment"></a> [T7](threats.md#t7) | [M2](#m2) | Partially mitigated | Covers the coordinator's copy only, by undisclosed means; no re-check at activation is described ([S27](../../studies.md#s27) names secure boot only). |
| <a id="t8-treatment"></a> [T8](threats.md#t8) | none | Not mitigated | No primary study defines a timeout or an exit from the waiting state. |
| <a id="t9-treatment"></a> [T9](threats.md#t9) | [M8](#m8) | Partially mitigated | Outlined without metrics, thresholds or a vehicle-side rollback, and no result shows a bad update caught in the test group. |
| <a id="t10-treatment"></a> [T10](threats.md#t10) | none | Not mitigated | [S27](../../studies.md#s27) names audit logging without a mechanism. |
| <a id="t11-treatment"></a> [T11](threats.md#t11) | none | Not mitigated | [M1](#m1) defines no message authentication. [S08](../../studies.md#s08)'s restriction to certified and authorized devices (Table 2) has no stated mechanism and does not cover a compromised coordinator. |
| <a id="t12-treatment"></a> [T12](threats.md#t12) | none | Not mitigated | [S27](../../studies.md#s27) names secure boot and partition isolation without a mechanism. |

## Requirements that no mitigation meets

[A5-R03](requirements.md#a5-r03) (keep a revert apart from a downgrade), [A5-R05](requirements.md#a5-r05) (define and authenticate the commit protocol) and [A5-R12](requirements.md#a5-r12) (tamper-evident logs) are met by none of the nine mitigations. See [gaps.md](gaps.md).
