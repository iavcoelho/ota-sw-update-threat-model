# Per-study synthesis

This file summarizes what each of the two studies proposes, assumes and evaluates, first [S37](../../studies.md#s37) and then [S15](../../studies.md#s15). It ends with how the two relate and with a table that maps their vocabularies onto the five stages of this review. A side-by-side comparison is in [gaps.md](gaps.md). [Back to the overview of this folder](README.md).

Names that a study gives to its own components are used only in this file. The label (review inference) marks what this review concluded and the study does not state.

**Abbreviations.** OTA: over the air. OEM: original equipment manufacturer, here the vehicle maker. ECU: electronic control unit, one of the computers of a vehicle. HSM: hardware security module, a protected device for keys. TEE: trusted execution environment, an isolated part of a processor. IDS/IPS: intrusion detection and prevention system. UDS: Unified Diagnostic Services, the standard protocol used to diagnose and program ECUs. TARA: threat analysis and risk assessment. CSMS and SUMS: the management systems for cybersecurity and for software updates that the United Nations regulations UN R155 and UN R156 ask for. RXSWIN: the software identification number of UN R156. ISO/SAE 21434: the standard for cybersecurity engineering of vehicles. DoS: denial of service.

**Numbers used by the studies.** [S37](../../studies.md#s37) numbers its own requirements R1 to R13 and its threat entries P1 to P6 (producer), R (repository and supply chain) and C1 to C3 (consumer). These numbers belong to the study. They are not the requirements, processes or threats of this model.

## <a id="s37"></a>S37: requirements for a reference architecture

[S37](../../studies.md#s37) presents UniSUF as a reference architecture for software updates. It divides the update process into two phases, data distribution and data execution. The first distributes the required information securely to the entity that installs it (the diagnostic client): the software files, the installation instructions and the cryptographic material. The second has three states:

- **Pre-installation.** The version of every ECU is checked against a vehicle-unique database, and the vehicle must be in an updatable state. The authors note that "it may be necessary to disable firewalls and Intrusion Detection/Prevention Systems" to unlock ECUs and place them in programming mode.
- **Peri-installation.** The software is validated, decrypted, installed and transferred.
- **Post-installation.** The installation is validated, and installation reports and logs are created securely.

[S37](../../studies.md#s37) is a seven-page conference paper (IEEE VTC2023-Spring) by authors at Volvo Cars, Chalmers and Synopsys. UniSUF is not new here: it comes from the authors' work of 2021 (reference 1 of [S37](../../studies.md#s37)). This paper adds the attacker model, thirteen general requirements and a threat assessment. It says that the automotive industry needs several deployment scenarios (over the air, in workshops and in factories, with or without internet access, §I), that UniSUF covers online and offline updates and updates of third-party components (§IV), and that installation uses UDS with diagnostic security levels that need keys to unlock (§I). These points explain why the repository of this model includes local workshop drives, why an external download tool exists, and why the keys that unlock ECUs ([AS07](system-model.md#as07)) are a goal of the attacker.

**Attacker model (§II).** The actors named are cyber terrorists, foreign countries, hacktivists and vehicle owners. All share one objective: to manipulate the update process or the software, at an entity or during communication between entities. Their goals are to recover signing or encryption keys, which can switch off firewalls and put ECUs in programming mode; to decrypt software for reverse engineering; and, above all, to get malicious or unauthorized software into the vehicle and keep remote persistence. The model has no capability levels, and no network adversary beyond manipulation "during communication between entities".

**Requirements (§III).** R1 to R13 (Table I) cover infrastructure and communication, code review and testing, key storage in HSMs, redundancy, least privilege, separation of duties, state awareness, secure boot, IDS/IPS, fault tracing, the lifetime of algorithms, software authenticity checked twice with different keys, and keys held in a TEE with authenticated function calls. They are mapped to the eight security goals and the directives of the authors' Resilient Shield work (Table II), and argued in a diagram in Goal Structuring Notation, a notation for structured arguments (Fig. 1). The directive D9 ("Secure Software Update") is the top claim of that diagram; Table II lists the other 20 directives. The paper also names freshness as a property, reached through a validity time on the package and its session keys (R11 to R13). It states no version rule on the device.

**Architecture (§IV).** Three parties are involved: producer, repository and consumer. The producer entities are the download, installation and security agents, the signing server, the Version Control Manager, the Order Agent and the VIN database, which is indexed by the identification number of each vehicle. The consumer entities are the download and installation agents and the security agent with a TEE. Everything for one vehicle is wrapped in layers into a single Vehicle Unique Update Package, with a validation certificate and signed hash in front, and certificates, download and installation instructions and keys inside. Each producer entity encrypts and signs its own output, session keys are wrapped asymmetrically, only the TEE of the consumer can decrypt, and a policy binds keys to trusted applications. The design avoids changing every ECU: the existing secure boot and signing of individual ECUs "remain intact".

**Threat assessment (§IV-B, §IV-C).** Each entity gets a threat with an assumption, a probability and a mitigation, mapped to requirements. Compromise is assessed one entity at a time. The cases with several entities are four short examples in §IV-C: two for the producer (the download and installation agents, and those two plus the security agent) and two for the consumer (again the download and installation agents, and those two plus the security agent). [S37](../../studies.md#s37) labels the first producer example "Threat P2, P3: PDA and PIA", although P1 is the download agent and P3 the signing server; the second label, "P2, P3, P5" for the download, installation and security agents, has the same problem.

Probability is graded low, medium or high from time, expertise, tools and proximity, with no scoring method. The grades that the study states are:

| Entry of [S37](../../studies.md#s37) | Entity | Probability stated by [S37](../../studies.md#s37) |
| --- | --- | --- |
| P1 to P6 | Producer entities | Low for each, if the requirements are met |
| R | Repository and supply chain | Low at the automaker, medium at third-party suppliers |
| C1 | Consumer download agent | Medium in an external tool, low in the vehicle |
| C2 | Consumer installation agent | The same as C1 |
| C3 | Consumer security agent | Low |

The recurring argument is that the update aborts, or that the inconsistency is detected, because the other entities hold different keys, and that the last line of defense is secure boot and signature checks at the end node, with "a few legacy ECUs" excepted.

[S37](../../studies.md#s37) leaves several points open (review inference):

- There is no downgrade rule on the device. The check before installation compares ECU versions with a vehicle database but does not forbid older versions.
- Recovery from a failed or partial installation is limited to the abort, rollback and retry from a redundant entity that R7 mentions, and to issuing further updates.
- The exposure while firewalls and IDS/IPS are lowered is named but not modeled ([T9](threats.md#t9)).
- A compromised TEE is handled in C3 and in one example with several entities (§IV-C), and side channels are not considered.
- The probability grades are not explained.

**Evidence.** The evidence is argument only, with no implementation and no measurements. The conclusion that UniSUF "fulfills the stated security goals" rests on the mapping in Goal Structuring Notation and on the discussion of each entity.

## <a id="s15"></a>S15: adaptable security-by-design for over-the-air updates

[S15](../../studies.md#s15) is a journal paper (Computers & Security, 2025) from Coventry University and Conigital Ltd, and Conigital sponsored the work. It says that it is "built and extended" from the authors' SAE paper of 2023 on the remote monitoring and teleoperation of an autonomous vehicle, and several figures and tables are credited to that paper. Its contribution is a process, applied to an OTA use case:

- It integrates ISO/SAE 21434 into the concept and product-development phases (§4.1): a decision tree for cybersecurity relevance, item definition, TARA, goals and claims, a cybersecurity concept, and a V-model with verification and validation.
- It adds a "logical security layered concept" of seven layers, adapted from Annex 5 of UN R155 (§4.2, Fig. 12).
- It applies both to a Toradex Torizon system (Uptane, a security framework for vehicle updates, through OSTree and aktualizr) on a Verdin iMX8M Plus module (§5).

**Update model.** [S15](../../studies.md#s15) describes OTA updates in the terms of OMA-DM, a device management standard, and of Uptane. The target ECUs take no part in the download. Installation moves the image in chunks from the OTA master to the inactive partition of the target, possibly over several driving cycles. A second verification is needed if the image is copied from external to internal flash. Activation switches the boot partition in a safe state of the vehicle, once the backup of the previous software is validated, and rollback must restore the ECU software and user data to their prior state (§§1.1, 1.4). Uptane is described with an image and a director repository, a time server, primary and secondary ECUs, and the root, targets, snapshot and timestamp roles; the OEM signs the metadata of the image repository with offline keys (§1.3.2). The paper also says that the owner approves a download "in most cases" (§1.4), a topic that belongs to the stage on [device-side identity, authorization and attestation](../a4-device-identity-attestation/README.md).

**Regulation.** §§3.2 and 3.3 summarize UN R155 (CSMS and vehicle-type requirements) and UN R156 (SUMS and RXSWIN). The points of R156 that matter for security are the unique identification of software versions and their interdependencies, storing the update process, preventing tampering before the update starts, and a ban on unauthorized alteration of the software identification. §3.4 then declares compliance (CSMS, certificates of compliance, RXSWIN, SUMS) out of scope. R155 serves as a general guideline for the design process (§4), and as the source of the layered concept and of the pairing of threats with the mitigations of Annex 5. The related work also says that the approach "ensures compliance with relevant cybersecurity regulations" (§2.4), which §3.4 does not support.

**Threat analysis.** A model in the ThreatGet tool, in Enterprise Architect (§6), produces 151 STRIDE threats against five assets. It draws on the threat list of the United Nations Economic Commission for Europe, on ETSI, on ITU, on the expertise of the tool vendor and on the literature.

| STRIDE category ([S15](../../studies.md#s15), Fig. 18) | Threats generated | Among the 20 formalized (Fig. 20, Fig. B.22) |
| --- | --- | --- |
| Information disclosure | 85 | 0 |
| Tampering | 46 | 12 |
| Spoofing | 9 | 0 |
| Denial of service | 8 | 8 |
| Elevation of privilege | 3 | 0 |
| Repudiation | 0 | 0 |
| All | 151 | 20 |

[S15](../../studies.md#s15) gives each threat its own risk value from 1 to 5. The 20 threats at level 3 or above are formalized with mitigation actions. The 12 tampering threats are eight of physical tampering and two of tampering with stored data at level 4, and two of physical tampering at level 3. The eight denial-of-service threats, all named as jamming, split evenly between levels 3 and 4. The rows at level 4 for which an impact is given call it "Severe". Among the rows of the full list that can be read, wired data-flow sniffing is at level 2 (Fig. A.21).

The mitigations are requirement text, for example protecting hardware inside an enclosure, preventing and detecting unauthorized access, and "measures to detect and recover from a denial of service attack", such as port protection (Fig. B.22) and rollback capability (Fig. C.23). The full list is not published; Fig. A.21 is a screenshot of its first rows, about 23 of 151. The 20 formalized threats contain no rollback, mix-and-match or key compromise. Two of them, tampering with stored data (Fig. B.22), do touch the update process: they include fabricating update programs or firmware. §6.7 lists the risk-treatment options of ISO/SAE 21434 (eliminate, reduce, transfer, accept) but does not apply them threat by threat. §8 calls denial of service the most critical threat "excluding Tampering", although Fig. C.23 also lists a tampering requirement (HTTPS) that is never tested.

**Prototype and test.** §5 describes how a device is provisioned in the Torizon cloud, how an application image is built and how an update is started. The updated item is an application container on the primary ECU only (§5.2.1). No outcome is reported, and no secondary ECU, operating system, bootloader, rollback or boot step is exercised. The vendor's cloud servers hold signing keys "for quick-starting purposes", and metadata can also be kept offline; the paper does not say which of the two its prototype used (§5.1.2). Torizon's automatic rollback, update blocking and joint updates of operating system and application are taken from vendor documentation (§§5.1.2, 5.2).

The only security test (§8) is one session of a SYN flood, a network attack that exhausts a server with half-open connections. It was run with the tool hping3 from a Kali virtual machine against the web interface of the Torizon Cloud, repeated from 4 to 10 terminals (§8.1), on the same network and with known credentials. The authors report that it "failed to impact" the target while overwhelming the test machine. They attribute this to the built-in defenses of Uptane against "Freeze and Drop-request" attacks and to likely firewall filtering, and say that knowing the test credentials and the attack origin narrowed its impact (§8.2). The paper says that this covers layers 1, 2 and 5 of the layered concept. It also claims (§1.5) that its approach "effectively mitigates real-world security threats", which a single denial-of-service test cannot support.

The test has several limits (review inference):

- It is a single session against a web front end operated by the vendor, not against the update path, the device or the metadata checks.
- The command shown targets port 22 on a private address with a spoofed source, which does not match the stated target.
- A slowdown message of the browser is reported as the response of the target, and then the attack is called ineffective.
- The freeze and drop-request categories of Uptane describe attacks on metadata, and do not obviously apply to a SYN flood.
- Tampering, the largest class among the 20 formalized threats, is not tested.

[S15](../../studies.md#s15) is closer to an application of a risk-assessment method than to a new update mechanism. It is kept in this review for its process frame, its regulatory vocabulary and its prototype.

## How the two relate

[S37](../../studies.md#s37) gives entity-level, update-specific threats with low, medium or high probability grades, but no scoring method and no tests. [S15](../../studies.md#s15) gives a rated, regulation-oriented process, but generic threats and almost no test. [S15](../../studies.md#s15) cites UniSUF as related work and as a source for its list of concept processes (§4.1.5), and reuses none of its technical design.

## <a id="vocabulary"></a>How the vocabularies of the two studies map onto the stages

[S37](../../studies.md#s37) uses "repository" in two senses: the passive storage of the update before installation (cloud sources and workshop drives, §IV), and the place where source code is kept (Fig. 3, entry R). The table lists both and keeps them apart.

| Stage | Entities and states of [S37](../../studies.md#s37) | Terms of [S15](../../studies.md#s15) |
| --- | --- | --- |
| [A1](../a1-production-release/README.md) Software production and release | Producer (automaker and third-party suppliers); source repository (the "repository" of entry R); Producer Signing Server (PSS); Producer Security Agent (PSA) with key generator (SKG) and key store (CMS); Version Control Manager (VCM), which creates the signed software list | Generation of the update (delta package by a tier-1 supplier or the OEM); targets and snapshot roles of Uptane; the host machine that builds the image (TorizonCore Builder) |
| [A2](../a2-backend-distribution/README.md) Backend, repository and distribution | Repository (the passive storage: cloud sources, local workshop drives); Order Agent (OA); Producer Download Agent (PDA); Producer Installation Agent (PIA); VIN database | Off-board system: image repository, director repository, time server, Torizon Cloud servers and OSTree repository; distribution platform of the OEM |
| [A3](../a3-delivery-path/README.md) Delivery path and intermediaries | The single update file (VUUP), fetched by signed URL; an external download tool when the Consumer Download Agent (CDA) is outside the vehicle | Cellular, Wi-Fi and Ethernet to the vehicle; CAN and Ethernet inside it; the OTA master relays image chunks to the targets (UDS TransferData) |
| [A4](../a4-device-identity-attestation/README.md) Device-side identity, authorization and attestation | Consumer Security Agent (CSA) in a TEE with pre-stored certificates and vehicle-unique keys; validation of the signed URL by the CDA | Primary ECU (OTA master: telematics unit or central gateway) and secondary ECUs (OTA targets); signed vehicle manifest sent to the director |
| [A5](../a5-installation-recovery/README.md) Installation, activation and recovery | Pre-, peri- and post-installation states; Consumer Installation Agent (CIA), which runs the installation over UDS; signed installation report | Install (inactive partition, possibly across several driving cycles), verify, activate (partition switch in a safe vehicle state) and rollback |

The generic names used in the rest of this folder are defined in the [system model](system-model.md) and in the [elements of the data-flow diagram](diagrams.md#elements).
