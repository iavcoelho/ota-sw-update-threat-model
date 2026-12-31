# Gaps

This file compares where each primary study places the authorization decision and what the device checks by itself, and lists what the studies leave open (research question RQ5). [Back to the stage overview](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. OEM: original equipment manufacturer, here the vehicle maker. MAC: message authentication code, a tag computed with a shared secret key. TPM: Trusted Platform Module, a security chip that stores keys. HSM: hardware security module. TEE: trusted execution environment, an isolated part of a processor; SGX (for servers) and TrustZone (for devices) are two products. DICE: a small hardware function that derives a key from a device secret and the measured firmware. PUF: physically unclonable function, a circuit whose response depends on tiny manufacturing differences. DID: decentralized identifier, published on a ledger (IOTA is one ledger). IPFS: a storage network in which every file is addressed by a hash of its content. ProVerif: a tool that checks a symbolic model of a protocol. Nonce: a random number used once.

"No primary study" means none of the 13 primary studies of the stage. The label [review inference] marks what this review concluded and no study states.

## Where the decision sits and what the device checks

| Study | Device identity and key custody | Who decides | What the device itself checks | Freshness and revocation |
| --- | --- | --- | --- | --- |
| [S04](../../studies.md#s04) | None defined | Blockchain consensus and an unspecified smart contract | Firmware hash against an on-chain hash (design; hedged as "can use") | None specified |
| [S13](../../studies.md#s13) | None; shared symmetric keys, possibly derived by matching generators on both ends | OEM administrator (criticality); owner via phone for non-critical updates | Decryption and MAC through the platform's crypto interface (claimed) | Freshness claimed without a mechanism |
| [S16](../../studies.md#s16) | ECC P-256 key in software; server-held hardware fingerprint | Server: trust score of at least 70, then checks of enrollment, status and trusted record per transaction | Nothing; all checks server side | Single-use nonce, monotonic counter, quarantined and revoked statuses |
| [S17](../../studies.md#s17) | PUF responses, stored on IPFS (encryption not stated) | Blockchain node compares response-file hashes | Nothing; the device only answers the challenge | None; static challenges, no revocation |
| [S18](../../studies.md#s18) | Per-ECU key derived from a server master secret, stored in the ECU's TPM | ECU (MAC); gateway checks two signatures | MAC under a per-update key; timestamp | Timestamped session ID; token-gated renewal |
| [S19](../../studies.md#s19) | One DID per vehicle on IOTA; custody unspecified (the DID document is said to include the private key) | Vehicle, one way (OEM to vehicle) [review inference; vehicle authentication claimed] | OEM presentation signature with a ledger-resolved key; ledger hash | Revocable credential at the issuer; no nonce |
| [S21](../../studies.md#s21) | X.509 per ECU with an enrollment-time bit-timing fingerprint; key generated at the OEM | Gateway (authentication, key generation, manifest check) | Header match, timestamp, MAC under a gateway-generated key | Timestamps; revocation claimed |
| [S25](../../studies.md#s25) | DICE secret in the ECU; TPM keys at the telematics unit | TPM policy at the telematics unit gates the drive state | DICE-derived attestation key proves the loaded firmware; the update image and its origin are not verified (ECU-side update key is future work) | Counter revokes policies; nonces |
| [S26](../../studies.md#s26) | Plant-provisioned per-ECU secret in the TPM and the ECU | TPM at the telematics unit (signature check, installation policy) | MAC from the TPM; challenge-response before installing | Session nonces in the TPM; policy counter (specified inconsistently) |
| [S28](../../studies.md#s28) | None specified for devices (per-device update records; TLS stack stated) [review inference] | Edge server (decrypts, enforces key revocation) | SHA-256 and ECDSA before flashing | Group-key revocation at the edge server |
| [S32](../../studies.md#s32) | Tier-local shared keys from the tier managers | Tier managers with an access-control policy | None for updates; tier managers check messages with shared keys at the local tier and signatures at the upper tiers (§III-C) | None |
| [S38](../../studies.md#s38) | Symmetric key in TrustZone; server attested by SGX | SGX enclave checks the permitted ECU list | Decryption in the TEE; unkeyed hash check | Nonces; version-number check at the server |
| [S43](../../studies.md#s43) | Manufacture-time key per vehicle; ECU assumed tamper resistant | The OEM's registry (registration, region blocking) | Hash and session ID against the registry's values (design) | Session IDs |

## Gaps

### Few designs attest what a device runs

*Threat [T9](threats.md#t9), partially mitigated; requirements [A4-R01](requirements.md#a4-r01), [A4-R15](requirements.md#a4-r15), [A4-R16](requirements.md#a4-r16).*

- Only [S25](../../studies.md#s25) binds the evidence of the device to its loaded software and ties it to a signed policy and to the drive state. It does so at boot time only.
- Only [S38](../../studies.md#s38) attests a remote party, the server, before sharing secrets.
- [S26](../../studies.md#s26) binds keys to the hash of the firmware but attests no software. [S16](../../studies.md#s16) compares a hardware and boot-state hash that the device reports itself.
- Every other primary design authenticates a key, not a state.
- The secondary study [S27](../../studies.md#s27) has the TPM attest the firmware of the gateway before the session starts.

Attestation of the device state before and after installation is the main gap of this stage.

### The device often has no anchor of its own for the reference value

*Threat [T15](threats.md#t15), partially mitigated; requirement [A4-R23](requirements.md#a4-r23).*

- [S04](../../studies.md#s04) (which may compare, hedged as "can use"), [S19](../../studies.md#s19) and [S43](../../studies.md#s43) have the device compare against a value fetched from a ledger, registry or backend. No issuer signature is checked against a key that the device holds.
- In [S17](../../studies.md#s17) a ledger node makes the comparison, and the device checks nothing.
- Among the ledger designs, only [S28](../../studies.md#s28) and the secondary studies [S11](../../studies.md#s11), [S12](../../studies.md#s12) and [S24](../../studies.md#s24) have the device verify a signature of the origin over the update. That of [S12](../../studies.md#s12) is a ring signature, which only shows that some member of a group signed.
- [S28](../../studies.md#s28) does not say how the device obtains the verification key.
- The vehicle of [S19](../../studies.md#s19) verifies the signature on a presentation of the OEM's credential, not a signature on the firmware.

### One in-vehicle anchor carries the trust

*Threat [T4](threats.md#t4), partially mitigated; requirement [A4-R23](requirements.md#a4-r23).*

In [S21](../../studies.md#s21) and [S26](../../studies.md#s26), the last check of the target ECU is a symmetric MAC under a key from a gateway or a TPM outside the ECU. The ECU of [S18](../../studies.md#s18) derives the update key from its own key, but that key passes through the gateway at provisioning and rekeying. [S25](../../studies.md#s25) likewise trusts its TPM and its DICE layer, and excludes their compromise. The compromise of the anchor is therefore excluded by assumption rather than mitigated.

### Device keys are often held by others

*Threat [T16](threats.md#t16), partially mitigated; threat [T17](threats.md#t17), mitigated in some designs only; requirements [A4-R22](requirements.md#a4-r22), [A4-R24](requirements.md#a4-r24).*

- Trust concentrates at the authority when keys are generated off the device ([S21](../../studies.md#s21)), derived from a master secret ([S18](../../studies.md#s18)) or assigned by the manufacturer ([S38](../../studies.md#s38), [S43](../../studies.md#s43)), and when a symmetric key is shared ([S13](../../studies.md#s13), [S32](../../studies.md#s32), and the ECUs that receive the same package in [S21](../../studies.md#s21)).
- [S26](../../studies.md#s26) keeps vehicle secrets away from the backend, by trusting the TPM instead.
- The device key of [S16](../../studies.md#s16) never leaves the device and only the public key is registered, but the key is held in software.

### The release authority is trusted, and often the backend too

*Assets [AS04](system-model.md#as04), [AS11](system-model.md#as11); external dependency [ED2](system-model.md#ed2).*

- [S18](../../studies.md#s18), [S21](../../studies.md#s21), [S25](../../studies.md#s25) and [S38](../../studies.md#s38) assume that the release authority or its signing keys are not compromised. [S16](../../studies.md#s16) excludes full compromise of the server's private keys.
- [S18](../../studies.md#s18) and [S25](../../studies.md#s25) also take the backend as secure. [S38](../../studies.md#s38), in contrast, isolates the keys of the server from a hostile operating system, and [S21](../../studies.md#s21) lists the OTA (over-the-air) cloud server as untrusted.
- [S26](../../studies.md#s26) reduces the security-sensitive material of the backend to one signing key, which it proposes to keep offline.
- [S43](../../studies.md#s43) puts its registry in the attacker model but does not protect the device against it.
- [S04](../../studies.md#s04) and [S19](../../studies.md#s19) cite the compromise of a central server or certificate authority only as motivation.
- The initial key distribution of [S18](../../studies.md#s18) relies on the trustworthiness of the official distributor.

### Identity bound to hardware is shallow

*Threat [T2](threats.md#t2), partially mitigated; requirement [A4-R13](requirements.md#a4-r13).*

- [S16](../../studies.md#s16) checks again at authentication, but against a hash that the device reports, and a failed check alone does not block. A valid signature and a fresh counter reach the trust threshold.
- [S21](../../studies.md#s21) checks its fingerprint only at enrollment.
- The PUF reference data of [S17](../../studies.md#s17) sits on IPFS with no stated protection.

No design checks again, at authentication, a hardware property that the verifier measures itself.

### Revocation rarely reaches the device

*Requirements [A4-R10](requirements.md#a4-r10), [A4-R25](requirements.md#a4-r25); no mitigation satisfies [A4-R25](requirements.md#a4-r25).*

- [S16](../../studies.md#s16) (statuses), [S25](../../studies.md#s25) (policy counter), [S28](../../studies.md#s28) (group key, at the edge server) and [S19](../../studies.md#s19) (credential list) revoke something. [S19](../../studies.md#s19) does not say whether the vehicle checks the status of the OEM's credential, and nothing checks the vehicle's own credential.
- [S26](../../studies.md#s26) invalidates superseded policies through a counter in its anchor, [S18](../../studies.md#s18) replaces a leaked ECU key by rekeying, and [S32](../../studies.md#s32) names a removal transaction.
- No primary study describes a check, made by the device or its anchor when it verifies an update, of whether a signing key or credential it relies on has been revoked.

### Nothing says what happens when the authority cannot be reached

*Threat [T12](threats.md#t12), partially mitigated; requirement [A4-R20](requirements.md#a4-r20), satisfied by no mitigation.*

The "failsafe" of [S43](../../studies.md#s43) is about the availability of the ledger, and its waiting and canceled request states (Fig. 5) handle load, not an unreachable authority. [S25](../../studies.md#s25) inhibits driving by default until attestation succeeds, which fails closed inside the vehicle only.

### Requirements that no mitigation satisfies

- **[A4-R03](requirements.md#a4-r03)** (feasible on constrained devices) is supported by performance measurements, not by a mitigation.
- **[A4-R20](requirements.md#a4-r20)** (fail closed) and **[A4-R25](requirements.md#a4-r25)** (revocation checked on the device) are described above.
- **[A4-R27](requirements.md#a4-r27)** (authenticated reports before blocking) has none, because [T19](threats.md#t19) is not mitigated.

### Threats that are not mitigated

- **[T13](threats.md#t13), side channels.** [S26](../../studies.md#s26) claims, without a test, that its TPM mitigates physical side channels. [S25](../../studies.md#s25) assumes that the TPM is tamper resistant, and [S16](../../studies.md#s16) and [S38](../../studies.md#s38) exclude the threat.
- **[T14](threats.md#t14), privacy loss.** No primary study specifies a privacy mechanism.
- **[T19](threats.md#t19), forged alerts and false quarantine.** No primary study offers a mitigation. [S16](../../studies.md#s16) §V names false quarantine caused by drifting hardware as a limitation of its design.

### Assets without a threat

Two assets have no threat in the model. They stay in the list because the designs depend on them.

- **[AS04](system-model.md#as04)**, the keys that issue credentials, policies and key lists. [S19](../../studies.md#s19) cites the compromise of a certificate authority only as motivation, [S25](../../studies.md#s25) and [S26](../../studies.md#s26) trust the policy-signing key, and [S26](../../studies.md#s26) proposes to keep it offline. No primary study analyzes an attack on it.
- **[AS14](system-model.md#as14)**, the time source. [S16](../../studies.md#s16), [S18](../../studies.md#s18) and [S21](../../studies.md#s21) rely on a clock for freshness, and none considers an attack on it.

### Weak cryptographic choices

[S25](../../studies.md#s25) requires state-of-the-art primitives (its own requirement R06). The test groups of [S21](../../studies.md#s21), however, include MD5 and 512-bit RSA and DSA, which are outdated, and the port of [S38](../../studies.md#s38) replaces authenticated encryption with AES-CTR and an unkeyed SHA-256 hash (§5.3).

### STRIDE cells without a threat

The 53 `Gap` cells of the [STRIDE table](threats.md#stride-per-element), grouped by element. No primary study grounds a threat there, with one exception: an impersonated update service ([E1](diagrams.md#e1) and [P1](diagrams.md#p1)), which the studies name and which this model leaves to the stage on the [delivery path](../a3-delivery-path/README.md).

- **Release authority ([E1](diagrams.md#e1)) and issuer keys ([D3](diagrams.md#d3)):** spoofing of the issuer ([E1](diagrams.md#e1)), and tampering with the issuer keys or making them unavailable ([D3](diagrams.md#d3)). No primary study analyzes the compromise of the credential, policy or key-list signing key ([AS04](system-model.md#as04)) as a threat. [S26](../../studies.md#s26) only proposes to keep its signing key offline.
- **Provisioning plant ([E2](diagrams.md#e2)), owner's consent device ([E3](diagrams.md#e3)), ledger or registry node ([E4](diagrams.md#e4)):** repudiation, that is, denying a provisioning action, a consent or an answer.
- **Time source ([E5](diagrams.md#e5)):** spoofing and repudiation. **Time flow ([F17](diagrams.md#f17)):** tampering, disclosure and denial of service. No primary study attacks the clock ([AS14](system-model.md#as14)).
- **Authorization and key service ([P1](diagrams.md#p1)):** spoofing of the service towards the device. [S18](../../studies.md#s18) (§III-B(2)), [S19](../../studies.md#s19) (§5.1) and [S21](../../studies.md#s21) (§III-B(1)) name an impersonated update server. [S16](../../studies.md#s16) claims mutual authentication, yet its device never authenticates the server.
- **Key-release logic ([P1a](diagrams.md#p1a)) and isolated environment of the device ([P4](diagrams.md#p4)):** spoofing, repudiation and denial of service.
- **In-vehicle anchor ([P2](diagrams.md#p2)):** repudiation and denial of service.
- **Drive-state controller ([P5](diagrams.md#p5)):** repudiation, disclosure and denial of service.
- **Data stores:** denial of service on [D1](diagrams.md#d1) to [D5](diagrams.md#d5), disclosure of the log ([D2](diagrams.md#d2)), and tampering with the issuer keys ([D3](diagrams.md#d3)) and with the device key store ([D5](diagrams.md#d5)).
- **Data flows:** disclosure on [F5](diagrams.md#f5), [F6](diagrams.md#f6), [F8](diagrams.md#f8) to [F15](diagrams.md#f15), [F17](diagrams.md#f17) and [F18](diagrams.md#f18), and denial of service on [F1](diagrams.md#f1) to [F6](diagrams.md#f6), [F8](diagrams.md#f8) to [F10](diagrams.md#f10), [F12](diagrams.md#f12) to [F15](diagrams.md#f15) and [F17](diagrams.md#f17). Beyond these, [T2](threats.md#t2), [T5](threats.md#t5) and [T11](threats.md#t11) cover disclosure, and [T6](threats.md#t6), [T12](threats.md#t12) and [T19](threats.md#t19) cover denial of service.

[S25](../../studies.md#s25), [S26](../../studies.md#s26) and [S38](../../studies.md#s38) exclude denial of service. [S25](../../studies.md#s25) and [S26](../../studies.md#s26) also assume that nobody tampers locally with the authorization state held in the vehicle (the counter and the attestation bits).

## Limitations and future work stated by the studies

- **[S16](../../studies.md#s16)** leaves formal revocation to future work and set its drift threshold empirically, for simulated hardware. Its device-side cost estimates are inconsistent: about 28 ms per session in one table, against 100 to 300 ms per operation in §V.
- **[S17](../../studies.md#s17)** leaves its implementation to future work.
- **[S18](../../studies.md#s18)** concedes that remote rekeying cannot fully eliminate attacks, and recommends rekeying offline in a trusted environment. It names post-quantum algorithms as a planned direction. It tested only a small testbed, with deployment on a real vehicle as future work. It built its 71 KB binary on an unoptimized library, while claiming suitability from hundreds of kilobytes.
- **[S19](../../studies.md#s19)** leaves interoperability and sharding to future work, and suggests zero-knowledge proofs for privacy.
- **[S21](../../studies.md#s21)** leaves validation on a real vehicle to future work.
- **[S25](../../studies.md#s25)** attests at boot time only. It leaves three things to future work: explicit attestation of exact versions (an extension it describes), an update key on the side of the ECU, and integration with distribution.
- **[S28](../../studies.md#s28)** defers measurements on its two microcontrollers (STM32 and ESP8266) to future work.
- **[S32](../../studies.md#s32)** leaves its deployment on a Raspberry Pi to future work.
- **[S38](../../studies.md#s38)** names its trusted OEM as a limitation. Distribution to secondary ECUs and a comparison of TrustZone implementations are future work.
- **[S43](../../studies.md#s43)** leaves DDoS, Sybil and brute-force attacks (floods from many sources, many false identities, and exhaustive guessing) to future work.

## Limits of this model

- Several details of the threats and mitigations, in [T15](threats.md#t15) to [T18](threats.md#t18) in particular, are inferences of this review and are labeled as such. They are not published attacks.
- The backend of [S25](../../studies.md#s25) derives the attestation key of each ECU (Fig. 4a), so it needs the device-unique secret or a value derived from it [review inference]. The study does not say which of the two it holds or how it protects it. [T16](threats.md#t16) rests on this reading as far as [S25](../../studies.md#s25) is concerned.
- The secondary studies were used only for the content of this stage.
- The data-flow diagram combines the 13 primary designs into one. No single study contains all of its elements.
- The model is derived from the literature. It was not validated by the owners of a system or against a real one.
