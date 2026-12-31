# Per-study synthesis

This file summarizes what each study proposes, assumes and evaluates for the production and release of an update. The six primary studies come first, then what ten of the secondary studies add. A side-by-side comparison is in [gaps.md](gaps.md). [Back to the stage overview](README.md).

Names that a study gives to its own components are used only in this file. The label (review inference) marks what this review concluded and the study does not state. The secondary studies were read for production and release content only.

**Abbreviations.** CI/CD: continuous integration and continuous delivery, the automated chain that builds and publishes software. ECU: electronic control unit, one of the computers of a vehicle. OEM: original equipment manufacturer, here the vehicle maker. SBOM: software bill of materials, the list of components inside a piece of software. TUF: The Update Framework, a widely used design for software updates. A/B updates: two copies of the system storage, one active and one inactive. OCSP: Online Certificate Status Protocol, a way to ask whether a certificate has been revoked. IPFS: InterPlanetary File System, a distributed file store. PBFT: Practical Byzantine Fault Tolerance, a way for a group of nodes to agree even if some misbehave. TLS: Transport Layer Security, the usual protection of internet connections. TPM: Trusted Platform Module, a security chip that stores keys. A Merkle tree combines many hashes into one root value, so that one signature on the root covers every item.

## Primary studies

### <a id="s03"></a>S03: third-party assessment of every package

