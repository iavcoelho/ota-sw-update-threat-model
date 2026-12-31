# Gaps

This file compares how the 12 studies install, activate and recover, and lists what they leave open (research question RQ5). [Back to the stage overview](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. MCU: microcontroller unit. A/B pair: two copies of the system storage, one active and one inactive. CRC: cyclic redundancy check, a test for accidental errors in data. TPM NV index: a protected value stored in a security chip. AUTOSAR: a standard software architecture for vehicle ECUs. ESP32: a low-cost microcontroller.

"No study" means none of the 12 studies of the stage, and "no primary study" means none of [S08](../../studies.md#s08), [S27](../../studies.md#s27), [S31](../../studies.md#s31) and [S39](../../studies.md#s39). The label [review inference] marks what this review concluded and no study states.

## How each design installs, activates and recovers

The primary studies come first, then the secondary studies in the order of their identifiers.

| Study | Install unit and atomicity | Activation and post-install check | Recovery after failure | Version rule at install | Preconditions and rollout |
| --- | --- | --- | --- | --- | --- |
| [S08](../../studies.md#s08) | Several zone controllers; two-phase commit led by the central vehicle computer | Program entry switched, active on reboot; vehicle diagnostic afterwards (no criteria) | Release resources (e.g. erase the new image) if any vote fails; none after the commit | None | None |
| [S27](../../studies.md#s27) | One system per A/B pair; multi-ECU future work | Watchdog on first boot; telemetry | Revert to the previous partition | Equal or lower version rejected; counter in tamper-resistant memory | Battery, stationary, ignition off; progressive update staging named (§II-C) |
| [S31](../../studies.md#s31) | Fleet; leader-follower consensus | "Local validation checks" (not described) | Rollback on failed validation or problems (Fig. 1); vehicle side not described; 8.2 s reported | Not described | 30% test group, metrics check, then gradual rollout (Figs. 1 and 2) |
| [S39](../../studies.md#s39) | One ESP32; dual partition | Validation before switching; "unstable" triggers revert | Revert to the previous partition | Version check claimed | None |
| [S03](../../studies.md#s03) | Device group; group synchronization | Boot check (no panic or watchdog timeout) and functionality check | A/B with watchdog, retries up to a limit | Lower versions prohibited by the server (no device-side counter described) | None at installation |
| [S10](../../studies.md#s10) | One ESP32; dual partition | Version, hash and signature checked during extraction; secure boot assumed | Abort before switching | Monotonic version on the device; version signed | None |
| [S11](../../studies.md#s11) | One device | Not described | One-sentence claim | Equal or higher than the on-chain highest version; stored after integrity validation | None |
| [S13](../../studies.md#s13) | Campaign of a central update coordinator (AUTOSAR; not described) | Coordinator "verifying the results" (standard duty) | Coordinator rollback, named only | Client asks only for later versions | Criticality class; stationary by default, but the administrator may mark updates as installable while moving |
| [S25](../../studies.md#s25) | Several ECUs; independent installs, joint gate | Hardware-rooted attestation of every ECU before driving | Safe state held; no version restore | None at install (a policy counter revokes attestation policies) | Driving inhibited for the whole update until attested |
| [S26](../../studies.md#s26) | One target ECU per authorization | Not covered | Not covered | TPM NV index (inconsistently specified) | Battery, driving inhibit, checked once |
| [S28](../../studies.md#s28) | One MCU; bank swap | Self-test after reboot | Revert on failed self-test (claimed) | Downgrade refused (version comparison not described) | None |
| [S29](../../studies.md#s29) | Two nodes updated independently; two rotating slots | CRC per block | Load the slot-1 version on repeated CRC failure | Gateway compares versions | None |

## Gaps

The gaps are grouped by topic. Together they cover every threat that is not mitigated ([T6](threats.md#t6), [T8](threats.md#t8), [T10](threats.md#t10), [T11](threats.md#t11), [T12](threats.md#t12)) and every `Gap` cell of the [STRIDE table](threats.md#stride-per-element).

### The recovery path is almost never exercised

No study cuts power during flashing or switching, boots a deliberately broken image, or triggers a watchdog revert.

Injecting faults on the A/B path, such as power cuts during the write and the switch, would close this gap.

### Installation across several controllers is a sketch

*Threats [T3](threats.md#t3), [T8](threats.md#t8), [T11](threats.md#t11); asset [AS05](system-model.md#as05); elements [P1](diagrams.md#p1), [P2](diagrams.md#p2), [DS5](diagrams.md#ds5), [F5](diagrams.md#f5), [F7](diagrams.md#f7), [F8](diagrams.md#f8).*

- [S08](../../studies.md#s08) assumes a trustworthy coordinator that is always available. It describes no authentication of individual votes or commits, only a restriction to authorized devices ([T11](threats.md#t11), not mitigated). It gives no timeout for a silent participant ([T8](threats.md#t8), not mitigated) and has no recovery if a controller fails after the commit.
- [S13](../../studies.md#s13) (a central update coordinator) and [S31](../../studies.md#s31) (edge rollback coordination) name coordinated activation or rollback without a protocol.
- [S25](../../studies.md#s25) blocks driving until all ECUs attest. This detects a partial update but does not prevent or undo it.
- No primary study names tampering with a package while it is dispatched over the in-vehicle network as a threat ([F5](diagrams.md#f5)). [S08](../../studies.md#s08) only restricts which devices may send one to a zone controller, and the controller then compares a hash of unstated source.

### Protection against downgrades and recovery pull against each other

*Threat [T6](threats.md#t6), not mitigated; assets [AS03](system-model.md#as03), [AS04](system-model.md#as04); elements [DS4](diagrams.md#ds4), [F11](diagrams.md#f11), [P3](diagrams.md#p3).*

- [S27](../../studies.md#s27), [S03](../../studies.md#s03) and [S39](../../studies.md#s39) each pair a strict version rule with a revert or fallback, and do not say when the version state advances.
- [S11](../../studies.md#s11) stores the version state after integrity validation and describes no confirmation step, so a later revert would meet a counter that has already moved [review inference].
- The revocation fallback of [S03](../../studies.md#s03) moves a device to an older version with no check on the device.
- An automatic, unauthenticated revert can also be abused: making the new image fail its health check brings back the vulnerable one ([T6](threats.md#t6)). No study considers this.
- No primary study grounds tampering with the recovery copy itself ([DS3](diagrams.md#ds3), tampering).

### "Healthy" is barely defined

- [S03](../../studies.md#s03) gives coarse criteria (no panic or watchdog timeout, essential functions run, a retry limit and a group time-out) without values or test content.
- The watchdog of [S27](../../studies.md#s27) and the self-test of [S28](../../studies.md#s28) have no criteria, and [S39](../../studies.md#s39) says only that an "unstable" device reverts.
- No study gives a numeric boot timeout or says who confirms the new image.

### Verification and activation are separated in time

*Threat [T7](threats.md#t7), partially mitigated; [T12](threats.md#t12), not mitigated; assets [AS01](system-model.md#as01), [AS02](system-model.md#as02), [AS07](system-model.md#as07); elements [P2](diagrams.md#p2), [P3](diagrams.md#p3), [DS2](diagrams.md#ds2), [F9a](diagrams.md#f9a), [F10](diagrams.md#f10).*

Images are verified, staged and activated later, often after a reboot, and the boot and recovery logic has no stated protection.

- Secure boot would check the image again at activation, but [S27](../../studies.md#s27) names it (with partition isolation) only in a figure, without a mechanism, and [S10](../../studies.md#s10) assumes it rather than shows it ([T7](threats.md#t7), [T12](threats.md#t12), [A5-R09](requirements.md#a5-r09)).
- The measurement of [S25](../../studies.md#s25) at boot detects a swapped image only after activation.
- [S08](../../studies.md#s08) checks the signature at the telematics unit, while the zone controller only compares a hash.
- No primary study says what protects the installer, the bootloader, the health-check logic or the boot selection against tampering ([T12](threats.md#t12)).

### Installation logs have no protection against tampering

*Threat [T10](threats.md#t10), not mitigated; asset [AS10](system-model.md#as10); elements [P1](diagrams.md#p1) to [P4](diagrams.md#p4), [DS6](diagrams.md#ds6), [F14](diagrams.md#f14).*

[S08](../../studies.md#s08) names repudiation and stores diagnostic data in protected storage by undisclosed means (Table 2), and [S27](../../studies.md#s27) names audit logging (Fig. 3) and error logs (Fig. 1) and claims audit logging in §V-C. Neither describes how a log is kept from being erased or altered. [S11](../../studies.md#s11) and [S28](../../studies.md#s28) record on a ledger, as secondary support only.

### Disclosure of information is not considered at installation

*Every I cell: [P1](diagrams.md#p1) to [P4](diagrams.md#p4), [DS1a](diagrams.md#ds1a) to [DS7](diagrams.md#ds7), [F1](diagrams.md#f1) to [F17](diagrams.md#f17).*

No primary study considers disclosure of the staged image, the recovery image, the version state, the logs or the telemetry. The disclosure entry of [S08](../../studies.md#s08) is about the wireless link of the telematics unit, and that of [S27](../../studies.md#s27) (Fig. 3, key leakage and traffic analysis) is about the channel and the keys. Both belong to other stages. Whether firmware can be read from the inactive slot is an open question.

### Safe state and preconditions are partial

*Threat [T5](threats.md#t5), partially mitigated.*

- No primary study defines a safe state for an incomplete update. The secondary study [S25](../../studies.md#s25) is the only design with one, and holds the driving inhibit for the whole update.
- [S26](../../studies.md#s26) authenticates its condition answers but assumes that the trusted components of the condition ECUs cannot be compromised, and checks the conditions once, at authorization.
- [S27](../../studies.md#s27) states no source or authentication for its battery, stationary and ignition inputs, and its text and its Fig. 2 disagree on when it checks them.
- [S13](../../studies.md#s13) permits installation while moving, as an administrator setting.
- No study defines how a vehicle leaves the update-ready state after a failed update. [S25](../../studies.md#s25) and [S26](../../studies.md#s26) exclude denial of service, S25 on the grounds that the safe state is the default, and [S03](../../studies.md#s03) leaves freeze attacks unsolved ([T8](threats.md#t8)).

### Staged rollout rests on one study that leaves it undefined

*Threat [T9](threats.md#t9), partially mitigated.*

[S31](../../studies.md#s31) is the only staged-rollout design. It outlines a 30% test group, a metrics check and a rollback on failure (Figs. 1 and 2), but it gives no metric, no threshold and no rollback mechanism on the vehicle. [S27](../../studies.md#s27) states the risk for the whole fleet (§I) and names progressive update staging without a mechanism.

### Other STRIDE cells without a grounded threat

Each of these stays open until a primary study addresses it.

- **Spoofing and repudiation of the external entities**: S for [E1](diagrams.md#e1) (backend), [E2](diagrams.md#e2) (fleet rollout management), [E4](diagrams.md#e4) (incoming package) and [E5](diagrams.md#e5) (vehicle functions), and R for E1 to E5. The threat model of [S31](../../studies.md#s31) names compromised edge validation nodes (§5.1), which belong to another stage.
- **Boot monitor and reporting**: spoofing of [P3](diagrams.md#p3) and [P4](diagrams.md#p4), tampering with P4 (false or suppressed reports, treated in the stage on device-side identity), and elevation of privilege on [P1](diagrams.md#p1) and P4.
- **Tampering with flows**: [F9b](diagrams.md#f9b), [F12](diagrams.md#f12), [F13](diagrams.md#f13), [F16](diagrams.md#f16) and [F17](diagrams.md#f17).
- **Denial of service**: [P4](diagrams.md#p4), the stores [DS1a](diagrams.md#ds1a), [DS4](diagrams.md#ds4) and [DS6](diagrams.md#ds6), and the flows [F1](diagrams.md#f1) to [F4](diagrams.md#f4), [F9b](diagrams.md#f9b), [F12](diagrams.md#f12) to [F14](diagrams.md#f14) and [F16](diagrams.md#f16).

## Limitations and future work stated by the studies

- **[S08](../../studies.md#s08)** leaves the implementation on AUTOSAR and SOME/IP, a communication protocol for vehicle networks, to future work.
- **[S27](../../studies.md#s27)** leaves hardware-in-the-loop validation and the extension to zonal and central-compute architectures to future work, so it does not address atomicity across ECUs. It also places physical access (the OBD-II diagnostic port and direct ECU connections) outside its threat boundary (§IV-B).
- **[S31](../../studies.md#s31)** reports that beyond 200 vehicles its consensus overhead, edge coordination latency and leader-selection complexity grow (§6.1).
- **[S39](../../studies.md#s39)** plans cloud hosting, anomaly detection and delta updates, which do not concern installation.

## Limits of this model

- [T6](threats.md#t6) (forced revert) and several details of the threats and mitigations are inferences of this review and are labeled as such. They are not published attacks.
- The integrity of the boot selection and of the boot and recovery logic ([T12](threats.md#t12)) has no requirement of its own. Only [S27](../../studies.md#s27) Fig. 3 grounds it, by naming secure boot and partition isolation without a mechanism.
- The model does not cover how a forged rollout order could originate from a compromised edge validation node. That part of the threat model of [S31](../../studies.md#s31) concerns the distribution side, and only the order that reaches the vehicle ([F15](diagrams.md#f15)) is considered here.
- The secondary studies were read for installation, activation and recovery content only.
- The data-flow diagram combines the four primary designs into one. No single study contains all of its elements.
