# Per-study synthesis

This file summarizes what each study proposes, assumes and evaluates for installation, activation and recovery. The four primary studies come first, then what the eight secondary studies add, and finally one study that is cited for context only. A side-by-side comparison is in [gaps.md](gaps.md). [Back to the stage overview](README.md).

Names that a study gives to its own components are used only in this file. The label (review inference) marks what this review concluded and the study does not state. The secondary studies were read for installation, activation and recovery content only.

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. TPM: Trusted Platform Module, a security chip that stores keys. TLS: Transport Layer Security, the usual protection of internet connections; in mTLS both sides prove their identity. OEM: original equipment manufacturer, here the vehicle maker. A/B partitions: two copies of the system storage, one active and one inactive. CRC: cyclic redundancy check, a test for accidental errors in data. UAV: unmanned aerial vehicle, a drone. AUTOSAR: a standard software architecture for vehicle ECUs.

## Primary studies

### <a id="s08"></a>S08: two-phase commit for zonal architectures

[S08](../../studies.md#s08) is a two-page conference paper. It argues that work on the link between cloud and vehicle leaves "the secure flow of update packages towards the target components" unaddressed (§I). It models a zonal network, in which each controller owns a physical area of the vehicle. A Telematics Control Unit (TCU) downloads updates, a Vehicle Computer coordinates, and Zone Controllers own the vehicle areas. Its STRIDE table names one threat per category (Table 1). The denial-of-service entry is the update failure itself: functions tied to a failed update "could cease to work properly".

For each component, it proposes the following (Table 2):

- for the TCU, a virtual private network based on a public key infrastructure, with TLS;
- manufacturer public keys in a TPM 2.0 at the TCU, for the signature check;
- least privilege for the TCU;
- a solid-state drive in the Vehicle Computer for secure storage, about which it adds: "Note that manufacturers should not disclose the adopted protection mechanisms";
- Zone Controllers that accept packages only from certified and authorized devices.

Its contribution to this stage is "the Two Phase Commit mechanism to ensure update atomicity within zonal architecture" (§I). The Vehicle Computer is the coordinator and the target Zone Controllers are the participants (Fig. 2):

- **Voting phase.** Each participant checks its flash space, writes the firmware into "a specific area" of flash (not said to be separate from the running image), verifies it against a hash and votes completion or failure.
- **Commit, if all report completion.** Each controller points its program entry to the new image, and "The update completes upon next reboot".
- **Rollback, otherwise.** Each controller releases the resources that the update used, for example by erasing the new firmware.

Either way, the Vehicle Computer then restarts the vehicle and runs a diagnostic service (final paragraph of the Two Phase Commit subsection). A Diagnostic System monitors the update and reports to the cloud through the TCU (§II). The design stops at that point and leaves several things open (review inference):

- The Zone Controller checks only a hash, from an unstated source. The signature is checked at the TCU.
- No authentication of individual votes or commit messages is described. Table 2 only restricts which devices may communicate with a Zone Controller. No timeout is given for a participant that never votes.
- A crash of the coordinator between the two phases, which is the known blocking problem of two-phase commit, is not considered. Fig. 2 marks starred records in the standard two-phase-commit notation, which normally denote forced log writes for crash recovery, but the text never explains them or uses them for recovery.
- A new image that fails to boot after the commit has no described way back, and the diagnostic service after the restart has no criteria and no action on failure. The study does not say whether the old image survives the commit.
- There is no version check and no condition on the state of the vehicle.

Everything is design-only. The implementation on AUTOSAR and SOME/IP, a communication protocol for vehicle networks, is future work (§IV). [S08](../../studies.md#s08) is the only primary study that addresses all-or-nothing installation across several Zone Controllers, but only as a sketch, and it does not describe how the ECUs behind them are updated.

### <a id="s27"></a>S27: four-layer resilient architecture

[S27](../../studies.md#s27) is a single-author journal paper. It claims that current solutions lack "authenticated rollback mechanisms" (§I) and proposes four sequential layers (Table I):

- authentication: per-vehicle certificates, mTLS 1.3 to the gateway ECU and TPM attestation of the gateway (treated in the stages on delivery and on device-side identity);
- integrity: a manifest signed with ECDSA P-384, which carries the SHA3-256 hash, the version, the target ECU and an expiry;
- resilient delivery;
- a Vehicle Update Manager (VUM), which controls the installation.

For this stage, the integrity layer stores the installed version in tamper-resistant memory, and "the update manager rejects any package bearing an equal or lesser version number" (§III-B). The delivery layer sends chunks with a hash and an acknowledgement each, and keeps a download state that "survives network interruptions, vehicle power cycles" (§III-C). It fails over from 5G to Wi-Fi or to short-range vehicle radio. The VUM works as follows (§III-D):

- It writes the update to the inactive partition of an A/B pair while the vehicle runs.
- Before activation, it checks resources, battery charge and connectivity. It installs only when the vehicle is stationary and, for ECUs close to the powertrain, the ignition is off.
- A watchdog monitors the first boot, "automatically reverting to the previous active partition if the system fails to reach a healthy operational state".
- Telemetry after the installation reports the outcome to the OEM, and a verification failure sends an alert to the OEM backend (§III-B).

Fig. 2 orders these steps differently from §III-D, which puts the checks "Prior to partition activation". In the figure, the version decision (step 4) comes before the download (step 5), and the health check before installation (step 7) comes before the write to the inactive partition (step 8). Downloads run in the background "without user awareness" (§III-C). Fig. 3 lists "Audit Logging" against repudiation, and Fig. 1 shows a post-update telemetry and audit block with error logs. §V-C claims audit logging too, but §III describes no logging mechanism. Fig. 3 also names "Secure Boot" and "Partition Isolation" against ECU compromise and code injection, again without a mechanism. §I states the risk for the whole fleet: one compromised update, distributed to millions of vehicles at once, could cause widespread operational failure and safety hazards.

The design leaves four points open (review inference):

- The healthy state and the timeout are not defined.
- The study does not say how the version counter interacts with a watchdog revert. If the counter is raised at installation, the revert lands on a version that the counter forbids.
- The telemetry is not said to be authenticated.
- The battery, stationary and ignition signals are trusted as given (see [T5](threats.md#t5)).

Each partition pair is for one system. Figs. 1 and 2 show several target ECUs behind one vehicle-level A/B box, and the manifest names a target ECU, but no coordination between the targets is described. Architectures with "zonal controllers and central compute platforms" are future work (§VI), so the study does not address atomicity across ECUs.

The results are "expected", from "protocol benchmarking data drawn from comparable implementations" (§V). They include a revert within one boot cycle (30 to 60 s for embedded Linux) and a mean time to recovery about 85% better than with updates that need physical service after a failure, both projected. Table II is a qualitative comparison. [S27](../../studies.md#s27) is the most complete design of this stage among the primary studies, but it is design-only.

### <a id="s31"></a>S31: fleet consensus and staged rollout

[S31](../../studies.md#s31) is an industry paper. It moves the question from the vehicle to the fleet, and coordinates updates across autonomous vehicles and UAV swarms with a modified version of Raft, a protocol through which a group of machines agrees on a common record. Leaders are elected by computing capacity, connectivity, position and battery, and the update log is split by criticality (§1.2). Its two-phase strategy first "validates updates on a subset of vehicles under controlled conditions, followed by gradual fleet-wide deployment with automated rollback capabilities" (Abstract). The architecture has three tiers (§2.1):

- a management layer for policy and fleet state;
- edge validation nodes, which also coordinate rollback;
- software on each vehicle, with local validation and health reporting.

Each vehicle carries "Dual-redundant OTA update modules" and a TPM 2.0 (§3.1).

The text does not explain the rollout, but Figs. 1 and 2 outline it. The update goes first to a test group, 30% of the fleet taken from the "best-positioned nodes". Performance metrics are checked, and a fleet controller then approves the full deployment or starts a rollback of the test group. The rest of the fleet is updated gradually under monitoring, and problems trigger a rollback. The study leaves the following open:

- which metrics are checked, and which values count as a failure or a problem;
- how a vehicle rolls back, and what state it returns to;
- how the vehicle verifies the package (only "Update package integrity verification" is listed, §5.2);
- the contribution named in §1 as "A novel approach to handling partial network failures during critical update phases", which is never described.

The evaluation lists a testbed, three baselines and five metrics, but no measurement procedure. It is also unclear whether it was physical: the abstract speaks of "virtualized environments", §3 describes a fleet of 12 vehicles and 24 UAVs, and §4.1 mentions "four simulated periods". Results are given as bare numbers:

- a 47% shorter total update time than traditional sequential updates (§4.2.1);
- 94% of vehicles operational during updates;
- critical functions at 99.7% availability and a 99.9% success rate for update validation (§4.2.3, Abstract);
- "Rollback operations completed in an average of 8.2 seconds" (§4.2.3);
- 99.99% detection of unauthorized updates;
- "No undetected penetrations during red-team testing" (§5.3).

The figures are not always consistent. The abstract says that the system uses "only 23% of the bandwidth" of existing solutions, while §4.2.2 reports a 23% reduction. The first contribution in §1 attributes the 47% to update propagation overhead, whereas §4.2.1 attributes it to total update time. The rollback success percentage that §4.1 lists as a metric is never reported.

The threat model includes compromised edge validation nodes (§5.1), but Raft tolerates crashes, not malicious nodes (review inference). [S31](../../studies.md#s31) is the only primary study on staged rollout, and its evidence cannot be assessed.

### <a id="s39"></a>S39: secure firmware updates on an ESP32

[S39](../../studies.md#s39) updates devices built on the ESP32, a low-cost microcontroller, from a local web server written in Python and reached over HTTPS, the encrypted web protocol. The root certificate is loaded on the device, and a check for available updates runs periodically or at boot (§III). If Wi-Fi or the HTTPS session fails, the update halts.

The integrity step is left open: "This verification may include checksum validation, hash comparison, or digital signature verification" (§III). The study is inconsistent rather than silent about the method: §III lists the three options, its testing paragraph speaks of "hash verification", and Fig. 1 shows a "Digital Signature verification" block. The source of the reference value is not stated. If the hash comes from the same server, the check authenticates nothing (review inference).

§III also says that a version-checking mechanism stops downgrades, but it is not shown, and the device flowchart (Fig. 2) has no version comparison. A dual-partition scheme writes the new image to the inactive partition, validates it before switching and reverts if the update fails or the device "becomes unstable" (§III). No health criterion is given and no figure shows the partition layout. Before validation the device "stores it temporarily in memory or flash storage" (§III), which does not match the inactive partition.

The results are a capture of the server console and two of the serial monitor (§§III–IV, Figs. 3 to 5). A development board with a display is described in the text but not shown. They cover:

- one successful update (Fig. 4);
- statements, at the end of §III but not repeated in §IV, that tampered or incomplete files were "consistently" rejected and that a failed integrity check switches back to the previous partition, with no count, method or figure;
- a rollback case (Fig. 5).

In that rollback case the server was unreachable, so nothing was downloaded. When "the ESP32 activates its rollback mechanism, restoring the previously stable firmware image", it is staying on the image it already runs (review inference). The log in Fig. 5 supports this reading, because it prints "Stable firmware running normally." before "OTA Failed!". The study credits "the ESP32's built-in safeguards", which suggests the standard rollback of the chip vendor rather than a mechanism of its own (review inference). The text of §III is repeated almost word for word in §IV.

[S39](../../studies.md#s39) shows a single-device update working, but none of its security or recovery claims is tested in a way that could be repeated.

## Secondary studies: recovery on the device

Five secondary designs add content on recovery. Only [S10](../../studies.md#s10), [S28](../../studies.md#s28) and [S29](../../studies.md#s29) show an executed test, and that of S29 is one serial capture.

### <a id="s10"></a>S10: signed updates from an automated release pipeline

[S10](../../studies.md#s10) ran eight negative tests on one ESP32, all of which end before activation (§4.2). For this stage:

- An older signed package, served again after a newer version was installed, was rejected "based on monotonic version validation before installation" (§4.2.5). §4.2.2 runs the same check with the older image placed on the server. How two version strings are ordered is not given.
- Version metadata edited without signing it again failed the signature verification (§4.2.5), so the version is protected by the signature.
- With Wi-Fi cut during the download, "The update was safely aborted without partition switching" (§4.2.5).
- The package is staged in the file system of the device, and its version, hash and signature are checked while it is extracted to the firmware partition (§3.3). The dual partition is implemented, but its fallback after a failed boot is never exercised, and secure boot is assumed trusted (§3.2). Release is fully automated, with no approval gate and no stages (§3.3).

### <a id="s28"></a>S28: bank swap and self-test

[S28](../../studies.md#s28) verifies a SHA-256 hash and an ECDSA signature and flashes the inactive memory bank, "activated through a bank-swap process to prevent bricking if the update fails" (§III-B). The study gives both orders for the first two steps: §III-B writes the image to the inactive bank and then verifies it, while the system description in §III-A and the device description later in §III verify first. A self-test after the reboot decides whether to keep the image or revert.

Its downgrade case was refused in 40 of 40 trials (Table IV), but the study describes no version comparison and does not say whether the refusal came from the local server or from the device, since checks run at both (§V-B). The revert is only claimed: no failed self-test or boot is reported. The latency figures cover the success path only and were measured on a Raspberry Pi, with the STM32 and ESP8266 microcontrollers left to future work (§V-B).

### <a id="s29"></a>S29: two rotating slots

[S29](../../studies.md#s29) keeps the previous version in slot 1 and the current one in slot 2. With both slots full, slot 2 is copied into slot 1 before slot 2 is freed for the new image, so a copy of the current version exists at every step (§II-H). The running image sits in a separate application slot (§III).

When a block fails its CRC twice, the STM32 microcontroller "loads the previous version of the firmware from the slot 1" (§III). Fig. 6 shows this once: after the second failed check the bootloader finds an invalid application address and flashes slot 1 to the application slot. A failed transfer can therefore leave the running image unusable until the fallback completes (review inference). The text does not order the slot rotation against the transfer, but the log in Fig. 5 (case 3) prints the rotation before "Firmware Update Started". Slot 1 then holds the version that was running, so a transfer fault reloads that version and does not move the device back (review inference).

The "Rollback Capability" field of the manifest has no described use (§II-J), and the version check runs at the gateway, not on the device. The handling of a power cut while the application slot is written is not described.

### <a id="s03"></a>S03: four steps with named errors

[S03](../../studies.md#s03) gives the most detailed procedure. It is design-only: the prototype covers only the server (§IV). It has four steps with named error classes (§III-D):

- fetch, with a "bad fetch error" that cleans up and retries;
- a boot check for "no panic or watchdog timeout", with a "fatal error" that cleans partition B and rewrites it if it can be restarted;
- a functionality check against the requirements of the integrator, with a "minor error";
- synchronization of a device group, which succeeds only if every device finishes. Otherwise, or on time-out, the package is discarded ("external error").

Retries stop at a reset limit. One failed or late device therefore makes the whole group discard the update (review inference; relevant to [T8](threats.md#t8)).

Its statement that it "prohibits rollback to a lower software version" (§III-B) is a rule of the server, which instructs the devices. No counter held by the device is described. Its fallback when a certificate is revoked installs a pre-specified backup package or runs the software with least privilege, only if the integrator gave the device a fallback policy in advance (§III-C), and Fig. 2 itself labels this step "rollback". The study does not reconcile it with the rule against rollback (review inference).

### <a id="s11"></a>S11: highest authorized version on a ledger

[S11](../../studies.md#s11) installs a pending version only if it is equal to or higher than the highest version that the smart contract, a program on the ledger, authorizes. It stores the version state in secure non-volatile memory after validating integrity (§III-D). It describes no activation step, so the order is read as before activation (review inference). It also issues a proof-of-update record generated by the device.

Its recovery is one sentence: the device can "recover to a previously verified firmware state without compromising the update trust chain" (§III-D). There is no mechanism behind it, and a revert would land below the version already stored (review inference). The evaluation covers the download step only (§IV-A).

## Secondary studies: when to install and when to drive

Three secondary studies address the state of the vehicle around the installation.

### <a id="s26"></a>S26: installation released by a security chip

[S26](../../studies.md#s26) makes the TPM of the telematics control unit the point that authorizes the installation. The key that lets the target ECU install is released only under a policy. The policy checks a value in the protected memory of the TPM (an NV index) for rollback protection, and collects signed answers from other ECUs about the conditions: battery, driving inhibit and user confirmation (§4.3.2, Appendix B). The trusted components of these condition ECUs are assumed not to be compromised (§§3.2, 5.2).

Old updates "are discarded since they are bound to a lower counter value" (§5.2), but the index is specified inconsistently: as a software-state value in §4.3.2, as a counter incremented with each update in §5.2, and in Appendix B as a counter that the backend increments to invalidate older policies. [S26](../../studies.md#s26) is a prototype, and no failing condition or downgrade was run. Sufficient power is one condition, checked once when the key is released. Power loss during the installation is not discussed (review inference).

### <a id="s25"></a>S25: no driving until every controller is attested

[S25](../../studies.md#s25) covers the other end. The vehicle stays in an update-ready state with driving inhibited, and "the vehicle safe state is enabled by default and only exited after a successful vehicle attestation" (§3.2) of every updated ECU, that is, after each one has proved which software it runs. The driving inhibit holds for the whole update (§3.1).

Among the 12 studies of the stage, this is the only defined safe state for a failed or incomplete update. [S25](../../studies.md#s25) notes that UN R156, the United Nations regulation on vehicle software updates, allows either restoring a previous version or a safe state, and chooses the safe state (Appendix B). It allows driving only when all ECUs report the expected software, but each ECU installs independently, so it does not make the installation atomic (review inference). Restoring a previous version appears only as an unexplained optional arrow in Fig. 1, and no exit after a failed update is defined. S25 attests that each ECU runs the expected version, not that it is healthy.

### <a id="s13"></a>S13: installation while stationary, by default

[S13](../../studies.md#s13) holds a package "until the car is stationary for an extended amount of time" (§IV-B). Non-critical updates need the consent of the owner, and critical ones cannot be declined. Yet the same section lets the administrator choose which updates may be installed while the vehicle is moving, and §V concludes that "Some updates can be installed while the vehicle is moving to save time", with no handling of a safe state.

Its rollback is that of the update manager of AUTOSAR: the UCM Master "coordinates the activations, processing, and final rollbacks" and checks that resources are sufficient (§III), but none of this is described. The user is notified when an installation succeeds (§IV-B).

## Context only

### <a id="s37"></a>S37: requirements for a reference architecture

[S37](../../studies.md#s37) is not a study of this stage, and no requirement, asset, threat or mitigation here relies on it. It requires that the update system be able to "abort, roll back and perform a retry from redundant entities", where redundancy concerns backend entities, not the memory banks of an ECU. It frames installation as states before, during and after the update: a version readout and a parking or offline state before, and a complete software readout afterwards to detect inconsistent installations (§I, §IV-B).

Its recovery moves forward: "additional updates can be issued" from a redundant system, instead of a return to a stored image. Installation reports and logs are signed with keys held in a trusted execution environment, an isolated area of the processor (§IV-A), and supported end nodes must validate decrypted software a second time with a different signing key. [S37](../../studies.md#s37) covers no protection against rollback, no A/B storage, no atomicity and no power loss.
