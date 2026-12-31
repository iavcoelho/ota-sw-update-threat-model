# Per-study synthesis

This file summarizes what each study proposes, assumes and evaluates for the backend, the repository and the distribution infrastructure. The ten primary studies come first, in the order of their identifiers, and then what the six secondary studies add. A side-by-side comparison is in [gaps.md](gaps.md), and the patterns of trust are drawn together in [system-model.md](system-model.md#who-is-trusted-three-patterns). [Back to the stage overview](README.md).

Names that a study gives to its own components are used only in this file. The label [review inference] marks what this review concluded and the study does not state. The secondary studies were read for backend and distribution content only.

**Abbreviations.** OEM: original equipment manufacturer, here the vehicle maker. ECU: electronic control unit, one of the computers of a vehicle. IPFS: InterPlanetary File System, a storage network in which every file is addressed by a hash of its content, the content identifier (CID). RSA: a public-key signature and encryption scheme. AES: a symmetric cipher. SHA-256, SHA3 and MD5: hash functions. TPM: Trusted Platform Module, a security chip. MITM: man in the middle. Merkle root: one hash that stands for a whole set of data; a Merkle proof shows that one item belongs to the set. Raft: a protocol that orders ledger records and tolerates crashed nodes, but not malicious ones.

## Primary studies

### <a id="s02"></a>S02: LoRaWAN delivery with a blockchain

**Problem.** [S02](../../studies.md#s02) argues that centralized OTA servers are a single point of failure and that Wi-Fi and cellular links are exposed. It proposes LoRaWAN, a long-range, low-power radio network, for delivery, with a public ledger and IPFS for storage (§1).

**Design.** The OEM uploads the image to IPFS, writes the returned CID into a Solidity contract on Ethereum's Sepolia testnet, and announces the update over LoRaWAN class C multicast. Each vehicle then retrieves the image from IPFS "using the unique blockchain hash provided", and its ECUs install it (§4, Fig. 1).

**What it leaves open.** No signature is described: there is no manifest, version field or publisher authentication, no rule on who may write the contract, and no description of how a vehicle learns which contract to trust or how it reads it. The only check is implicit in the content addressing of IPFS, which ties the content to its CID but not the CID to the OEM. There is no threat model.

**Evaluation.** A FUOTASim simulation of the LoRaWAN delivery (data rates DR3 to DR5, images of 5 to 50 KB, 5 to 20 nodes) measures update time and energy only (§4.2, §5, Figs. 4–5). In addition, a stand-in image was uploaded to IPFS and a contract was deployed (reported cost 2.25e-4 ETH). The conclusion still claims that the model "guarantees integrity, availability, and authenticity" (§6). No attack was run.

### <a id="s06"></a>S06: a gateway with a version control system

**Problem.** [S06](../../studies.md#s06) starts from devices behind a gateway in poorly connected areas, where it is hard to download large firmware from the cloud, and moves the build on-premises (§1).

**Design.** A cloud web server (Apache with a Leshan LwM2M server) sends a manifest in the style of the SUIT standard over CoAP. The manifest names a branch, a vendor, a class and a Git commit. The gateway runs Ubuntu Core with a Git repository and a toolchain. It authenticates the manifest, builds the firmware from that commit and pushes it to devices over Wi-Fi, and reports build failures through custom codes (§3, Table 2).

**Trust and limits.** The gateway is therefore the single trust anchor: whoever can push to the repository or trigger the portal can publish. No developer signing or review is described, and the format of the manifest's authentication field is not given. The authors name the compromise of the build machine as the main risk, noting "the stakes will be high if the build-machine gets compromised in some manner" (§4). They sketch LUKS encryption of the code partition, with a passphrase held in a TPM and released only on a grant token issued by the cloud. An administrator can disable keys over the same channel. This is design only. Signing of the built binary and verification on the device are not described, so a device cannot tell a legitimate build from a compromised one.

**Evaluation.** The paper is a functional demonstration with an Android phone as the device. It reports no measurements, and its comparison with other methods is qualitative (Table 3).

### <a id="s07"></a>S07: filtered updates in a wireless mesh

**Problem.** [S07](../../studies.md#s07) targets wireless sensor nodes that cannot be reached physically, and adds freshness checks and signatures to OTA updates over a mesh network (§I).

**Design.** A containerized backend serves a mesh network whose root node is the only bridge to the Internet (§III, Fig. 1). A node that boots or wakes is quarantined and reports the MD5 hash of its firmware with its hardware and role. The proxy compares it with the stored digest. It either replies that the node is fresh, or has the root fetch the binary over HTTP and send it in chunks, followed by an RSA-2048 signature over its SHA-256 hash. The application node verifies the signature with a public key received at onboarding rather than with the update (§III-C, Fig. 5).

**Contradictions in the paper.**

- *Who signs.* The root node "will be responsible for the generation of a digital signature" with a key kept "inside the SPIFFS" (§III-A.1), the file system of the microcontroller, but the keys are also stored "inside the shared folder of the cloud" (§III-C.2). In both readings the signature is made at distribution time over whatever binary the store holds, so the file server and the proxy have to be trusted [review inference]. How uploads are authenticated is not described.
- *What the freshness check compares.* The proxy "compares incoming version numbers" (§III-B), but the procedure compares MD5 digests (§III-C).

**What it leaves open.** The "fresh" reply is not described as signed and carries no random number. The signature binds no version or device, so the node, as described, cannot reject an older signed binary [review inference]. Certification of nodes before joining is stated but not described.

**Evaluation.** A mesh testbed of ESP32 microcontrollers (an 866.56 KB image sent in chunks of 1,024, 2,048 or 4,096 bytes, 20 repetitions) measures node deactivation time over one to four hops, updates by device identifier against updates by role, and energy use and greenhouse-gas emissions (§IV). No attack was run.

### <a id="s11"></a>S11: distributed trust and several delivery paths

**Problem.** [S11](../../studies.md#s11) targets the dependence of blockchain update schemes on a trusted gateway (Abstract, §I).

**Approval.** The manufacturer submits the encrypted image and metadata to a pool of validators. Each validator checks signature and hash, scans for malware and submits a signed PASS or FAIL verdict. The contract approves the release only if a count of PASS verdicts reaches a threshold θ (Eq. 5). A layer that adjusts weights by reputation is described separately. The contract records the hash, the IPFS CID, the manufacturer signature, the version, the timestamp and the approval bitmap on the ledger (§III.A, §III.C).

**Delivery.** The image goes to IPFS in encrypted chunks. Devices fetch it over IPFS, over a peer-to-peer mesh or, as a fallback, over a gateway, and choose the path by a utility score (§III.B).

**Checks on the device.** Devices verify the metadata by Merkle proof against a block header obtained from a blockchain node, and check chunk and image hashes against the values on the ledger. They verify the manufacturer signature with a key bound to a decentralized identifier, and compare the version with the highest authorized version on the ledger (§III.A, §III.D). The device thereby "retrieves trustworthy metadata" even "where gateways and P2P nodes are compromised" (§III-A).

**What it leaves open.** The security parameters are not fixed: θ, the admission and reputation of validators, the ledger platform and its consensus, how the header source is authenticated, and how chunk keys are distributed. The version rule (v_new ≥ v_max) contradicts its "strictly monotonic" wording. An on-chain query at install time requires a node that answers state queries, which a client that holds only block headers cannot do on its own [review inference].

**Evaluation.** The security mechanisms are not evaluated. The paper says that its Cortex-M4 devices "executed local verification", but it reports only request duration, from a harness that simulates many devices: 11.06 s at 1,000 requests, against 17.84–21.35 s for the baselines in Table I and 19.23 s for the baseline OCF-BFU in Table II. No attack was run.

### <a id="s20"></a>S20: a private tracker and peer-to-peer distribution

**Design.** [S20](../../studies.md#s20) combines a private BitTorrent tracker run by the vendor (membership, signed torrent files, blacklisting by the ratio of upload to download) with peer-to-peer distribution and a smart contract that holds the firmware hash (§4–5).

**Trust.** The tracker holds both the membership keys and the signing keys, and the same tracker delivers the public key. Devices also check the file against the hash in the contract, but the contract is "deployed by the device vendor", so both checks lead back to the vendor. The contract also has a `kill` function to stop it "when a mistake occurs during the validation process". The text says only that the contract issuer should call it, and no access control is described (§4.2). The hash and the issuer held in the contract "should not be accessible" to non-members, but stay readable to member devices (§4.2).

**Attacks considered.** Six BitTorrent attacks are mapped to mitigations by argument, with "all of which can be counteracted if a private tracker is used" (§5). Blacklisting by ratio targets both members that download too much and members whose high upload rate may spread malicious blocks (Alg. 1, §5).

**Limits.** Validation depends on every member device being online. The authors state that "all IoT devices need to be online all the time" and that contracts "could fail if any IoT member device goes wrong". They cite a blockchain propagation time of 12.6 s from other work as an upper bound for online devices to finish validation, not as a measurement of this system. They name notification through the tracker as a bottleneck.

**Evaluation.** A simulated five-node smart home compares peer-to-peer with centralized download, and a second simulation grows to 100 member devices (Fig. 9). The study also shows an implemented monitoring interface and dashboard (Figs. 7–8), and compares analytically the probability that validation succeeds with an earlier blockchain scheme (Figs. 10–11). No attack was run.

### <a id="s22"></a>S22: a ledger as second point of trust for connected vehicles

**Problem.** [S22](../../studies.md#s22) presents OTA updates as exposed to MITM, rogue and replay attacks. It adds a permissioned Hyperledger Fabric network as a "second point of trust" to a conventional architecture in which the OEM signs (§I, §III).

**Design.** The OEM signs the update, stores the package on its download server and writes the update ID, hash, version and timestamp to the ledger through chaincode. The vehicle downloads the package, computes its SHA-256 hash, queries the ledger over a REST API (a web interface that programs call) and installs only if the hashes match. The OEM is informed of a mismatch (§III, Fig. 1).

**Trust and limits.** The ledger check is meant to work together with "the existing digitally signed OTA updates" (§III-A), but the signature check appears only in the figure and is not evaluated. The OEM runs both the primary server and the ledger, and both are assumed secure, so the ledger is a second copy of the hash inside the same trust boundary. The endorsement policy, the access control of the chaincode and how the vehicle authenticates the REST endpoint are not described. Ordering uses Raft, which tolerates only crashes. The paper claims to prevent replay while stating that it has no "version control mechanisms or rollback protection" (§III, §III-B), and the stored version number is unused.

**Evaluation.** A simulation with Veins, OMNeT++ and SUMO covers 50 vehicles over five network types that download a 40 MB package (latency, Table III). In a MITM test, 88 of 250 vehicles were served tampered packages and, according to the legend of Fig. 2, none of them installed one (§IV–V).

### <a id="s23"></a>S23: Patchman, distribution by untrusted brokers

**Design.** [S23](../../studies.md#s23) (Patchman) lets anyone act as a broker that re-hosts a binary encrypted by the vendor and encrypts it again for each device. A contract for each batch mediates delivery against a proof signed by the device (§3).

**Trust.** Brokers are untrusted, but devices "will install any binary that comes from vendors" (§2.2). The vendor's own server hosts the binary during registration, and constrained devices delegate access to the chain to a trusted gateway. Devices "determine whether they need the update" (§3.2.3), with no rule specified for rollback or the order of versions.

**Integrity and origin.** Both rest on two checks. Devices confirm that the batch contract was created under the vendor's key and that it holds the hash of the binary. Brokers verify that hash and the Merkle root of the keys of the eligible devices before opening their copy to devices (§3.2.2, §4 "Patch integrity"). Devices return a proof of installation.

**Incentives.** Brokers post a deposit that is scaled with their reputation (up to four times the base value for newcomers or low scorers). A successful complaint confiscates it and lowers their score (§3.3–3.4). The vendor releases firmware in batches, so it can put chosen devices (for example by location or role) in the first batch, and set the reward and the time window to push brokers to hurry (§3). The contract enforces the rules for reputation and deposit, but the vendor still decides who is in each batch.

**Evaluation.** The prototype was tested with binaries of 500 B to 10 KB on a local Hardhat network, with timings on a PC and on a Raspberry Pi 3B for both brokers and devices. The paper names on-chain decryption as the bottleneck that may become "major" for large files (§5.2, §6). The only attack exercised is a mock run in which one broker "maliciously sends encrypted binary" to a device, which then files a complaint (§5.1). §5.3 gives the gas cost of the fake-key case. The complaint contract accepts only a key that does not decrypt to the recorded hash, so the run amounts to a fake key, but the paper does not say so.

### <a id="s30"></a>S30: distribution by criticality on Fabric and IPFS

**Design.** [S30](../../studies.md#s30) splits firmware into encrypted chunks on IPFS under a Merkle root recorded on Hyperledger Fabric. It uses identity-based signatures from a key generation center (KGC), delegation to third-party creators by a signed warrant, and a key revocation list on the ledger (§5).

**The verification node.** A single verification node verifies the manufacturer, recomputes the root from IPFS before recording, signs every notification and triggers revocation. Devices verify the signature of that node rather than the manufacturer's, and look up the ledger record by its transaction ID. They install only if the root rebuilt from the retrieved chunks equals both the root in the message and the root on the ledger, which that same node wrote (Alg. 4, §5.3.5). The same node runs the Adaptive Criticality-Based Distribution (ACBD) model, a neural network that decides which devices are notified first, so it also controls timing (relevant to [T7](threats.md#t7) and [T12](threats.md#t12)). The authors name it a bottleneck and propose several load-balanced verification nodes (§7.4.5, §7.4.8).

**Threat model.** The cloud server is treated as a rational, compromisable entity (§3.2.2), but not the verification node or the KGC, which can trace identities. The argument against collusion assumes p &lt; 0.5 per node, while the prototype runs "only one orderer in 'Solo' mode" (§7.4.1), although §7.2 states that ordering is Raft.

**Contradiction in the paper.** §5.3.2 says that registration records only the public key and the pseudonym, while Algorithm 1 (line 18) also records the real identity and the partial private key.

**Evaluation.** The study covers the throughput of the ledger measured with Caliper, bandwidth, chunked retrieval on a simulated poor network and the accuracy of the ACBD model, with an ablation of chunking, the scheduling model and the blockchain (§7.4.6). The dataset of the model is mostly synthetic (22 observed devices extended to 15,000 samples, §7.1). The ablation shows latency rising with the blockchain from 112 to 1,242 ms at 100 nodes and from 845 to 2,340 ms at 500 nodes (Table 10), which the authors accept as a trade-off. No attack was run.

### <a id="s35"></a>S35: ScalOTA, distribution through stations at charging points

**Design.** [S35](../../studies.md#s35) (ScalOTA) keeps the split of signing roles of the Uptane framework at the OEM's Software Update Director (targets, snapshot, timestamp and root). It adds a *publish* role that signs the public key of a third-party Update Distribution Broker into the metadata, so that distribution can be revoked without touching the other roles (§V-C Steps 2–5). The broker runs update stations next to chargers for electric vehicles, which cache images per zone. Vehicles fetch manifests over cellular from the director and images from a station, and check the hash of each image against the manifest signed by the OEM. Stations are therefore trusted for delivery but not for integrity (§V-D Steps 8–9).

**Threat model.** The adversary can compromise keys of the director, the image repository or stations, but "may compromise one but not both servers at the same time", and the director and the repository are assumed "impervious to attackers" (§IV-B.1). Each role signs "with its own key(s)" and the steps require different signatures (§V-B, §V-C), but the paper does not say whether the roles run on separate hosts. Tolerance of a partial backend compromise rests on the stated assumption, and the case of both servers compromised is not analyzed. Confidentiality and the security of the supply chain before packaging are excluded (§IV-B.1).

**Checks at the backend.** On upload, the director checks the producer's signature (Eq. 1) and strict freshness (Eq. 2), and downloads the image and checks its hash (Eq. 3). Only then does it sign the manifest and record it in a Fleet Inventory that it keeps for the circulating fleet (§V-C Step 2). In Step 3 it resolves dependencies across ECUs and signs a bundle with the snapshot role. In Step 5 the distributor's update engine checks the publish and subscriber keys and the manifests again (Eq. 6–7).

**Checks at the vehicle.** If the primary ECU is not trusted, the secondary ECU repeats the full verification, including the producer's signature (§V-D Step 10). In the default flow, the image served by the station is checked by hash against the signed manifest (Step 9).

**Evaluation.** The prototype (about 1,700 lines on the library of The Update Framework, on the Emulab testbed) measures only download time against station coverage, cache hit rate and repository load. No attack was run, although the introduction says the experiments show it is "more resilient to attacks" (§I). The conclusion says that integrity, authenticity and availability are proven in its reference [35], an arXiv version of the same work, while the introduction calls these proof sketches (§I, §VII). They were not checked here. The paper also gives an analytical bandwidth model (§VI-D) and has the broker act as the certificate authority for its stations.

### <a id="s40"></a>S40: a vehicle update system that bypasses the gateway

**Design.** The backend of [S40](../../studies.md#s40) hashes the package, signs it (RSA over SHA3, with "the RSA private key Kpri-a of OTA server"), encrypts it (an AES key wrapped with the vehicle's RSA key) and distributes it. The ECU downloads directly over Ethernet while the gateway only routes (§III). The gateway is bypassed to avoid its performance and storage limits (§III), not for security.

**Who signs.** The paper is not consistent. Its component list gives "signing and verifying operations" to a signature verification server, while its encryption steps have the OTA server sign with its own key. A key management service generates and stores keys, and a certificate authority issues certificates. The signing key belongs to the OTA server that distributes. Custody is attributed only generically to a key management service that "relies on a server password device" to generate and store keys and run the cryptographic calculations (§III). The paper does not say that the server's signing key is held there.

**What it leaves open.** There is no threat model and no versioning or freshness, and the paper says that encryption is used "to guarantee the authenticity" (§III).

**Evaluation.** On test vehicles, a 2.1 GB package took 20.9 min against 71.2 min for the authors' traditional path, and packages with a tampered signature or a replaced file were rejected (§IV). In those tests the OTA server was directly connected over HTTPS to the in-vehicle infotainment unit (IVI), and the packages were altered before delivery. They therefore show rejection at the vehicle, not resistance to an attacker on the path or to a compromised gateway.

## What the secondary studies add

### Transparency, ledgers and anonymity

**<a id="s09"></a>S09.** The only study that models a compromised signing key together with a fake or compromised server, including a split view (showing different records to different parties). It answers with an append-only registry, proof of inclusion and monitors (§II-B, §III). It detects misuse rather than preventing it, and its variant on the European Blockchain Services Infrastructure (EBSI) needs a query gateway that the authors name as a new trusted entity (§IV). A proof of inclusion can be a promise of later inclusion, so detection also depends on the log keeping that promise and on monitors working.

**<a id="s43"></a>S43.** An OEM_Manager, overlay block-management (OBM) clusters and vehicles check hashes and session IDs, and failing blocks are detached and replaced. The adversary "can affect OBM cluster nodes, overlay nodes, or OEM_Manager cloud storage" (§7.1), but vehicles verify against the OEM_Manager's own record. The evaluation in the NS3 network simulator injects one malicious node over 10 runs with 6–27 OBM clusters. It reports 100% detection at 18 clusters, a packet overhead of 8,721 against 54,177–67,100 for earlier schemes, and about 50% faster processing. The claim that the framework guarantees "zero malicious activity" goes beyond this test.

**<a id="s12"></a>S12.** Records a Merkle root and a ring signature, which hides which member of a group signed, on an Ethereum-compatible ledger (a local test network in the prototype, §5). An allowlist names the developer and server accounts (§4.1, §5.4), but a single distribution server still sends all chunks (§3.5). The local test network measures Merkle verification (12 ms for 50 MB), ring signatures (under 25 ms for 50 developers), the gas of state channels, and completion time against a centralized baseline. No attack is run.

**<a id="s36"></a>S36.** Posts a signed update message on public Ethereum and stores the encrypted binary on IPFS, which it assumes "secure from attackers" (§IV.A) and later admits carries risk if compromised (§VII.D). Attribute-based encryption (CP-ABE, where only holders of certain attributes can decrypt) covers "the key, not the software update itself" (§VII.C), although §VI.D.2 describes encrypting the update. The IoT owner reads update notifications from the ledger and downloads the image for its devices, while each device posts its own installation record (§VI.E). The simulation (one manufacturer, 5,000 devices, 45,271 transactions) measures gas cost only.

### Gateways and fleet consensus

**<a id="s29"></a>S29.** The vendor encrypts firmware before it goes to IPFS. A Raspberry Pi gateway, reached through a virtual private network, checks the manifest and the version, decrypts the firmware and relays it. The manifest has a signature field, but no step is described as verifying it, and the device checks only a SHA-256 hash supplied by the gateway and a checksum (CRC). Encryption and decryption take about 60 ms for a 4 MB file, and the paper rates its own design as having no single point of failure (Table I).

**<a id="s31"></a>S31.** Runs a modified Raft consensus among edge nodes. It reports 99.99% detection of unauthorized updates, no undetected penetration in red-team testing and operation under simulated jamming (§5.3), and 94% of vehicles operational during updates and rollback in 8.2 s on average (§4.2.3). The operational figures come from four simulated periods against three baselines (§4.1). No test method is given for the security figures.