[S03](../../studies.md#s03) assumes that deployed software may later prove vulnerable, and explicitly addresses changes in the security assessment of software after deployment. Its architecture is similar to TUF in its rollback countermeasures, and it adds handling of installation failures through A/B updates.

**What it proposes.**

- A Software Assessment Service (SAS) signs a vulnerability assessment for each software package, and requires that packages are built on approved CI/CD tools (§III-A). The requirement on the tools is stated without a mechanism.
- When new vulnerabilities emerge, the SAS revokes the certificate behind the old result. The update server (ZT-OTA server) detects this through OCSP, notifies the integrator and can trigger a fallback (§III-C, §IV). The fallback runs only if the integrator has set a policy for that package in advance (§III-C step 5', §V-A).
- The SAS also certifies code: the abstract says that it revokes its certificates for signing software code as well as those of assessment results.
- Devices download the package from the code repository, which is therefore also the distribution endpoint.

**What it assumes.** The SAS, its assessment repository and the integrator are treated as trusted, although [S03](../../studies.md#s03) states this only for the assessment repository (§III-A). S03 itself notes that Secure Boot, remote attestation and private-key storage are still needed.

**What was built.** [S03](../../studies.md#s03) is a design with a partial prototype of the ZT-OTA server only: nginx, Node/Express, MySQL, an OCSP module and four REST endpoints. One endpoint is a human final approval: the integrator must approve before devices are told to update, after reviewing the latest assessment results and certificate status (§IV, Table II). An automatic block ([A1-R12](requirements.md#a1-r12)) therefore goes beyond S03, where a human approves after the automated check. The SAS, the device client, the A/B fallback, the notification and the rollback logic were not built. There is no evaluation and no threat analysis; formal verification and threat analysis are future work (§V-C, §VI).

### <a id="s05"></a>S05: one signed root for modules from many suppliers

[S05](../../studies.md#s05) targets software-defined vehicles, in which service modules from many suppliers are deployed to arbitrary ECUs. It argues that, because providers "rarely coordinate" their activities, the OEM must detect incompatibilities before services reach a vehicle (§2).

**What it proposes.** The study extends the authors' earlier Merkle-tree scheme (§4):

- The image repository hashes each module and supplies the hashes and the manifest data. It is separate from the OEM repository, which holds the vehicle, ECU and module data (steps 1-5).
- The OEM repository builds the Merkle tree and signs its root "using the private key assigned to the ECU where the software module is deployed" (step 4).
- The OEM repository returns that signature and each module's authentication path to the image repository, which sends them with the image. The package for the OTA master, the in-vehicle component that manages the update, carries the manifest data (steps 5-7).
- The ECU verifies the signature and recomputes the root.

The new contributions are a mapping of feature-based product-line models onto the tree, and coupling metrics that decide how to split one tree into subtrees (§5.1-5.2).

**What it assumes.** On the release side, the OEM repository is the only signer and is implicitly fully trusted. There is no attacker model beyond a one-line mention of a provider that supplies manipulated or malicious services (§3). There is no separation of signing roles, no approval step, no revocation and no anti-rollback rule, and "cryptographic key setup was beyond the scope of this study" (§6).

**What was evaluated.** The coupling metrics are design only. The effect of splitting the tree on proof size follows from the tree height (§6, Fig. 10), and its effect on verification time is measured on the ECU (Fig. 11). The evaluation, on an Infineon AURIX TC49x, covers only the verification side: the cost for the OEM of signing and managing more roots is not measured. The authors call the work "a first theoretical step" (§7).

### <a id="s09"></a>S09: a public log of every signing

[S09](../../studies.md#s09) argues that signatures alone "do not inherently guarantee transparency, integrity of the signing process, or protection against key compromise and insider threats" (§I). It assumes that a key may be stolen and aims to make its use visible.

**The attacks it describes.** Three attacks target the claim that a firmware file is valid for a device, and each needs a stolen key of the Author, the party that publishes the firmware (§II-B):

1. a fake firmware server;
2. a compromised legitimate server that replaces the valid file between the Author's periodic checks;
3. the same server showing the valid file only to the Author (a split view).

The authors attribute the success of these attacks to the Verifier lacking timely access to the same signed statements as the Believer.

**What it proposes.** The Author submits each signed manifest to a transparency registry, an append-only log, which returns a signed proof of inclusion (PoI). The firmware binary, the signed manifest and the PoI are bundled and uploaded to the firmware server. The device verifies the Author's signature on the manifest and the registry's signature on the PoI, so a firmware is valid only if its statement is recorded (§III-A steps 1-4). Monitoring services watch the registry and alert Authors to new statements under their identity (step 5). This is the detection half of the design.

**What was built.** Two variants (§IV; designs in §III-B and §III-C):

- a centralized log on the public Rekor service, with a custom monitor;
- a permissioned-ledger log on the pilot of the European Blockchain Services Infrastructure (EBSI), with a custom monitor. In this variant a device cannot verify inclusion offline and must query the registry through a gateway.

**What was evaluated.** Proof size and latency only; no attack was run. The proof is about 3,880 bytes, a log entry appeared about 12 minutes after submission, and a ledger entry was committed in about 4 seconds (§IV). The independent auditors and the device-side verifier were not built: consumers are only expected to verify.

**Limits that the study states.** A promised inclusion is not followed up, a ledger gateway is a single point of failure or trust, and the robustness of the monitors is left to future work (§III-C, §IV, §VI).

### <a id="s10"></a>S10: signing inside the build pipeline

[S10](../../studies.md#s10) supplies a concrete build-and-sign stage, which [S03](../../studies.md#s03) only requires and [S09](../../studies.md#s09) does not cover.

**What it proposes.**

- Signing moves into a CI/CD runner, the machine that executes the pipeline, so no one handles the key during each signing or release. The key is still generated offline and provisioned manually, and replacing it needs manual regeneration and re-provisioning (§3.5).
- The private key is stored as a repository secret, and is "not stored in plaintext within the source repository or exposed in build logs".
- Each artifact is bound to a commit and build identifier through a version string that combines commit identifier, timestamp and build number (§4.2.2).
- Every push to the designated branch triggers build, signing and upload with no human approval (§3.3, §3.6).

**What it assumes.** The attacker is on the network only (interception of the connection, DNS manipulation, replay and rollback) and has no physical access. The CI/CD runner, the secret store, the bootloader, the public key provisioned on the device and the update server infrastructure are trusted. Compromise of the signing key or of the CI/CD environment is "outside the immediate threat model" and left as a residual supply-chain risk, for which [S10](../../studies.md#s10) recommends hardware-backed key storage, protected branches, reproducible builds, provenance and audit logging (§3.2).

**What was evaluated.** The evaluation runs on an ESP32 microcontroller (Tables 4 and 5, with benchmarks of signature algorithms). None of the eight tests exercises the build or signing stage. Revocation and dynamic key rotation are not implemented, and the transitional update that would replace the key is only described.

### <a id="s12"></a>S12: anonymous developers on a ledger

[S12](../../studies.md#s12) targets the single point of failure and the scalability limits of centralized update servers for autonomous vehicles, and adds the anonymity of developers as a release-side goal (§1).

**What it proposes.**

- Authorized developers create, test and validate an update, and package it compressed and encrypted with metadata (version, size, checksum, dependencies).
- They sign package and metadata with a ring signature: a verifier learns that some member of the developer ring signed, but not which one (§3.3, §3.5.1, Alg. 1).
- The package goes to a distribution server, whose blockchain account records the Merkle root over the chunks of the update and the ring signature. "Only pre-approved server accounts can push updates" (§3.5.1).
- A VehicleManager contract keeps an allowlist of developers and servers, and the current version and root for each vehicle model (§4.1-4.2).

The stated reason for anonymity is to protect developers from targeted attacks (§3.3). The on-chain allowlist is the basis of accountability: unapproved accounts are rejected automatically (§5.4).

**What it leaves open.** Release governance stops there. There is no attacker model, no multi-party approval, and no description of where developer keys live, who may join the ring or how it changes, or how a key is revoked. The authors concede that compliance requires "real-world identity verification and process governance" beyond blockchain addresses, and leave it off-chain (§5.4). Anonymity also cuts against accountability (review inference): a ring signature cannot identify a compromised or malicious signer, which conflicts with [A1-R07](requirements.md#a1-r07) (notifying the party under whose identity a statement appears), although the study claims that it provides non-repudiation (§3.3).

**What was evaluated.** The prototype on a local Ethereum-compatible test network measures verification, ring-signature and gas costs (gas is the fee unit of the ledger). The only hardware it names is an Intel i7 workstation (§5), although §5.3 presents its timings as measured under typical ECU constraints. No attack is run, and the security robustness listed as an evaluation goal is not evaluated.

### <a id="s14"></a>S14: a component list for every release

[S14](../../studies.md#s14) proposes an update model on a private or consortium blockchain, and adds an SBOM to counter software supply-chain threats and reduce server load (Abstract, §I). The model is conceptual: the paper has no implementation, experiment or security analysis, only a qualitative comparison table (§IV).

**What it proposes.** The model builds on the roles of the recommendation ITU-T X.1368 (author, status tracker, consumer, firmware server; §II-C) and maps them onto blockchain nodes (§III-A, §III-B):

- an author node produces the image;
- a registration node verifies it "through electronic signature or hash" and checks that the manifest and the SBOM have no omissions;
- a store node keeps the image in IPFS, while the manifest and the SBOM go on the chain;
- a tracker node compares device versions with the latest version on the chain.

The registration node is the only release gate; who operates it, and with what quorum or policy, is not specified. The SBOM is meant to identify affected devices quickly when a component vulnerability appears (§IV), but its format, generation and matching are not described.

**What it assumes.** The model "assumes that all nodes participating in the blockchain network have a trust relationship" (§III), uses PBFT consensus, and leaves an attacker in the store node to future work (§V).

**What it leaves open.** Author signing is described as desirable in the background on X.1368 and invoked against forgery in the discussion (§IV), but it is not a step of the proposed procedure, and no key, algorithm or device-side verification is given. The study asserts, without a mechanism, that the SBOM addresses component supply-chain attacks (§IV).

## Secondary studies: signing roles, release gating and delegation

Four secondary studies add evidence on who signs and approves a release.

- <a id="s37"></a>[**S37**](../../studies.md#s37) is a qualitative paper on requirements and threat assessment for the existing UniSUF architecture. It contributes an attacker model, requirements R1 to R13, and a threat assessment with low, medium and high probability grades (Threat R: low for in-house software, medium for third-party suppliers), but no implementation or measurements. It has a detailed signing stage, with four signing and key components (PSS, PSA, SKG, CMS), and a passive repository, but no build or CI stage.
- <a id="s35"></a>[**S35**](../../studies.md#s35) has producers sign manifests that the OEM's update director validates and countersigns with its targets, timestamp and root roles. Its snapshot role then signs the resulting bundle (four roles in all), and Tier 1 to 3 suppliers produce images. Its adversary may compromise either the director or the image repository, but not both at once, and it excludes the security of software prior to packaging.
- <a id="s11"></a>[**S11**](../../studies.md#s11) gates publication on a quorum of validators. They check signature and hash, scan for malware and submit signed PASS or FAIL verdicts to a smart contract, and the release is "validated only if Tcons ≥ θ", that is, if the consensus score reaches a threshold. The published metadata holds the hash, the content identifier, the manufacturer signature, the approval bitmap and the consensus timestamp, and devices enforce ever-increasing versions on the chain. Its evaluation measures only the download step; the validator gate is not tested.
- <a id="s30"></a>[**S30**](../../studies.md#s30) uses identity-based manufacturer signatures with a key-generation center, delegates third-party creators through a warrant issued by the manufacturer, and revokes compromised keys through a revocation list on the chain. Its worked example of revocation is a compromised device, but the text extends revocation to any entity, including ones that sign updates (§5.3.7).

## Secondary studies: build machines and supply chain

Three more cover the build and supply-chain stage.

- <a id="s06"></a>[**S06**](../../studies.md#s06) builds firmware from a git commit on an on-premises build machine and names its compromise as the key risk, since "the propagated attack will be much higher". It encrypts the code partition with LUKS (a disk-encryption format), with the passphrase in a TPM and released by an access provider only on a grant token issued by the cloud (§4). This protection is design only: there is no code signing and no security evaluation. The update path itself has a basic template model (§6).
- <a id="s38"></a>[**S38**](../../studies.md#s38) has an SGX enclave (an isolated area of the processor) rebuild the published image and compare it with the hash and size in the supplier's encrypted metadata. Only if they match does it publish that metadata as "block 0", without which ECUs cannot download the rest. This detects a supplier or OEM that tampers with the repository. It uses symmetric keys for each party, not signatures.
- <a id="s01"></a>[**S01**](../../studies.md#s01) describes insider attacks on internal servers: key leakage, tampering with stored updates, and "Unauthorized Software Releases" that bypass testing (§II). Its scheme is an encryption scheme; the paper also claims that it helps against insiders, without a test.

## Secondary studies: attacker models and evidence

Only a few secondary studies state an attacker model that bears on release.

- <a id="s23"></a>[**S23**](../../studies.md#s23) trusts vendors, assumes that vendors and devices do not collude, and lets untrusted brokers redistribute fake binaries or send fake keys (§2.2, §2.3, §3.2.5).
- **[S30](../../studies.md#s30)** has external attackers who intercept or replay messages, a "rational" cloud server and semi-trusted devices (§3.2).
- **[S35](../../studies.md#s35)** has an adversary that can compromise ECUs and keys and intercept all channels, but not both the director and the image repository, nor the cryptographic primitives. Confidentiality and the security of software before packaging are out of scope (§IV-B).
- **[S37](../../studies.md#s37)** names threat actors and goals and grades threats per entity, but has no fixed list of capabilities, and its only scope limit is that entities outside the framework are not attacked directly (§II, §IV-B).
- <a id="s16"></a>[**S16**](../../studies.md#s16) assumes a network adversary in the style of Dolev and Yao (one that reads, changes and injects any message) and lists insider misuse among the threats it considers. It leaves out physical side channels, denial of service and full compromise of the server's private keys (§IV-A). It maps insider threat and audit tampering to immutable audit logging (Table V).
- <a id="s08"></a>[**S08**](../../studies.md#s08) gives only a STRIDE threat table, whose repudiation entry has attackers erasing or modifying logs to hide tampering (§III, Table 1).

The others give only informal threat lists or none.

**Evidence.** [S16](../../studies.md#s16) ran attack tests against a server prototype with simulated devices (Table VI). [S30](../../studies.md#s30), [S35](../../studies.md#s35) and [S23](../../studies.md#s23) add informal or proof-sketch security arguments with no attack run. [S06](../../studies.md#s06), [S08](../../studies.md#s08) and [S37](../../studies.md#s37) are design only, and the security claim of [S01](../../studies.md#s01) is asserted, not tested. This review draws no evidence for a release-side mitigation from these studies: they only support what a primary study already drives.

Six more studies are secondary in this stage: [S02](../../studies.md#s02), [S04](../../studies.md#s04), [S15](../../studies.md#s15), [S17](../../studies.md#s17), [S19](../../studies.md#s19) and [S28](../../studies.md#s28). Nothing in this model rests on them.
