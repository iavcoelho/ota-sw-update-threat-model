# Per-study synthesis

This file summarizes what each study proposes, assumes and evaluates for device-side identity, authorization and attestation. The 13 primary studies come first, in the order of their identifiers, then what the secondary studies add. Where each design places the decision and what the device itself checks are compared in [gaps.md](gaps.md#where-the-decision-sits-and-what-the-device-checks). [Back to the stage overview](README.md).

Names that a study gives to its own components are used only in this file. The label (review inference) marks what this review concluded and the study does not state.

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. TCU: telematics control unit, the ECU that connects the vehicle to the network. OEM: original equipment manufacturer, here the vehicle maker. TPM: Trusted Platform Module, a security chip that stores keys. HSM: hardware security module, a protected device for keys. TEE: trusted execution environment, an isolated part of a processor; Intel SGX (for servers) and ARM TrustZone (for devices) are two products. DICE: Device Identifier Composition Engine, a small hardware function that derives a key from a device secret and the measured firmware. PUF: physically unclonable function, a circuit whose response depends on tiny manufacturing differences. MAC and HMAC: codes, computed with a shared secret key, that show that a message is authentic. TLS: Transport Layer Security, the usual protection of internet connections; in mTLS both sides prove their identity. MQTT: a messaging protocol in which a server, the broker, passes on what others publish under a topic. IPFS: a storage network in which every file is addressed by a hash of its content. ProVerif: a tool that checks a symbolic model of a protocol against an attacker who controls the network. DoS and DDoS: denial of service, and the same from many sources at once. Nonce: a random number used once.

## Primary studies

### <a id="s04"></a>S04: blockchain-verified ECU firmware updates

[S04](../../studies.md#s04) starts from the risk that a hacked central update server installs malicious software in many cars at once, and puts a blockchain between the cloud and the vehicle. The network verifies an update by consensus before it is sent, and ECUs "can use blockchain hashes of firmware versions to verify upgrades" (§1). A smart contract is said to confirm the signature, the version compatibility and the installation. The study gives no contract logic, signer, key, platform or consensus algorithm (§1 and the abstract; §2 names two consensus methods, PoA and PBFT, only as generic options).

For this stage the design is empty. It defines no identity of the vehicle or the ECU, no device credential and no attestation. It does not say how an ECU authenticates the answer of the chain, so the hash on the chain is only as trustworthy as the path that delivers it (review inference). No attacker model is stated.

The study says that it tested the method against replay, firmware modification and man-in-the-middle attacks (§1), and concludes that "experimental results demonstrate improved resilience to data manipulation and replay attacks" (§6). Its evaluation (tables of success rate, processor load and energy, §4) reports no setup and no attack. Its text does not match its tables: it calls the hybrid approach the most energy-intensive, while Table III gives the highest values to the blockchain one. It also concedes that decentralization makes the chain "more vulnerable to distributed denial of service attacks" (§1).

Every mechanism is design-only, and several references in the bibliography are unrelated to the topic, so [S04](../../studies.md#s04) carries little evidential weight.

### <a id="s13"></a>S13: multi-level secure updates on Adaptive AUTOSAR

[S13](../../studies.md#s13) connects an in-vehicle update client directly to the OEM cloud over MQTT. The client is an application on Adaptive AUTOSAR, a standard software platform for vehicles, and sits above the UCM Master, the component that manages installations. This removes the bridge and the gateway of the work it compares with (§IV-C).

Its protection is symmetric. The cloud encrypts the package with AES and attaches an HMAC, and the client decrypts and checks the HMAC through the `ara::crypto` interface before the UCM installs. The authors "have chosen AES over the Elliptic Curve Digital Signature Algorithm (ECDSA) because it is faster", and suggest that "There could be a Pseudorandom Number Generator (PRNG) on the cloud server and the OTA application to derive the same keys" (§IV-B). There is no identity of the vehicle or the ECU and no signature of the origin, so any holder of the key can produce an accepted package. If the keys are shared across vehicles, extracting them from one car compromises the fleet (review inference, [T17](threats.md#t17)). Freshness is required, but no nonce, timestamp or counter is given; the client only asks for an update when the cloud version is later.

Authorization is a matter of operation (§IV-B, Figs. 5–7):

- The OEM administrator marks an update as critical or non-critical, and as installable while moving or while idle (an option stated in the text, not drawn in the figures).
- "The User cannot decline any critical updates".
- Non-critical updates need the owner's acceptance on a phone paired with the car over Bluetooth.

The description authenticates neither the administrator portal nor the consent channel ([T18](threats.md#t18)). The only attacker action modeled in the design is altering a package buffered on the ECU, although §II also lists hacking, remote control and information leakage as risks. There is no quantitative or security evaluation (§IV-D only lists performance factors).

The value of [S13](../../studies.md#s13) for this stage is its policy on criticality and consent, and the clearest example of what purely symmetric authentication of updates leaves open.

### <a id="s16"></a>S16: zero-trust authorization

[S16](../../studies.md#s16) contrasts itself with TUF, Uptane and ASSURED, three existing update frameworks. In its view they trust a device for its whole life after enrollment, and so leave a device that was tampered with, or whose credential was stolen, with standing access to updates. It says that existing frameworks leave the update pipeline "vulnerable to insider threats and supply chain attacks" (§I).

The design puts authorization first. A gatekeeper on the server enforces its access rule before the patch server releases firmware, and re-evaluates trust for each transaction. A device must pass a pipeline of five phases and reach a trust score of 70 out of 100:

- **Identity.** An ECC P-256 key pair, with enrollment bound to the hardware (microcontroller ID, flash capacity, bootloader checksum, secure-boot flag). A mismatch at re-enrollment puts the device in quarantine.
- **Exchange.** A challenge with a nonce, and a signature bound to the context with a counter that must always increase.
- **Score.** Cryptographic checks (40 points), hardware consistency (30) and continuity over time (30).

The two contextual checks are binary. A device with a valid signature and a fresh counter therefore scores 40 + 30 = 70 and is trusted even if its hardware hash has drifted. Network drift is informational only, and quarantine on a hardware mismatch happens at re-enrollment (§III-B, Phase 2 and Steps 5.1–5.3). Decisions derive only from evidence that the verifier holds, never from scores that the device reports.

Its limits for this stage are the following:

- The device itself checks nothing: all verification is on the server. [S16](../../studies.md#s16) signs no firmware and describes no check of it, although a firmware hash is a listed proof item in Phase 4.
- There is no hardware root of trust. The device computes the fingerprint in software. Formal revocation is future work.
- The check that the study calls RBAC (role-based access control) defines no roles. It confirms that the device exists, is active and has a trusted record (the most recent one, with no stated expiry). It is timed (353.51 ms, Table VII) but never attacked.
- The "least-privilege" of the abstract and the "firmware attestation" of the keywords have no mechanism. The introduction claims mutual authentication, but the server is never authenticated to the device.

The threat model lists a network adversary of the Dolev-Yao kind (one who controls the network), replay, device cloning, compromised devices, insider misuse and fraudulent trust scores. It excludes physical side channels, DoS and full compromise of the server's private keys (§IV-A).

Four attacks were run against the live server, and all were rejected (§IV-C): a fabricated fingerprint, a counter replay, a forged signature and a counter rollback. The forged signature is that of the device's authentication message, not of firmware. §IV-G adds the concurrent reuse of a nonce (only one of ten simultaneous requests on one nonce succeeded), a counter race and malformed payloads. The pipeline "was validated in a software simulator" (§V): no ESP32 microcontroller or other hardware was used, and the costs on the device are estimates from published benchmarks (§IV-E). The table numbers in the text of [S16](../../studies.md#s16) do not match its captions, so this repository cites the captions.

### <a id="s17"></a>S17: firmware updates with a blockchain and a PUF

[S17](../../studies.md#s17) argues that the two blockchain update schemes it compares with do not authenticate the receiving device, so "Any malicious IoT device can access the firmware" (§IV). It proposes device authentication with a PUF on an Ethereum contract, with IPFS storage and several manufacturers.

- **Registration.** "the manufacturer will send n number of challenges to the device and n number of responses will be generated by the device". Both files go to IPFS, and only their hashes are stored on the chain with the device ID (§III-A, Fig. 2).
- **Authentication.** A blockchain node sends the stored challenges again and the new responses are uploaded to IPFS. "The blockchain will check if this hash from IPFS is equal to the hash stored in the blockchain" (§III-A). Fig. 2 places the comparison on the line of the node. This review takes the node as the party that compares, so nothing is checked on the device.

The design has three weaknesses (review inference, [T2](threats.md#t2)):

- The study does not say whether the response files are encrypted or access-controlled, although by its own account IPFS files are "readily available for viewing and downloading" (§III).
- The same challenges are reused with no nonce, so a captured or downloaded response file can be replayed indefinitely.
- An exact match of hashes leaves no room for the noise of a PUF.

Fig. 2 draws the firmware download from IPFS after the device has been found valid. No described step enforces that order, and the content address is public, so a device that was not authenticated could fetch the file too (design-only side path, [T11](threats.md#t11); reading of the figures).

The device checks no firmware signature. Publication is limited on the chain to registered manufacturer addresses, and the manufacturer scans the binary with VirusTotal before upload (§III-A), none of it on the device. The version check only tests whether two upload times are equal, so it gives no ordering and no rollback check, and there is no revocation.

No PUF is implemented or simulated. The evaluation is the gas cost (the fee for running a contract) of three operations on a test network: contract deployment, file upload and file download (Table I). Implementing the PUF in the real world is future work (§V). [S17](../../studies.md#s17) is the only device identity based on a PUF in the review, but it is design-only and states no protection for its reference data.

### <a id="s18"></a>S18: multi-factor authentication

[S18](../../studies.md#s18) targets what it sees as a structural flaw of designs based on Uptane or on key derivation: authentication ends at the central gateway (CGW), a single trust anchor. If the gateway is compromised, the entire update path is exposed, and ECUs cannot be uniquely identified on the bus. The adversary controls all external and internal network traffic, but cannot access keys held by an ECU or the server's private key.

The scheme works as follows:

- Each ECU has a key derived with PBKDF2 from one server master key and the ECU ID.
- For each update, a session key is derived from it with HKDF, and the packets carry an HMAC under that session key.
- Rekeying runs over mTLS and delivers new keys with an ECDH key agreement.

This removes the dependency on the gateway for updates. ProVerif reports that the packet installed on the ECU and the session key it accepts are the server's even when the gateway is bypassed, while the two queries on the packet that the gateway sends "cannot be proved" (Table 2). Initial distribution is not modeled, and rekeying is not modeled with a hostile gateway.

The remaining weak points are these:

- **Rekeying.** The server signs the new key list, the gateway verifies it, runs the key agreement with each ECU and encrypts each new key (Eqs. 25–32). The gateway therefore appears to see every new key in clear (review inference: the text speaks of "a list of encrypted key values", but Eq. 30 has the gateway encrypt the new key), and the ECU verifies no server signature. The query on the confidentiality of rekeying has the expected outcome "false or cannot be proved", which the study counts as a pass. This review reads it as inconclusive rather than as a proof (§V-B, Table 2; review inference).
- **Initial keys.** Distribution at manufacture happens "without additional authentication", relying on the trustworthiness of the official distributor (§IV-B(a)).
- **Role of the gateway.** It is described as a simple router, yet it handles credentials during distribution and rekeying. The study concedes that remote rekeying cannot fully eliminate attacks, and recommends rekeying offline in a trusted environment.
- **One master key** derives every ECU key, and the factors of the "multi-factor" authentication are not explicitly listed.
- **One-way authentication.** The study claims mutual authentication, but the server derives the ECU key from an ECU ID that the gateway supplies, and never challenges the ECU. None of the ProVerif queries, which cover integrity, authenticity, freshness and the confidentiality of rekeying, covers authentication of the ECU to the server (review inference).
- **Version.** The ECU checks a timestamp on the session ID, but no version comparison on the ECU is described (review inference).

The prototype is a small testbed, with the server on a Jetson TX2 and the ECU on a Raspberry Pi 4. Deployment on a real vehicle is future work (§VI). The 71 KB binary, built on an unoptimized library, rules out ECUs with only a few kilobytes of memory, and the study claims suitability from hundreds of kilobytes (§V-D).

[S18](../../studies.md#s18) criticizes [S26](../../studies.md#s26) for keeping a single trust base in the vehicle. The point holds, although [S18](../../studies.md#s18) places that base at a gateway rather than at the TPM of [S26](../../studies.md#s26). It also criticizes [S13](../../studies.md#s13) for a key table whose keys "can be inferred or recorded through repeated use" (§II-A).

### <a id="s19"></a>S19: decentralized identifiers on a ledger

[S19](../../studies.md#s19) replaces the certificate authority, a single point of failure given incidents such as DigiNotar, with decentralized identifiers (DIDs, a standard of the World Wide Web Consortium) on the IOTA ledger (§1). The OEM and each vehicle have a DID, and "DIDs and DID documents are registered on the IOTA ledger" (§3.2.2). The same passage says that the DID document "includes the associated pair of public and private keys". Read literally, this would publish the private key, and it is probably a wording error (review inference).

The OEM issues the vehicle a verifiable credential with its firmware version, its eligibility for updates and a status entry for revocation (`RevocationBitmap2022`, held in the OEM's DID document; a review inference from the status identifier in Fig. 2). To send an update, the OEM wraps its own credential in a signed presentation. The vehicle "verifies the VP by checking its digital signature and ensuring that the included VC is valid", with the OEM key resolved from the ledger. It then compares the hash of the downloaded firmware with one stored in a ledger output (§4, Figs. 4–5).

The claims go further than the message flow:

- **Vehicle authentication and role-based access** are claimed (§§3.1, 5.1, 7), but in Figs. 3–5 only the OEM presents a credential. No step verifies the vehicle's credential or enforces its `access_rights` claim, so authentication is effectively one-way (review inference).
- **Revocation.** After installation the vehicle's credential "is revoked, and a new one is generated" (§4). The study does not tie this to the success notice of Fig. 5, so the trigger and its authentication are not described (review inference: unauthenticated). The claim that revocation prevents rollback has no check on the device (§3.2.2).
- **Scope and freshness.** The design works at the level of the vehicle only, with no ECU identities. No nonce or expiry is shown or described for the presentation (its content is left out in Fig. 3), and the hash algorithm is named only generically (§3.1).
- **Reference value.** The ledger hash is not shown to be bound to the OEM key (review inference, [T15](threats.md#t15)).

The root of trust moves from a certificate authority to the DID key of the OEM and to the vehicle's view of the ledger. Only latency was measured, on a laptop and a cloud virtual machine (Table 2). The STRIDE analysis is argued, not tested.

### <a id="s21"></a>S21: LigSecOTA, a certificate tied to hardware

[S21](../../studies.md#s21) covers the automotive path from the cloud through the T-Box (the telematics unit) and the gateway to the ECU. It criticizes certificates tied to physical identifiers such as the vehicle or ECU number, which "can be cloned or modified through ECU replacement, firmware reprogramming, or identifier spoofing" (§I-B).

**Identity.** Its "one-machine-one-certificate" identity samples the bit timing of each ECU on the CAN-FD bus, which varies with its crystal oscillator. It classifies this fingerprint with a neural network and writes it into an X.509 certificate. The study says that a fingerprint already in the OEM database implies an earlier application, which this review reads as a rejection of duplicates (§V-C; review inference). The fingerprint is used only at enrollment:

- "The OpenSSL tool first generates a pair of keys for the ECU" at the OEM. How the private key reaches the ECU and is stored there is not described (§V-D).
- The authentication protocol never measures the fingerprint again. Key theft and reflashing, the threats that motivate it, are therefore not covered (review inference, [T16](threats.md#t16), [T2](threats.md#t2)).
- The cited accuracy of 99.99% comes from the authors' earlier work, and revocation is claimed without a mechanism.

**Authorization.** The gateway, which the study assumes to be trustworthy, as it does the OEM (§III-A), is the key authority in the vehicle:

- It verifies the certificate of the cloud server and, by the same protocol, those of the ECUs and the T-Box (§VI-A).
- It generates the authorization key of each party and the distribution key of each package.
- It approves the request against its version manifest "If the request is reasonable" (§VI-B), a rule the study does not define. For an unreasonable request, the only stated action is an alarm to the owner. The follow-up steps that issue the package key depend on a reasonable request, although the study does not say that the request is rejected.

The ECU checks only a header match, a timestamp and an HMAC, under a key that the gateway, the cloud and all ECUs that receive the same package hold ([T17](threats.md#t17)). A functional check after installation and secure boot are claimed without a mechanism (§VI-C), and no authentication of the success report to the gateway is described (review inference: unauthenticated).

ProVerif models only the exchange between gateway and cloud, under the assumption that certificates are "secure and authentic" (§VII-B). Integrity, access control and freshness are inferred from the secrecy of keys, and the evaluation measures overhead only.

### <a id="s25"></a>S25: lightweight ECU attestation

[S25](../../studies.md#s25) targets a gap after the update. Earlier work secures the transmission of an update but not the processes of every participating ECU, so the vehicle cannot prove that all ECUs run the expected software before it leaves the update-ready state. Attacks on the backend, on update transmission and on availability are excluded, and so is compromise of its trusted components (§3.2). Otherwise the attacker may compromise ECUs.

A TPM 2.0 on the TCU works with a small DICE root of trust on constrained ECUs. Together they are everything that has to be trusted, without relying on the software of the host. The steps are these:

- The Update Supplier, the backend, signs the authorization policies of the ECUs with its key (§§4.2–4.3, Fig. 4).
- The driving-inhibit controller challenges the TCU. The TCU can answer only when the attestation bit field, held in the TPM, shows every ECU attested.
- The key that answers is sealed by a policy created inside the TPM, while the policy signed by the backend only authorizes writes to the bit field (Figs. 3b and 5b for the sealing policy, Fig. 4b for the backend-signed one).
- The TPM also holds its own identity key, whose public part goes to the backend (§§4.2–4.3).

The limits are the following:

- DICE protects boot time only, so a compromise at run time is not covered.
- Policies must be generated again for each software change.
- The discussion of collective attestation, as one way to scale, notes that intermediate verifiers would add trusted components (§6.3).
- The ECU does not verify the update image or its origin. An update key on the side of the ECU is future work (§4.1). Distribution is left to a scheme such as [S26](../../studies.md#s26), and integration with distribution is the second item of future work (§7).
- Fig. 4a has the backend derive the attestation key of each ECU through the DICE chain, so it needs the device-unique secret or a value derived from it (review inference). The study does not say which, or how it is protected.

The prototype (a Raspberry Pi 3 with a TPM, and an STM32G071 microcontroller with DICE) measures timing and bus overhead. Security is argued (§5). [S26](../../studies.md#s26), by the same authors, supplies the distribution half that [S25](../../studies.md#s25) assumes.

### <a id="s26"></a>S26: update distribution based on a TPM

[S26](../../studies.md#s26) is the companion of [S25](../../studies.md#s25), by the same authors and at the same venue. It argues that symmetric schemes in the vehicle force the backend to store every key of every ECU, an attractive target (§2.2). It puts a TPM 2.0 at the TCU as a "cryptographic proxy":

- **Provisioning.** Each ECU has a base secret, deployed in a secure environment, during ECU production or assembly in the plant, into both the TPM and the trusted component of the ECU. Who creates it there, and whether the plant keeps it, is not stated. In the TPM it is wrapped in a key that cannot be exported and that is usable only under a policy signed by the backend (§4.2).
- **Update.** The TPM verifies the backend signature inside a protected session. Only then does it derive a key from the base secret and the firmware hash, and compute the HMAC that the ECU checks (§4.3.1).
- **Installation.** A signed policy checks a version counter and collects signed "update-ready" answers from condition ECUs, such as the immobilizer (§4.1), the motor controller, the battery controller or the head unit (§4.3.2).

As a result, "the backend does not need to store or know any security-sensitive symmetric vehicle keys" (§3.1). The only security-sensitive backend key left is the one that signs updates. The study proposes to keep it offline behind an air gap (§5.2, its own requirements R01 and R06). However, its Fig. 2a places the update signature and the encrypted session salt inside the air-gap box and creates the per-session policy outside it, and Fig. 3a has no such box.

The attacker model is strong: a network attacker, plus physical and run-time compromise of the TCU or of other ECU hosts. Still, "none of our attacker types can compromise our trusted components on the ECUs and in the backend as well as the TPM" (§3.2), and DoS is excluded. Some points stay open:

- The target ECU never checks the backend signature itself, so the TPM is a single anchor in the vehicle ([T4](threats.md#t4)).
- Readiness answers are trusted rather than attested. Condition ECUs start from their own trusted components (§5.2, requirement R04), but the anchor does not verify their state.
- The confirmation of the owner appears in the design only (§3.1, Table 1 R04, Appendix B, [T18](threats.md#t18)). The prototype implements challenge-response with one to three condition ECUs (§5.1, Tables 2–3).
- Rotation or revocation of identity keys and encryption of the firmware are not addressed.

**The rollback counter is specified in three ways that conflict:**

- The policy of Fig. 3b passes whenever the counter is at least 1, so raising the counter never invalidates a policy that was issued.
- The text of Appendix B says that the check passes while the counter is greater than the value in the policy, yet fails once the backend increments it.
- Listings 2 and 4 pass only while the counter is below the value in the policy (a signed less-than comparison).

Only the listings match §5.2, where old updates are discarded because they are "bound to a lower counter value". The study does not settle who increments the counter (§5.2: with each update; Appendix B: the backend).

The evaluation measures timing and message size on a prototype with Raspberry Pis and a TPM (Tables 2–3). Security is argued requirement by requirement.

### <a id="s28"></a>S28: remote firmware update with a blockchain and an edge server

[S28](../../studies.md#s28) combines an Ethereum contract (on the test chain Ganache), a cluster of IPFS nodes and an enterprise edge server that distributes firmware to small microcontroller devices over MQTT (§III, Fig. 1).

- The manufacturer's server signs each image with ECDSA, encrypts it under a session key for each release, and records the version, content address, hash, signature and device type on the chain.
- The edge server holds the private half of the key hierarchy that wraps those session keys: "the main server retains only the XPUB, while the local server holds the XPRV" (§IV). It decrypts the image and "publishes the plaintext firmware and metadata via MQTT to per-device topics" (§III-C).
- Each device recomputes the hash and verifies the ECDSA signature before it writes the image, with two memory banks and automatic revert. How the device obtains the verification key is not stated.

No device credential is specified. A Device Contract keeps update records per device, and devices have a TLS stack (§§III-B–III-C). Any subscriber to a device topic would therefore receive plaintext firmware (review inference, [T11](threats.md#t11)).

The life of the keys is managed in a contract. The restriction to the `MANAGER_ROLE` is explicit for adding the group key; for revocation the study says only that the manager calls it. Revocation is enforced at the edge server, not on devices.

[S28](../../studies.md#s28) is one of only two primary studies of this stage that run attacks, with 40 trials each:

- Firmware and hash fields tampered with on MQTT were never accepted, and neither was an older package issued again after the upgrade (the study's "replay-downgrade"). The outcomes were read from the logs of the edge server and the device, with verification at both. A hostile edge server was not tested.
- With the group key assumed leaked, stale updates were accepted in all 40 trials until `revokeKey()` was called, and refused after that. Enforcement at the edge server came 16.1 s after confirmation on the blockchain (Table IV; the definition of the metric counts from the `revokeKey()` call instead).

These results have limits:

- The testbed lists STM32 and ESP8266 microcontrollers, but the text on latency calls the Raspberry Pi results an upper bound and leaves measurements on the two microcontrollers to future work. The endpoint of the attack trials is therefore not stated (§V-B).
- No forged signature was tried, and leakage during key distribution was not attacked.
- The check that blocked the older package is not described. Since stale updates passed before revocation, it does not appear to be general (review inference).
- Revocation covers the group key rather than the signing key that the study claims it covers.
- Reports after an update are self-reports recorded on the chain with no authentication described, and the text and Fig. 3 disagree on who holds the master secret (review inference).

### <a id="s32"></a>S32: tiered access control on a blockchain

Despite its title, [S32](../../studies.md#s32) describes decentralized access control for the Internet of Things rather than an update mechanism. A private, hierarchical blockchain has "Blockchain Managers" at local, fog, core-fog and cloud tiers, each with separate software components for authentication, signature verification and authorization (§§III–IV).

- "A secret key must be shared by each device or node". The key comes from the miner of the tier or from an unspecified key agreement, and it is unclear whether one key is shared across a tier or held between pairs. The managers admit devices that hold it.
- "By using symmetric key methods, we solely check for data modification" at the device tier, while upper tiers verify public-key signatures (§III-C; RSA appears only as an example in the pseudocode of Table I).
- Authorization uses a mandatory access-control policy, stored in the managers and in block headers, with transaction types for access, update, add, remove and monitor (§§III-A, IV).

There is no attacker model, no key storage, no verification of updates on the device, no freshness and no attestation. The description is inconsistent in places: one figure reference, for example, points to a results chart. The results claim that the design "reduced software update attack risk by 70%" (§V) and give other percentage gains with no method, while the study states that its limitations "will be clear when it has been put into practise and tested" (§V) and leaves a deployment on a Raspberry Pi to future work (§VI).

All mechanisms are design-only. [S32](../../studies.md#s32) contributes at most an example of an access policy held by tiers, with shared symmetric keys ([T17](threats.md#t17)).

### <a id="s38"></a>S38: a trusted execution environment at each end

[S38](../../studies.md#s38) protects the repository server and the ECU with a TEE at each end (Intel SGX and ARM TrustZone). The attacker controls the entire operating system on either side, and may be a privileged administrator of the server. The study states five properties: software confidentiality, software integrity, ECU authenticity, rollback prevention through software expiration, and availability. Attacks on availability are declared out of scope.

- **Identity** pairs a public ID with a symmetric communication key (CK). The manufacturer writes the CK of the ECU into persistent memory of TrustZone. The keys of the supplier and the manufacturer reach the server only after attestation of its SGX enclave, which seals them. How the CK of the ECU reaches the server is not stated (review inference).
- **Release.** Each block of the image is encrypted with the list of permitted ECU IDs, which the enclave checks before release. A consistency check of the supplier's metadata guards the initial block.
- **Rollback** is argued through a version number and a sequence number that accompany the encrypted software, with the server checking for a higher version (§§4.2, 7.2). No expiry mechanism and no version comparison on the ECU are described.

Its limits are these. There is no formal proof. DoS, deletion, side channels, repudiation and attacks that mix software are not addressed. No MAC is enforced: the port uses AES-CTR plus an unkeyed hash, although §7.2 argues that tampering causes a MAC mismatch. The OEM (§7.2) and Intel's attestation service (§3.1) are trusted.

The prototype (OP-TEE, an open TrustZone system, on a Raspberry Pi 3, and an SGX server built with CACIC-DevKit and Gramine) measures latency only.

### <a id="s43"></a>S43: failsafe blockchain framework for connected autonomous vehicles

[S43](../../studies.md#s43) distributes patches through blockchain clusters assigned by geography. An OEM_Manager coordinates them and holds session IDs, software data and a map from each vehicle to its blockchain address (§3, Fig. 1).

**Identity.** The vehicle is identified by a private key: "When the vehicle is manufactured, this private key is assigned, and we assume that the ECU is tamper resistant" (§3.1). The "digital signature" is a fixed format in which "the first set of bits corresponds to the hash value, and the other half corresponds to the session ID" (§3.1); no signing key or verification equation is given for it. §4 claims elliptic-curve key pairs at server and client and authentication in three layers (OEM_Manager, OBM cluster, vehicle) with salted hashing of user passwords, and §5 a new key for each transaction. The check on the vehicle (§3.3, §4, §6(v), Fig. 3), however, compares hashes and session IDs, with a key check in Fig. 3 that is not specified. The STRIDE analysis in §7.1 reports no result per threat (review inference).

**Check before installation.** The vehicle compares the hash and session ID from the block with those from OEM_Manager and with the hash of the downloaded patch. On a mismatch it "discards the new software update notification and blocks that session ID inside the chain system" (§3.3). The checks are design-only. Their reference values come from OEM_Manager, whose cloud storage the attacker model says can be affected (§7.1). The vehicle cross-checks two values that the registry writes, so the check is defeated if the registry controls both (review inference, [T15](threats.md#t15)).

**Alerts and blocking.** No authentication is described for the mismatch alert that a vehicle raises. The vehicle blocks the session ID in the chain, and OEM_Manager detaches the affected block after it verifies the alert, without saying how (§§3.3, 6(v)). The registry also blocks a region whose history shows malicious activity (§3.1). That a forged alert could trigger either block is a review inference ([T19](threats.md#t19)).

**What "failsafe" means.** The word refers to the ledger and the service. A tampered block is detached and "a new block is immediately created" (§5), and load moves off failed nodes. Requests that find no available node wait or are canceled (Fig. 5), and §6(v) also uses "Canceled" for a hash mismatch after download. There is no safe state on the device, no rollback protection and no verification after installation, and no authentication of the "Finished" acknowledgment is described.

**Evaluation.** A simulation with the network simulator NS3 covers detection at the level of the ledger, with one malicious node, and latency. The detection plot appears to contradict its text, and the claim that the framework "guarantees zero malicious activity" (§8) is not tested. The "almost 50%" saving in processing time compares the framework's steady state with its own start-up (Fig. 8), not with another system. DDoS, Sybil and brute-force attacks are named as future work (§9).

## Secondary studies

These studies have their main contribution in another stage. They support what the primary studies establish, and drive nothing in this stage.

### Where the device's trust anchor sits

Six secondary designs place an origin check on the receiving side, each with a caveat:

- <a id="s27"></a>**[S27](../../studies.md#s27)** gives each vehicle a unique X.509 certificate at manufacture and enforces mutual TLS with the gateway ECU. It has the TPM, or an equivalent HSM, produce an attestation report of the gateway's firmware before the session, so that "compromised ECUs cannot successfully authenticate" (§III-A). Who verifies the attestation is not specified. Its update manager, an orchestration component not stated to run on the target ECU, checks the manifest signature against the OEM key in the vehicle's trust store (§III-B). Its results are "expected", drawn from "protocol benchmarking data drawn from comparable implementations" (§V), so everything is design-only.
- <a id="s08"></a>**[S08](../../studies.md#s08)** stores manufacturer public keys in a TPM 2.0 at the TCU for signature checks, not at the end ECU. It lets zone controllers accept packages only from "certified and authorized devices" (design section, Table 2). It has no evaluation either.
- <a id="s05"></a>**[S05](../../studies.md#s05)** has the ECU verify the root of a Merkle tree (a hash that covers all parts of the update). The OEM repository signs the root with the private key assigned to that ECU. The check is measured on an automotive microcontroller with its security module (§4 steps 4, 7 and 8).
- <a id="s12"></a>**[S12](../../studies.md#s12)** has the vehicle verify a ring signature, which authenticates the update source while keeping developers anonymous (§3.5.4).
- <a id="s11"></a>**[S11](../../studies.md#s11)** has devices verify the manufacturer's signature with a key bound to a decentralized identifier, check metadata by Merkle proof against a block header, and enforce a minimum version from the chain. It names a light-client protocol for its authenticated block root without explaining how the root is authenticated (§III-A; signature and version checks in §III-D).
- <a id="s24"></a>**[S24](../../studies.md#s24)** has the vehicle check the manufacturer's signcryption (signature and encryption in one step) again, but a trusted third party issues every partial key.

Two secondary ledger designs describe no check of the manufacturer's origin on the device:

- <a id="s30"></a>**[S30](../../studies.md#s30)** has devices verify the signature of a verification node rather than that of the manufacturer, with a key revocation list on the chain.
- <a id="s36"></a>**[S36](../../studies.md#s36)** describes a flow in which the smart contract verifies the manufacturer's signature and the owner compares the hash (§VI-E), although a malicious owner is in its threat model (§IV-B). Its security argument says that the device verifies the signature (§VIII-B, Theorem 3), but no step of the flow shows it.

<a id="s37"></a>**[S37](../../studies.md#s37)** supports two requirements of this stage: verification at the end node against an anchor held locally ([A4-R23](requirements.md#a4-r23)), and keys bound to a TEE with authenticated calls ([A4-R02](requirements.md#a4-r02)).

### Who may receive or sign an update

- <a id="s33"></a>**[S33](../../studies.md#s33)** releases the AES key only if both vehicle identifiers are on an eligibility list, but nothing binds those identifiers to a key that the vehicle holds.
- <a id="s42"></a>**[S42](../../studies.md#s42)** has the gateway encrypt a group key to the public key of each ECU, registered with a certificate authority. The certificate check does not appear in the exchange, and the shared group key lets any ECU on the bus forge traffic for the others (review inference, [T17](threats.md#t17)). Its attacks are serial commands from a PC acting as an outsider (§III-B/C).
- **[S05](../../studies.md#s05)**, on the release side, has the Merkle root signed but states that "cryptographic key setup was beyond the scope of this study".
- **[S12](../../studies.md#s12)** lets "only pre-approved server accounts" push updates while keeping developers anonymous.

[S05](../../studies.md#s05) leaves the setup of its signing key out of scope, and [S12](../../studies.md#s12) has vehicle IDs and a registry per model but defines no key or credential per vehicle. Both therefore depend on the per-device credentials that this stage examines.
