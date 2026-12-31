# Gaps

This file compares the designs of the stage and lists what the studies leave open (research question RQ5). [Back to the stage overview](README.md).

**Abbreviations.** OEM: original equipment manufacturer, here the vehicle maker. IPFS: InterPlanetary File System, a storage network in which every file is addressed by a hash of its content; *pinning* a file asks a node to keep it. Raft: a protocol that orders ledger records and tolerates crashed nodes, but not malicious ones. Byzantine fault tolerance: the ability to keep working when some nodes are malicious. MITM: man in the middle. DoS: denial of service.

"No primary study" means none of the ten primary studies: [S02](../../studies.md#s02), [S06](../../studies.md#s06), [S07](../../studies.md#s07), [S11](../../studies.md#s11), [S20](../../studies.md#s20), [S22](../../studies.md#s22), [S23](../../studies.md#s23), [S30](../../studies.md#s30), [S35](../../studies.md#s35) and [S40](../../studies.md#s40). "No study" also includes the six secondary studies: [S09](../../studies.md#s09), [S12](../../studies.md#s12), [S29](../../studies.md#s29), [S31](../../studies.md#s31), [S36](../../studies.md#s36) and [S43](../../studies.md#s43). The label [review inference] marks what this review concluded and no study states.

## Comparison of the designs

"Threats best covered" follows [mitigations.md](mitigations.md). "Claimed" marks what the study only asserts.

| Study | Approach | Whom devices ultimately trust | Threats best covered | Key assumptions |
| --- | --- | --- | --- | --- |
| [S35](../../studies.md#s35) | Role-split signing, third-party edge caches, distributor-authorization role | OEM backend roles, each with its own key; host separation unspecified | [T3](threats.md#t3), [T6](threats.md#t6), [T8](threats.md#t8), [T13](threats.md#t13); also [T4](threats.md#t4), [T5](threats.md#t5), [T11](threats.md#t11), [T12](threats.md#t12) (detected) and [T1](threats.md#t1) (partly) | At most one of the per-device instruction server and the image store compromised; trusted time server; confidentiality out of scope |
| [S40](../../studies.md#s40) | Backend signs with the OTA server's key, encrypts and distributes; key management service and certificate authority | OTA server key (custody unspecified) | [T3](threats.md#t3) (package substitution before delivery) | No threat model; backend implicitly trusted |
| [S22](../../studies.md#s22) | OEM-run Fabric ledger as second hash source | OEM (server and ledger) | [T3](threats.md#t3), [T6](threats.md#t6) | Both OEM components secure; ledger ordering tolerates crashes only |
| [S02](../../studies.md#s02) | IPFS storage, storage identifier on Ethereum, LoRaWAN notification | Whoever writes the contract | [T3](threats.md#t3) | Not stated |
| [S11](../../studies.md#s11) | Validator quorum, light client, multi-path delivery | Manufacturer plus validator threshold | [T6](threats.md#t6), [T13](threats.md#t13) (claimed [T4](threats.md#t4), [T9](threats.md#t9), [T11](threats.md#t11)) | Validator threshold honest; header source trusted |
| [S23](../../studies.md#s23) | Untrusted brokers re-hosting per-device encrypted binaries | Vendor | [T6](threats.md#t6), [T7](threats.md#t7), [T14](threats.md#t14), [T18](threats.md#t18) | Vendor trusted; no vendor–device collusion; devices decide whether to update |
| [S30](../../studies.md#s30) | Fabric + IPFS, release-endorsing node, identity-based signatures, delegation, criticality-based scheduling | Release-endorsing node (which also runs the scheduling model) and key generation authority | [T3](threats.md#t3), [T5](threats.md#t5), [T16](threats.md#t16) (design) | Majority of nodes honest; cloud server rational; release-endorsing node and key generation authority trusted |
| [S20](../../studies.md#s20) | Vendor-run membership server, peer-to-peer delivery, contract-held hash | Vendor (membership server and contract issuer) | [T6](threats.md#t6), [T7](threats.md#t7), [T8](threats.md#t8) | Membership server trusted; all devices online |
| [S07](../../studies.md#s07) | Mesh distribution, online signing, freshness quarantine | Backend and root node | None beyond delivery | Backend trusted; upload authentication not described; public key preloaded at onboarding |
| [S06](../../studies.md#s06) | Gateway builds from commit and distributes; manifest authenticated at the gateway | Gateway | [T17](threats.md#t17) (partly, offline capture) | Gateway and repository trusted; binary signing not described |

## What each ledger records, and who writes it

Nine primary and secondary designs anchor a reference on a ledger, and one more records transparency entries. What the ledger adds depends on who may write to it.

| Study | Ledger | What it records | Writer | Effect on trust in the backend |
| --- | --- | --- | --- | --- |
| [S22](../../studies.md#s22) | Hyperledger Fabric with Raft ordering, run by the OEM | Update ID, package hash, version, timestamp | OEM (policy unspecified) | Adds a second source operated by the same party |
| [S02](../../studies.md#s02) | Ethereum Sepolia | IPFS storage identifier | Unspecified | None shown |
| [S20](../../studies.md#s20) | Ethereum (Fig. 6) | Name, version, hash, issuer; addresses of verified member devices (Fig. 6) | Vendor (deploys and issues the contract) | Removes repeated peer validation, not vendor trust |
| [S11](../../studies.md#s11) | Unspecified | Verdicts, metadata, version | Validator quorum | Only design that spreads publish authority |
| [S09](../../studies.md#s09) (secondary) | Permissioned European ledger (consortium nodes), through its tracing interface | Hash of the signed artifact, with record authorship | Firmware author | Devices cannot query the ledger directly and depend on a query gateway, a further trusted component; a monitor only detects |
| [S23](../../studies.md#s23) | Ethereum-compatible (public or permissioned) | Per-batch metadata, Merkle root of keys | Vendor | Governs distributors, not the vendor |
| [S30](../../studies.md#s30) | Hyperledger Fabric, with Raft or a single orderer | Merkle root, links, key revocation list | Single release-endorsing node | Concentrates trust in that node |
| [S36](../../studies.md#s36) | Public Ethereum | Signed update message, hash, encrypted key | Manufacturer | Contract checks the manufacturer signature |
| [S12](../../studies.md#s12) | Ethereum-compatible | Merkle root, ring signature | Allowlisted server accounts | Ring anonymity hides which developer signed |
| [S43](../../studies.md#s43) | Hyperledger Fabric (claimed) | Hashes, session IDs | OEM backend | Verification anchored to the threatened backend |

## Gaps

Three threats have no mitigation in the primary studies: [T2](threats.md#t2) (several backend roles at once; [AS01](system-model.md#as01), [AS03](system-model.md#as03)), [T10](threats.md#t10) (the ledger access path; [AS08](system-model.md#as08)) and [T15](threats.md#t15) (the identity authority; [AS09](system-model.md#as09)). The part of [T17](threats.md#t17) that concerns a running gateway is also unmitigated, although [T17](threats.md#t17) as a whole is partially mitigated. The gaps below also account for every "Gap" cell in the [STRIDE table](threats.md#stride-for-every-element).

### Who can be trusted

- **Authorized source under partial backend compromise ([T1](threats.md#t1), [T2](threats.md#t2)).** This is the main gap of the stage. No study tests it. The approaches fall into five groups:
  - one backend that signs or builds and also serves ([S40](../../studies.md#s40), [S07](../../studies.md#s07), [S06](../../studies.md#s06), [S20](../../studies.md#s20), [S23](../../studies.md#s23)'s vendor, [S30](../../studies.md#s30)'s release-endorsing node);
  - role separation that is assumed rather than shown ([S35](../../studies.md#s35));
  - a second anchor run by the same party ([S22](../../studies.md#s22), [S43](../../studies.md#s43));
  - a validator quorum without a stated threshold or admission rule ([S11](../../studies.md#s11));
  - detection after the fact ([S09](../../studies.md#s09), secondary).

  [S02](../../studies.md#s02) describes no signature or publisher check, so it falls in none of them. The compromise of several backend roles together ([T2](threats.md#t2)) is excluded by assumption in [S35](../../studies.md#s35) and [S22](../../studies.md#s22), and no study mitigates it. Ledger collusion or failure at or above the validator threshold ([T9](threats.md#t9)) is likewise unmitigated.
- **Write authority of the ledger ([AS03](system-model.md#as03); [DS5](diagrams.md#ds5), [F4](diagrams.md#f4)).** [S02](../../studies.md#s02) anchors a digest without saying who may write it, and [S20](../../studies.md#s20) and [S22](../../studies.md#s22) describe no access control on the write. This leaves [T4](threats.md#t4) open even when [T3](threats.md#t3) and [T6](threats.md#t6) are covered. Where the writer is named, it is mostly the party the ledger was meant to check: the vendor or OEM ([S20](../../studies.md#s20), [S22](../../studies.md#s22), [S23](../../studies.md#s23), [S36](../../studies.md#s36), [S43](../../studies.md#s43)) or a single release-endorsing node ([S30](../../studies.md#s30)). Only [S11](../../studies.md#s11) makes the write depend on a validator quorum.
- **Ledger fault model.** [S22](../../studies.md#s22) calls its ledger a second point of trust, but assumes that it is not compromised and leaves insider threats out (§III). It orders records with Raft, which tolerates only crashes (§III-B). [S30](../../studies.md#s30) relies on its ledger against colluding nodes, but its prototype runs a single orderer (§7.4.1), although §7.2 names Raft and §6.3 gives the fault model. No primary study deploys Byzantine-fault-tolerant consensus in the configuration that its fault model assumes.

### New trusted components

- **Ledger access path ([T10](threats.md#t10), [AS08](system-model.md#as08); [P5](diagrams.md#p5)).** Ledger access gateways and light-client header sources are introduced to remove a central server, but are not analyzed as adversaries. [S11](../../studies.md#s11) is a partial exception: its Merkle proof keeps a relaying gateway from forging a record, but does not protect the source of the block header. No mitigation satisfies [A2-R11](requirements.md#a2-r11). The outsourced on-chain gateway of [S23](../../studies.md#s23) (§6) is a further instance of [T10](threats.md#t10). For [P5](diagrams.md#p5), no primary study grounds repudiation, disclosure of what the intermediary learns from queries, or elevation of privilege.
- **Identity authority ([T15](threats.md#t15), [AS09](system-model.md#as09); [P7](diagrams.md#p7), [F12](diagrams.md#f12)).** No study puts the identity authority in its threat model or analyzes the protection of its master secret ([S30](../../studies.md#s30), [S40](../../studies.md#s40); also [S31](../../studies.md#s31)), so [T15](threats.md#t15) has no mitigation. [S40](../../studies.md#s40) says only that its key management service relies on a cryptographic device in the server, and [S30](../../studies.md#s30)'s registration algorithm writes each partial private key to the ledger (Alg. 1, line 18). For [P7](diagrams.md#p7), repudiation and denial of service on the issue of credentials are not grounded either.
- **Release-endorsing node.** [S30](../../studies.md#s30)'s single node signs, records and schedules, and is not analyzed as an adversary. [S30](../../studies.md#s30) proposes several load-balanced nodes against its bottleneck (§7.4.8).

### Availability and freshness

- **Availability is asserted, not measured ([AS02](system-model.md#as02), [AS05](system-model.md#as05); [DS1](diagrams.md#ds1), [DS2](diagrams.md#ds2), [DS3](diagrams.md#ds3), [F9](diagrams.md#f9)).** The persistence of files on IPFS and their pinning are never evaluated. Performance results ([S35](../../studies.md#s35), [S20](../../studies.md#s20), [S11](../../studies.md#s11), [S43](../../studies.md#s43)) measure latency and load, not behavior under node failure or DoS. [S31](../../studies.md#s31) is a partial exception: it reports that 94% of vehicles stayed operational during updates (four simulated periods, §4.1) and operation under simulated jamming, for which it describes no method. The availability of the key store ([DS3](diagrams.md#ds3)), of the hosting of the repository and of the online grant token of the build gateway is not analyzed.
- **Freeze, slow retrieval and endless data.** No study of this stage tests these attacks. [S35](../../studies.md#s35) is the only one that detects a freeze in operation. [S07](../../studies.md#s07) quarantines a node at boot until it gets a freshness reply, but the reply is not described as signed. [S36](../../studies.md#s36) argues against withheld notifications (Theorem 1).
- **Rollback at the device ([T11](threats.md#t11)).** [M9](mitigations.md#m9) guards the backend and the ledger. Whether a device refuses an older image that is served to it is a device-side check outside this stage.
- **A publisher that disappears ([T16](threats.md#t16)).** Only [S30](../../studies.md#s30) addresses it, and only by design.

### Records and accountability

- **Published records ([T19](threats.md#t19), [AS03](system-model.md#as03); [XP3](system-model.md#xp3)).** No design shows a ledger that hides which devices exist. [S30](../../studies.md#s30)'s pseudonyms are contradicted by its own registration algorithm, [S20](../../studies.md#s20) states a read restriction without a mechanism, and [S23](../../studies.md#s23) records the key of every served device.
- **Repudiation ([T18](threats.md#t18)).** Only [S23](../../studies.md#s23), [S07](../../studies.md#s07), [S20](../../studies.md#s20) and [S11](../../studies.md#s11) touch it, for a publisher or a distributor. [S23](../../studies.md#s23) also expects a device that withholds its proof of delivery, and answers it by releasing the key only against that proof (§4). [T18](threats.md#t18) does not cover this case, so repudiation by a device ([E2](diagrams.md#e2)) is a gap in the STRIDE table. Repudiation by the approvers ([P2](diagrams.md#p2)), the notification service ([P3](diagrams.md#p3)) and the ledger access path ([P5](diagrams.md#p5)) is not grounded in any primary study, and none treats a publisher who claims that its key was stolen.

### Parts of the stage that no primary study analyzes

- **The build gateway while it runs ([T17](threats.md#t17), [AS06](system-model.md#as06); [P6](diagrams.md#p6), [F13](diagrams.md#f13)).** Encrypted storage protects only a captured gateway. Against a running, compromised gateway, [S06](../../studies.md#s06) offers only that an administrator disables the key once the compromise is noticed, which locks the gateway (§4). No study detects such a gateway, signs its builds or lets devices tell a legitimate build from a compromised one. Spoofing of the build trigger and repudiation at the gateway are not grounded either.
- **Backend fleet inventory ([AS10](system-model.md#as10); [DS6](diagrams.md#ds6), [F14](diagrams.md#f14)).** [S35](../../studies.md#s35) keeps an inventory of the fleet and its software, but no primary study analyzes tampering with it, its disclosure or denial of service on it, and none analyzes the flow that writes to it and reads from it.
- **Approval and notification services ([P2](diagrams.md#p2), [P3](diagrams.md#p3), [F3](diagrams.md#f3)).** No primary study grounds spoofing of an approver, disclosure of verdicts or status data, or tampering with, disclosure of or denial of service on the flow that carries a release candidate to the approvers. [S35](../../studies.md#s35)'s signed status reports and [S11](../../studies.md#s11)'s signed verdicts are described, but without an analysis of confidentiality or availability.
- **Distributor authorization register ([DS4](diagrams.md#ds4), [F6](diagrams.md#f6)).** No primary study grounds tampering with the register or the admission flow, their disclosure or denial of service on them, although [T8](threats.md#t8) covers an unauthorized distributor.
- **Disclosure in transit ([F1](diagrams.md#f1), [F8](diagrams.md#f8), [F9](diagrams.md#f9), [F10](diagrams.md#f10), [F11](diagrams.md#f11), [F12](diagrams.md#f12)).** Confidentiality on the wire belongs to the delivery path, so no threat is listed for these flows here, although [S23](../../studies.md#s23) (§2.3) and [S40](../../studies.md#s40) (§III) encrypt the image for delivery. Disclosure on the upload flow [F1](diagrams.md#f1) and denial of service on [F2](diagrams.md#f2), [F5](diagrams.md#f5) and [F12](diagrams.md#f12) are not grounded either.

### Limits that the studies state, and work they propose

| Study | Stated limit or proposed work |
| --- | --- |
| [S06](../../studies.md#s06) | Redundant or failover gateways and monitoring against gateway failure are proposed, not built (§6). |
| [S07](../../studies.md#s07) | Communication between IoT devices and consensus for the non-repudiation of nodes are future work (§V). |
| [S11](../../studies.md#s11) | Trust scores for devices, path selection and hierarchical assignment of validators are deferred (§V). |
| [S20](../../studies.md#s20) | More sophisticated attacks and coalitions are deferred (§6). The notification service could become a bottleneck, and all devices must be online (§5). |
| [S23](../../studies.md#s23) | Deployment on real devices is deferred, and on-chain operations depend on an outsourced trusted gateway (§6). |
| [S30](../../studies.md#s30) | Several load-balanced release-endorsing nodes are proposed against the bottleneck (§7.4.8). Chunks are encrypted, but how devices get the key is not described ([T14](threats.md#t14)). |
| [S35](../../studies.md#s35) | A dedicated security verification of the formalization is planned (§VII). |

## Limits of this part of the model

- It models the generic stage that the primary studies describe, not one deployment. A gap means that the ten primary studies ground no threat there, not that the element is safe.
- "Mitigated" is a statement about designs on paper.
- Many threats assume a compromised server or authority ([T1](threats.md#t1), [T2](threats.md#t2), [T12](threats.md#t12), [T15](threats.md#t15)), but no primary study describes an administration interface, so the model has no entry point for how the attacker gets in.
- Some studies contradict themselves on points that matter here: who signs ([S07](../../studies.md#s07), [S40](../../studies.md#s40)), what the ledger reveals about a device ([S30](../../studies.md#s30)), and which ordering service was run ([S30](../../studies.md#s30)). The contradictions are described in [synthesis.md](synthesis.md) and were not resolved.
- [S06](../../studies.md#s06)'s gateway builds firmware as well as redistributing it. Building belongs to the stage on [software production](../a1-production-release/README.md), but the gateway ([AS06](system-model.md#as06), [T17](threats.md#t17), [M12](mitigations.md#m12), [A2-R13](requirements.md#a2-r13)) is kept here, because [S06](../../studies.md#s06) is a primary study of this stage only.
