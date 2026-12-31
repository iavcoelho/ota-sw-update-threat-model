# Per-study synthesis

This file summarizes what each study proposes, assumes and evaluates for the delivery path, that is, for everything between the release side and the device that consumes the update. The eight primary studies come first, then what the ten secondary studies add. A side-by-side comparison is in [gaps.md](gaps.md), and the trust patterns that these designs fall into are in [system-model.md](system-model.md#trust-patterns). [Back to the stage overview](README.md).

Names that a study gives to its own components are used only in this file. The label [review inference] marks what this review concluded and the study does not state. The secondary studies were read for delivery-path content only.

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. OEM: original equipment manufacturer, here the vehicle maker. CAN, LIN, SPI: wired links inside a vehicle or between chips; CAN-FD is a faster version of CAN. MQTT: a messaging protocol in which a broker passes messages from publishers to subscribers. TLS: Transport Layer Security, the usual protection of internet connections; in mTLS both sides prove their identity. AES: a standard symmetric cipher. MAC: message authentication code; HMAC is a common type of it. CRC: cyclic redundancy check, a test for accidental errors in data. ECDH: a method by which two parties agree on a key. IPFS: a distributed file store in which a file is addressed by its content (the CID). CP-ABE: attribute-based encryption, in which a file can be decrypted only by holders of the right attributes. HSM: hardware security module. TPM: Trusted Platform Module, a security chip; its NV counter is a protected value that can only grow. AVISPA and ProVerif: tools that search a formal model of a protocol for attacks; OFMC and CL-AtSe are two search engines of AVISPA. MITM: man in the middle, an attacker placed between two parties. DoS: denial of service.

## Primary studies

### <a id="s01"></a>S01: encryption of the update from the manufacturer to the ECU

[S01](../../studies.md#s01) describes the update as a path of several hops: development server, cloud, vehicle interface unit, and then the ECUs over CAN, LIN or SPI. Its Table I lists insider attacks at the server, cyberattacks on the cloud links and tapping inside the vehicle.

**Design.** The OEM encrypts the payload before upload, and only the secondary bootloader of the target ECU decrypts it. The scheme is textbook RSA, presented as partially homomorphic, which means that some computation on encrypted data would be possible. No party computes on the ciphertext, however: the ECU decrypts before flashing, so the homomorphic property is never used. The stated reason for the speed-up ("eradicating the need of decrypting it again", §IV) contradicts the design.

**What it protects.** The scheme gives confidentiality on the cloud and on the bus, but no integrity or authenticity:

- there is no signature and no MAC;
- the interface unit adds only a checksum;
- the integrity check that the ECU makes before running the software is not specified;
- tampering on the bus is dismissed because the diagnostic protocols UDS and KWP have security algorithms, "hence tampering is not possible" (§II-F).

Keys are made per software, so every vehicle that receives a release holds the same decryption key ([T14](threats.md#t14)).

**Evaluation.** Both variants run on a microcontroller with an existing flashing stack (§III-A). The text reports a difference of 2.5 ms against an unnamed baseline (§IV), and Fig. 8 shows a flashing timeline for each variant without units or discussion. The paper claims better protection against insider attacks (§IV) without evidence, and the "full security" of its conclusion is not supported.

### <a id="s24"></a>S24: signcryption and proxy re-encryption

**Design.** In [S24](../../studies.md#s24) the manufacturer signs and encrypts the update in one operation, called signcryption (identity-based and built on pairings), for an update center. The update center stores the update on IPFS and anchors its hash in a smart contract. For each vehicle that asks, it issues a re-encryption key, with which a proxy transforms the ciphertext for that vehicle (§4, §5.1). The vehicle checks the manufacturer's signature again with the same pairing equation.

**Inconsistency.** The paper does not agree with itself about who re-encrypts: §4 says that the manufacturer "signcrypts and re-encrypts", while in §5.1 the update center issues the re-encryption key and the proxy re-encrypts.

**Trust.**

- The scheme states no trust model for the proxy. The related-work section describes proxy re-encryption both as letting a "semi-trusted third party" transform ciphertexts and as using "a trusted proxy" (§2).
- The security analysis (§5.2) contains only correctness propositions, with no argument about confidentiality, unforgeability or collusion.
- The update center decrypts the update and sees plaintext.
- The trusted third party (TTP) that issues every partial key "functions as a faithful body essential to the scheme operation" (§4). Users add their own secret, so it is not obvious that the TTP alone could decrypt. It can forge signatures, because the verification equation depends only on the partial key that the TTP computes (§5.1, key extraction and unsigncryption) [review inference, from the equations].
- The scheme also requires a public-key infrastructure (§4), and it assumes that the signcrypted update reaches the update center "through a secure channel" (§5), which the paper does not specify.
- The introduction notes that cloud providers and OEMs can see which updates each vehicle requests (§1). The design does not address this.

**Evaluation.** No message carries a nonce, a timestamp or a version. Resistance to replay and MITM is still claimed, from an AVISPA run whose text names a different scheme ("ECC-IBASC-MIoT", §6). The evaluation is that run (OFMC and CL-AtSe, both for a bounded number of sessions, Fig. 3) and a cost comparison. The comparison is built from times per operation that the paper gives "as reported", without a source (§7.1): 23.988 ms against 46.879 ms and 29.628 ms (Tables 2 and 3). Table 4 gives a communication cost of 2,048 bits against 3,272 and 2,148 for the compared schemes. There is no prototype.

**Notification.** A "new update release" event is emitted and "the manufacturer adopts a process to inform vehicles" (§4), but the notification channel, and what vehicles check on the ledger, are not specified.

### <a id="s29"></a>S29: IPFS and a Raspberry Pi gateway

**Design.** The update travels from the vendor to IPFS, to a Raspberry Pi gateway, to a wireless module (ESP8266) and to a microcontroller (STM32).

- The vendor compresses the firmware, encrypts it (AES, with a key protected by elliptic-curve cryptography), hashes it and uploads it to IPFS.
- The manifest holds the version, the hash, the CID, a "Signature" field, an expiry date and the dependencies. It is itself compressed and encrypted, and it reaches the gateway through an OpenVPN tunnel.
- The gateway authenticates the vendor with an X.509 certificate and registration data. The paper does not state that the gateway authenticates itself to the vendor, so this hop is one-way as described (§II-J, §III).
- The gateway checks the fields of the manifest, fetches the file, decrypts it, hashes it again and publishes it to the ESP8266 over MQTT with TLS. Before that, the gateway and the ESP8266 authenticate each other with certificates.
- The ESP8266 checks a SHA-256 hash and passes the decrypted image block by block to the STM32 over a local link, which carries plaintext and checks only a CRC. The STM32 keeps the previous version in one of its two slots (§II-G to II-H, §III, Fig. 5).

**What the device relies on.** No step verifies the signature of the manifest. The paper says only that the ESP8266 "will also receive the hash value", most plausibly from the gateway [review inference]. The gateway is therefore in effect the trust anchor for integrity ([T1](threats.md#t1), [T12](threats.md#t12)), and it holds plaintext. The version, expiry and criticality checks run at the gateway, not on the device, and the rollback between the two slots is recovery from errors, not protection against downgrades.

**Inconsistencies.** The gateway decrypts, and the devices are then said to decrypt the file, within §II-J itself and again in §III. The comparison table rates the design as having no single point of failure (Table I), although every update passes through the one gateway. An offline path through unmanned aerial vehicles is described but was "not implemented in this paper" (§II-K).

**Evaluation.** The only measurement is the time to encrypt and decrypt files from 64 KB to 4 MB (Fig. 7), on average "60ms, for a 4MB file" (§III). No attack was run.

### <a id="s33"></a>S33: attribute-based access control

[S33](../../studies.md#s33) argues that static, role-based control cannot meet the needs of firmware updates, and it proposes control based on attributes.

**Design.** The OEM server binds each update to a token, `[HASH(pkgu), CID, SID]`. It encrypts the package with AES under a key derived from its root key and the policy attributes, and publishes the package to the cloud on a broadcast channel that every vehicle can read (§III). It then releases the key through the cloud, only if both vehicle identifiers are on an eligibility list (Algorithms 1 to 3).

**The key path.** This path does not keep the key from the cloud. Algorithm 2 sends the key to the cloud labeled as attribute-encrypted (step 4.i to 4.ii), but the vehicle recovers it with a base64 decode only, which is an encoding and not encryption (Alg. 3, step 1). In the implementation, the secret key is stored with the encrypted data and read from the same update dictionary at the vehicle (§IV). The paper therefore does not show that the cloud relay, or anyone who can read what it forwards, cannot obtain the key and decrypt the package. Confidentiality against the relay is claimed but not established.

**What is not checked.**

- The hash in the token is never checked again, and no MAC or signature protects the package.
- Nothing binds the identifiers of the eligibility check to a key that the vehicle holds. The request token is encrypted under a key that the paper does not define (Alg. 2), so whether the identifiers can be spoofed is unclear [review inference].
- A timestamp and a time delta are attached to each update to show "the legitimacy of the change" (§III; Alg. 1), but no later step checks them.
- There is no explicit attacker model, and revocation is not defined.

**Implementation.** CP-ABE is described but not implemented: the code uses a library "which provides encryption and decryption functionalities using attributes" (§IV), which is plain AES with a comparison of attributes in a dictionary.

**Evaluation.** Resistance to MITM and replay rests on an AVISPA run whose roles (vehicle, attribute authority, policy decision point, policy enforcement point, trusted third party) do not match the algorithms. Its second output (Fig. 3) names the file "NSPK_to_correct.if" from the example folder of the tool, instead of the update protocol of Fig. 2 [review reading of the screenshot]. The "real-world experiments" report no numbers.

### <a id="s34"></a>S34: MQTT notifications with a Merkle tree

[S34](../../studies.md#s34) (MQTree) argues for MQTT over TLS for notifications, because HTTPS pays the cost of a handshake for each connection (§1.1). It adds a Merkle tree, a tree of hashes with a single root value, as a second layer of integrity.

**Design.**

- The server hashes each firmware file and builds a tree over the uploaded files (§4.1). The vehicle builds its own tree over all the firmware files that it holds, existing and new (§4.3.2).
- Upload and download are restricted to a list of allowed parties (§4).
- The update manager publishes the root hash, the version and the URL on the MQTT topic of the vehicle. The in-vehicle gateway downloads the files over HTTPS, computes the root again and compares it (§4.1 to 4.3).
- Access to the topic uses a username and a password kept in an HSM (§4.2).
- The gateway uploads the verified firmware to the microcontroller from the command line, after checking an undefined "secure network connection" (Alg. 3, §4.3.3). Installation runs only when the vehicle is parked and the user confirms (Alg. 3).
- Verification logs are proposed as input to an intrusion detection system (§5.1).

**What it assumes.** The design assumes that "server-side security is impenetrable" (§1.3), and it later concedes that "a compromise of the server-side root hash could indeed lead to serious vulnerabilities", naming persistent verification failures as the example (§6).

**Where the argument does not hold.**

- The paper claims that the Merkle tree protects the update if TLS is broken (§1.3). As described, it does not: the paper describes no signature on the root, which travels in the same MQTT message as the hash and the URL (§4.2). Algorithm 2 also takes the expected root from secure storage, while the text says that it comes from the server. The argument assumes, in addition, that the firmware hash values behind the vehicle's root are held in an HSM (§4.1).
- The "duplicate update" defense compares roots for equality. The paper defines a duplicate update as a resent update message (§2.3) and credits the Merkle check against it (§5.1, Table 4). The comparison would at most skip the same release, and it does not stop an older valid release.
- The broker carries only the notification (hash, root hash, version and file location, §4.2). The firmware is not encrypted beyond TLS, so the HTTPS file server and the gateway see plaintext.

**Evaluation.** Only message latency was measured: 0.116 s for MQTT with TLS against 0.467 s for HTTPS, over 10 transactions (§5.2). The construction and verification of the Merkle tree and the transfer of firmware were not measured, and no attack was run. DoS is explicitly not defended (§5.1), and server redundancy and countermeasures against distributed DoS are left to future work (§7).

### <a id="s36"></a>S36: updates through a public ledger, with payment

**Design.** The manufacturer posts a signed update message on the public Ethereum ledger. It holds an identifier, the hash of the encrypted binary and a wrapped key, and a smart contract verifies the manufacturer's signature. The encrypted binary is on IPFS. The owner of the IoT devices reads the ledger, pays through a contract between buyer and seller, downloads the binary, checks its hash and relays it to the devices. After installation, the device posts a confirmation to the ledger for later audit (§VI.E.3).

**What it assumes.**

- IPFS is "assumed to be secure from attackers" (§IV.A), although §VII.D later concedes a risk if IPFS is compromised.
- The owner reaches the devices over a "private and secure network" (§IV.A). The owner is therefore a trusted relay, and in the message flow the device itself never checks the signature, although Theorem 3 says that it does.
- Device attributes are assumed to be impossible to forge, because they are set in hardware (§VI.E.2).
- A majority of the blockchain nodes is not malicious (§IV.A).

**Inconsistency.** The paper describes in three incompatible ways what is encrypted: CP-ABE over the binary (§VI.D.2), CP-ABE over "the key, not the software update itself" (§VII.C), and a key wrapped to the owner's public key (§VI.D.4). Under the last description, the owner can also decrypt the key.

**Threat model.** It includes a malicious manufacturer, but only for non-delivery and false update records (§IV.B, Theorems 5 and 6). It also includes an attack on notifications, which the ledger prevents according to Theorem 1. Rollback is prevented only because the owner compares versions against "the most-recent notification" (Proof 4), although Table 3 credits the signature, the smart contract and the blockchain.

**Evaluation.** Theorems 1 to 7 are informal arguments. The evaluation simulates the transaction fees (gas) for one manufacturer, 5,000 devices and 45,271 transactions. It has no latency, no CP-ABE measurement, no measurement on a device and no attack. Tests on Raspberry Pi hardware are mentioned (§VII), but no results are reported.

### <a id="s41"></a>S41: an end-to-end channel against curious brokers

[S41](../../studies.md#s41) criticizes update services that run MQTT over TLS, such as those of AWS and Infineon. They have two separate TLS channels, device to broker and broker to publisher, and the broker therefore "can decrypt the SSL-encrypt messages and peeks at the content" (§I). The adversary is an "honest-but-curious broker", which follows the protocol but reads what it relays (§I).

**Design.** The study adds an end-to-end channel inside the MQTT messages. Publisher and device exchange certificates and derive a key with ECDH. The firmware is encrypted under that key and sent in chunks on a topic made for the session (§III-B; AES is named in §VI). Three goals are stated: mutual authentication between client and broker, mutual authentication between publisher and subscriber, and privacy against the broker and against outsiders (§IV).

**What the paper leaves open.**

- The manager is said to sign the encrypted firmware (§III-A), but the signature does not appear in the message flows, in the formal model or in the implementation. The authenticity of the firmware rests on a design statement.
- The end-to-end key comes from the peer's certificate and the party's own private key, with no fresh input (§III-B). As described, it would be the same in every session between the same two parties, and only the random number in the topic name changes [review inference].
- A broker that drops or delays messages is outside the stated threat model (§I), although the formal run lets the intruder impersonate the broker (§V).
- Versions are exchanged in the job and request messages, but no rule against downgrades is stated.
- The validation of certificates is not described.

**Evaluation.** The AVISPA result with OFMC is "SAFE" (for a bounded number of sessions, as Fig. 11 states, without giving the number). It covers the authentication of TLS, the challenge-response and the secrecy of the keys (§V). The model uses ephemeral Diffie-Hellman values, while the text describes ECDH from certificate keys, so the verified protocol is not clearly the implemented one. The prototype (a public, remote Mosquitto broker, two notebooks on one local network, 1 to 20 subscribers, 64 KB of firmware) adds 2.0 to 4.15 s to the connection and 0.3 to 1.9 s to the update phase (§VI). The only baseline measured is the Infineon model.

### <a id="s42"></a>S42: securing the CAN bus

[S42](../../studies.md#s42) considers only the vehicle side: a gateway ECU that distributes update data to lower-level ECUs over CAN. Frames there "do not carry sender identity information", and attacking nodes can attach to the bus to read frames or create false data (§I). Its protocol has three modules.

- **Key distribution.** The gateway encrypts a group key, a random value and its identifier to the public key of each ECU, and the ECU confirms with the random value under the new key (§II-B). ECUs register their public keys with a certificate authority, and the gateway is said to check them by certificate, but that check does not appear in the exchange (Fig. 1).
- **Data transmission.** Each frame is encrypted with AES-128 and carries a sequence number both in the payload and in the CAN identifier. Replayed or out-of-order frames are rejected, and lost ones are sent again (§II-C).
- **Dynamic key update.** After 256 transmissions, eight 16-bit segments of the key are reordered, because otherwise the attacker "will eventually be able to crack the symmetric encryption key as time goes by" (§II-A, §II-D).

**Evaluation.** The demonstration on three STM32 boards runs:

- for key distribution, one dropped frame and one forged confirmation (Table I);
- for data transmission, one replayed frame, one forged frame and one dropped frame (Table II);
- one reordering of the key (Table III).

The attacks were injected through a serial terminal rather than on a CAN bus. Eavesdropping and the capture of the key message are argued, not demonstrated, and recovery after the retransmission is not shown.

**Limits.**

- There is no MAC, so the detection of forgeries rests on matching the 6-bit sequence field in the CAN identifier against one redundant byte of the payload (§II-C).
- Every ECU shares the same key, so a compromised ECU can read and forge everything ([T14](threats.md#t14)).
- The key message is not signed ([T4](threats.md#t4)).
- Reordering eight segments of one key gives at most 8! (40,320) orders and adds no fresh key material.
- An 8-byte ciphertext from AES-128, whose blocks are 16 bytes, is not explained.
- The claims of "real-time performance, and scalability" are not measured.

## Secondary studies: gateways, relays and key handling

Five secondary studies add evidence on what happens between the external interface of the vehicle and the target ECU.

### <a id="s18"></a>S18: the final check moved to the target ECU

[S18](../../studies.md#s18) argues that a central gateway is a single point of failure, and it moves the final check to the target ECU. The update server derives the key of each ECU from a master key, with the key derivation function PBKDF2 and a random device identifier. It derives a session key from a timestamped session identifier, and attaches an HMAC header that, inside the vehicle, only the target ECU can verify (eq. 1 to 19). The server derives the same key.

The gateway is described as "a simple router" (§IV-A3), but it verifies the signatures of the supplier and of the server, since the ECU checks only the HMAC, and it handles ECU keys during provisioning and rekeying. Firmware is not encrypted on CAN. In the update flow, only the server authenticates to the ECU, through the HMAC, despite the claim of direct mutual authentication with the server (§IV-A). Mutual TLS is used between servers and for rekeying (§IV-B(c)). Key provisioning assumes that a trusted device or repair shop relays the keys, with no further authentication (§IV-B(a)). The authors note that rekeying over the air "still cannot eliminate the possibility of attacks", and they recommend offline rekeying.

The evidence is a ProVerif model, and timing on a Jetson TX2 and a Raspberry Pi.

### <a id="s21"></a>S21: a trusted gateway that issues package keys

[S21](../../studies.md#s21) (LigSecOTA) makes the gateway "a trusted entity to authorize OTA software updates" (§III-B). The gateway keeps a manifest of versions to validate the authorization requests of the cloud. The paper does not say that the gateway refuses an older version; it claims that the timestamp check of the ECU does (§VI-C). The gateway issues a distribution key per package, the same for every ECU that receives that package (§VI-B). The package is encrypted with AES and tagged with an HMAC under that key, and the ECU checks it with a header match and a timestamp. A secure-boot check follows installation. Device certificates are bound at issuance to an electrical fingerprint of the device on CAN-FD.

The evidence is ProVerif, which infers integrity and freshness from the secrecy of the keys, and the overhead on LS1028A boards, with benchmarked primitives that include MD5, RSA-512 and DSA-512.

### <a id="s26"></a>S26: a security chip inside an untrusted telematics unit

[S26](../../studies.md#s26) places a TPM inside a telematics unit that is itself not trusted. The TPM verifies the supplier's signature, and only then derives the HMAC keys that the ECU checks, with an NV counter bound into the key policy against rollback. The requirement is that "endpoints shall be terminated only inside the respective trusted components" (Table 1). The paper assumes that no attacker can compromise the TPM, the trusted components of the ECU or the backend (§3.2). It claims protection against rollback and replay through its update authorization policy (§5.2, R05), with the counter held in the TPM of the telematics unit rather than in the ECU, and it derives keys specific to each update, building block and ECU.

Firmware is not encrypted, DoS is excluded, and no attack was run. The policies are implemented and timed.

### <a id="s27"></a>S27: mutual TLS up to the gateway ECU

[S27](../../studies.md#s27) ends mTLS at the gateway ECU, which it attests with a TPM. A Vehicle Update Manager verifies the signature of the manifest "against the OEM's public key embedded in the vehicle's trust store" and checks the hash locally, but the paper does not say where that manager runs. It specifies an expiry date, a counter that can only grow, an alert to the backend on a mismatch, and failover across several channels against DoS. All of its results are projections.

### <a id="s40"></a>S40: packages routed through the gateway

In [S40](../../studies.md#s40) the package "is not stored internally in the gateway but only routed through the gateway" (§III), which avoids the "performance and storage limitations" of the gateway controller. This is an argument about speed, with no threat model. The package is signed and encrypted to the key of the vehicle.

In the tests, the update server was directly connected to the infotainment unit over HTTPS (§IV-A). Two packages, one with an altered signature and one with a replaced file (§IV-B), were tampered with before delivery. The tests show rejection at the vehicle terminal, not resistance to an attacker on the path or to a compromised gateway. A package of 2.1 GB took 20.9 min, against 71.2 min with storage at the gateway (Table 1).

## Secondary studies: device-side checks and other delivery paths

Five more add verification on the device, mesh and low-bandwidth paths, and checks against a ledger.

### <a id="s10"></a>S10: signed manifest and negative tests

[S10](../../studies.md#s10) signs a manifest with Ed25519 in an automated release pipeline, delivers it over TLS with a bundle of trusted certificates, and checks on the device that the version only grows. It is the only study that ran a set of attacks on the delivery path: eight tests on one ESP32. They are a changed byte, an older version, an untrusted certificate, ARP spoofing (redirecting traffic inside a local network), a replay of old firmware, a Wi-Fi cut, a DNS redirect, and metadata modified without a new signature. The replay test sends an older signed version again, so it repeats the downgrade case. Under ARP spoofing, the device failed closed: it refused to continue.

The hop through an edge node is described but not tested, and its trust is not stated: §3.2 lists the server, the runner and the key store as trusted, and places their compromise "outside the immediate threat model".

### <a id="s07"></a>S07: updates over a wireless mesh

[S07](../../studies.md#s07) distributes updates over a mesh of ESP32 nodes. Nodes need "certification before they can communicate" (§III-C1), but the mechanism is not described, and relays check only the packet format. The application node verifies an RSA-2048 signature with a key stored at onboarding. The paper places the private key both on the root node of the mesh, which generates the signature (§III-A), and in the shared folder of the cloud (§III-C2). The signature therefore shows origin only as far as that relay is trusted [review inference]. No encryption of the firmware is described, and the proxy on the server side compares version numbers.

The remark of the authors that the communication "remains insecure" refers to the freshness procedure, whose "up-to-date" reply is an unauthenticated JSON message ([T1](threats.md#t1)).

### <a id="s39"></a>S39: a single HTTPS hop

[S39](../../studies.md#s39) is a single HTTPS hop to an ESP32. Its integrity check "may include" a checksum, a hash or a signature, and its claim that testing showed tampered files rejected "through hash verification" (§III) comes with no setup or data. It also claims a version check, so that "older firmware images cannot overwrite newer ones", and loads a root certificate on the device (§III), again without data.

### <a id="s22"></a>S22: a hash compared with a ledger of the manufacturer

[S22](../../studies.md#s22) compares the hash of the downloaded package with a ledger that the OEM runs. Its MITM is a random substitution made by the simulator. It states that there is no rollback protection, yet §III claims that the architecture prevents replay attacks.

### <a id="s02"></a>S02: updates over long-range, low-power radio

The simulation of [S02](../../studies.md#s02) varies the software size carried over LoRaWAN, a long-range radio network with a very low data rate, while its architecture fetches the image from IPFS [review reading of §4.2.2 and §5]. The maximum average update time is about 40 days, for 50 KB at the lowest data rate and 20 nodes (§5).
