# Gaps

This file compares how the 18 studies protect the update on its way to the device, and what they leave open (research question RQ5). [Back to the stage overview](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. CAN, LIN, SPI: wired links inside a vehicle or between chips; CAN-FD is a faster version of CAN. MQTT: a messaging protocol in which a broker passes messages from publishers to subscribers. TLS: Transport Layer Security, the usual protection of internet connections; in mTLS both sides prove their identity. MAC and HMAC: codes that show that a message comes from someone who holds a shared key. CRC: cyclic redundancy check, a test for accidental errors in data. TPM: Trusted Platform Module, a security chip; its NV counter is a protected value that can only grow. AVISPA and ProVerif: tools that search a formal model of a protocol for attacks. MITM: man in the middle, an attacker placed between two parties. DoS: denial of service.

"No primary study" means none of the eight primary studies [S01](../../studies.md#s01), [S24](../../studies.md#s24), [S29](../../studies.md#s29), [S33](../../studies.md#s33), [S34](../../studies.md#s34), [S36](../../studies.md#s36), [S41](../../studies.md#s41) and [S42](../../studies.md#s42). "No study" means none of the 18 studies of the stage. The label [review inference] marks what this review concluded and no study states.

## Where plaintext lives and where the final check runs

The primary studies come first, then the secondary studies. The same data for the primary studies, hop by hop, is in the [exposure map](diagrams.md#exposure-map).

### Primary studies

| Study | Delivery path | Who sees plaintext | Final authenticity check | Freshness and rollback |
| --- | --- | --- | --- | --- |
| [S41](../../studies.md#s41) | Publisher → MQTT broker → device | Publisher and device only | Device decrypts and "verifies" a signature | Session nonces; versions exchanged, no downgrade rule |
| [S24](../../studies.md#s24) | Manufacturer → update center → content-addressed storage → proxy → vehicle | Update center | Vehicle checks the signcryption | None in the protocol |
| [S36](../../studies.md#s36) | Manufacturer → public ledger and content-addressed storage → owner relay → device | Device; also the owner relay under the description of §VI.D.4 | Smart contract checks the signature; owner relay checks the hash; Proof 3 says that the device verifies the signature, which the message flow does not show | Owner relay compares versions |
| [S01](../../studies.md#s01) | Manufacturer → cloud → interface unit → CAN, LIN or SPI → ECU | Manufacturer and ECU | Unspecified integrity check at the ECU; the interface unit adds a checksum | None |
| [S34](../../studies.md#s34) | Server → MQTT broker and HTTPS server → vehicle gateway → microcontroller | File server and gateway (the broker carries metadata only) | Gateway compares hashes from an unsigned MQTT message; the source of the root is ambiguous | Equality of the root only |
| [S29](../../studies.md#s29) | Vendor → content-addressed storage → gateway → wireless module → microcontroller | Gateway and devices (the paper contradicts itself on who decrypts) | Gateway (manifest, hash); the device checks a hash of unstated source | Version and expiry check at the gateway |
| [S42](../../studies.md#s42) | Gateway ECU → CAN → ECUs | Every ECU that holds the group key | None for the firmware; a sequence byte for the frames | Frame sequence numbers |
| [S33](../../studies.md#s33) | Manufacturer's server → cloud → vehicle | Manufacturer and vehicle; the cloud can obtain the package key (Alg. 3 only base64-decodes it), so confidentiality against it is not shown | None | Timestamp attached, never checked |

### Secondary studies

| Study | Delivery path | Who sees plaintext | Final authenticity check | Freshness and rollback |
| --- | --- | --- | --- | --- |
| [S18](../../studies.md#s18) | Server → MQTT over TLS → central gateway → CAN → ECU | Central gateway and CAN (payload not encrypted) | Central gateway verifies the signatures; the ECU checks an HMAC | Timestamped session identifier |
| [S21](../../studies.md#s21) | Cloud → telematics unit → gateway → CAN-FD → ECU | The gateway can derive the key | ECU checks an HMAC under the key issued by the gateway | Timestamp; version at the gateway |
| [S26](../../studies.md#s26) | Supplier → backend → telematics unit (TPM) → Ethernet → ECU | Telematics unit and bus (no encryption) | TPM checks the signature; the ECU checks an HMAC | TPM NV counter |
| [S40](../../studies.md#s40) | Server → telematics unit or gateway → ECU; also server → infotainment unit over HTTPS | Vehicle terminal only | Vehicle terminal checks the signature | None |
| [S02](../../studies.md#s02) | Server → low-power wide-area radio → vehicle; image fetched from content-addressed storage [review reading of §4.2.2 and §5] | Not stated | Hash on the ledger as the reference; no check on the device described | None |
| [S39](../../studies.md#s39) | Server → HTTPS → microcontroller device | Server and device (single hop) | Integrity check on the device that "may include" a checksum, hash or signature; root certificate loaded to authenticate the server | Claimed version check, no data |
| [S10](../../studies.md#s10) | Release pipeline → server → (edge node) → microcontroller device | Server and edge node (signed, not encrypted) | Device checks the signature | Version check on the device that only moves forward |
| [S07](../../studies.md#s07) | Server → MQTT or HTTP → root node → wireless mesh → application node | All nodes (no encryption) | Application node checks the signature | MD5 comparison on wake-up (reply unauthenticated); version comparison on the server side |
| [S27](../../studies.md#s27) | Manufacturer's backend → mTLS → gateway ECU → in-vehicle update manager → ECU | Gateway (TLS ends there) | In-vehicle update manager checks the signature of the manifest (location unstated) | Expiry date and a counter that only grows |
| [S22](../../studies.md#s22) | Manufacturer's server → roadside unit, Wi-Fi or cellular → vehicle; query to a ledger | Everyone on the path (no encryption) | Vehicle compares the hash with the ledger that the manufacturer runs | None (no rollback protection) |

## Gaps

### <a id="gap-relay"></a>In three of the eight primary designs, the deciding check runs on a relay

In [S29](../../studies.md#s29), [S34](../../studies.md#s34) and [S36](../../studies.md#s36), a gateway or owner relay checks the image, and the reference hash of the S29 device most plausibly comes from that relay ([T1](threats.md#t1), [T12](threats.md#t12)). Proof 3 of S36 says that the device verifies the signature, but its message flow gives this check to the smart contract and the owner relay (§VI.C.2, §VI.E.1 to 2).

The other five primary designs differ:

- [S24](../../studies.md#s24) and [S41](../../studies.md#s41) check on the device;
- [S01](../../studies.md#s01) does not specify its check;
- [S33](../../studies.md#s33) and [S42](../../studies.md#s42) have none for the image.

Among the secondary studies, the ECU of [S18](../../studies.md#s18) and [S21](../../studies.md#s21) checks only an HMAC, under a key that the server or gateway can derive, and the ECU of [S26](../../studies.md#s26) does so under keys derived by a TPM in the telematics unit. An origin signature is verified on the device in [S10](../../studies.md#s10) and [S40](../../studies.md#s40). [S07](../../studies.md#s07) and [S27](../../studies.md#s27) also place the check on the device.

### <a id="gap-authority"></a>End-to-end confidentiality moves trust to a key authority

The master-key server of [S18](../../studies.md#s18), the gateway of [S21](../../studies.md#s21) and the attribute master key of [S36](../../studies.md#s36) can decrypt or forge what the relays cannot, and the trusted third party of [S24](../../studies.md#s24) could plausibly forge. No study puts the key authority in its threat model, or analyzes what happens if it keeps copies of keys or forges with them. S36 treats its manufacturer as malicious only for non-delivery and false records.

### <a id="gap-active"></a>Active intermediaries are excluded

- The broker of [S41](../../studies.md#s41) is honest but curious.
- [S24](../../studies.md#s24) states no trust model for its proxy.
- [S34](../../studies.md#s34) assumes the server to be secure and trusts the broker through TLS.
- [S22](../../studies.md#s22) assumes the manufacturer's server and ledger to be secure, and [S10](../../studies.md#s10) and [S18](../../studies.md#s18) trust their update servers.

Substitution by a relay is only argued. No primary study tests a relay that substitutes, drops or delays messages ([T12](threats.md#t12)), which leaves freeze and withholding open ([T15](threats.md#t15)).

### <a id="gap-delivery"></a>Delivery attacks known from update frameworks are mostly unaddressed

- **Slow retrieval, endless data and partial bundles.** Uptane, a security framework for vehicle updates, names these attacks. No study of the stage mitigates them. Slow delivery appears only as a performance result in secondary studies ([S02](../../studies.md#s02), [S07](../../studies.md#s07)). No primary study treats it as a threat, so it is not a threat of this model.
- **Freeze** ([T15](threats.md#t15)). Only [S36](../../studies.md#s36) argues against it: by its Theorem 1, notifications on a ledger cannot be suppressed. Polling by the vehicle ([S34](../../studies.md#s34) §4.3.1, [S41](../../studies.md#s41) §III-B) and expiry checks ([S29](../../studies.md#s29) §II-J, supported by [S27](../../studies.md#s27)) could limit a freeze, but no study presents them that way.
- **Denial of service** ([T13](threats.md#t13)). The failover design of [S27](../../studies.md#s27) is the only explicit countermeasure, and S27 is a secondary study.
- **Downgrade** ([T9](threats.md#t9)). The primary studies check the version only at a relay ([S29](../../studies.md#s29) gateway, [S36](../../studies.md#s36) owner relay).

### <a id="gap-bus"></a>The in-vehicle bus is barely secured

[S42](../../studies.md#s42) is the only primary study that designs a protocol for the bus. It encrypts without a MAC and uses one key for every ECU, and its key-distribution message carries only a sender identifier that any node could write ([T4](threats.md#t4), [T14](threats.md#t14)) [review inference]. Its reordering of the key adds no fresh key material, so the recovery of the key from accumulated ciphertext ([T5](threats.md#t5)) is not mitigated.

[S01](../../studies.md#s01) only carries the encrypted file across the bus, with a checksum from the interface unit and an unspecified integrity check at the ECU (§III). [S18](../../studies.md#s18) and [S26](../../studies.md#s26) (secondary) add an HMAC per ECU, but send the firmware in plaintext.

### <a id="gap-requirements"></a>Requirements that no study meets in full

- **Logging and alerts ([A3-R10](requirements.md#a3-r10)).** [S29](../../studies.md#s29) reports errors to the vendor and [S34](../../studies.md#s34) proposes to feed verification logs to an intrusion detection system, but no mitigation of this model is credited with the requirement.
- **Replay state across resets ([A3-R11](requirements.md#a3-r11)).** No primary study keeps it.
- **Independent reference value ([A3-R12](requirements.md#a3-r12)).** It is authenticated independently of the relay only where the device checks an origin signature: in [S24](../../studies.md#s24) and [S41](../../studies.md#s41).
- **Keys per recipient ([A3-R14](requirements.md#a3-r14)).** They appear in [S24](../../studies.md#s24) and [S41](../../studies.md#s41), while [S42](../../studies.md#s42) and [S01](../../studies.md#s01) share one key among many holders. No mitigation is credited with this requirement, because neither study presents the keys per recipient as an answer to shared keys.
- **Renewal of keys ([A3-R06](requirements.md#a3-r06)).** [S24](../../studies.md#s24), [S36](../../studies.md#s36) and [S01](../../studies.md#s01) renew the payload key with every update [review inference], but no mitigation of this model is credited with it. The key derivation that [S41](../../studies.md#s41) describes is static.
- **Metadata ([A3-R18](requirements.md#a3-r18)).** No study offers a countermeasure (see [T18](threats.md#t18) [below](#gap-stride)).
- **Revocation.** [S33](../../studies.md#s33) states the revocation of attributes and keys as an aim, without designing it.

### <a id="gap-clock"></a>Assumptions about clocks and counters are unstated

[S18](../../studies.md#s18) and [S21](../../studies.md#s21) rely on timestamps without discussing how clocks are synchronized. The 6-bit and 8-bit counters of [S42](../../studies.md#s42) wrap without analysis. No study keeps session-level replay state across resets, although [S10](../../studies.md#s10), [S26](../../studies.md#s26) and [S27](../../studies.md#s27) keep the version state ([A3-R11](requirements.md#a3-r11)).

### <a id="gap-key-path"></a>The key path of the eligibility-checked design is open

In [S33](../../studies.md#s33), the package key passes through the cloud and is only base64-decoded at the vehicle (Alg. 2 step 4.ii, Alg. 3 step 1, §IV). The payload is therefore not confidential against the relay in this design ([T2](threats.md#t2), [T17](threats.md#t17)).

### <a id="gap-stride"></a>Unmitigated threats and uncovered STRIDE cells

The [STRIDE table](threats.md#stride-per-element) has nine cells in which a category applies but no primary study grounds a threat. They are listed here with the four threats that no primary study mitigates.

- **Keys and key state ([AS03](system-model.md#as03), [AS05](system-model.md#as05)).** [T5](threats.md#t5) (a key exposed through long use) and [T14](threats.md#t14) (a shared key compromised through one device) have no effective countermeasure in any primary study. For the key and freshness state stored on the device, no primary study analyzes tampering or denial of service at the store ([DS3](diagrams.md#ds3): 2 cells), or tampering, disclosure or denial of service when it is read and updated ([F13](diagrams.md#f13): 3 cells).
- **Channels and relays ([AS07](system-model.md#as07), [AS08](system-model.md#as08)).** [T13](threats.md#t13) (resource exhaustion) has no countermeasure aimed at it in any primary study; [S36](../../studies.md#s36) and [S29](../../studies.md#s29) claim resilience from distributed storage without analyzing flooding. Repudiation by relays ([P1](diagrams.md#p1), [P2](diagrams.md#p2), [P3](diagrams.md#p3): 3 cells) and by the key authority ([EE2](diagrams.md#ee2): 1 cell), such as denying having forwarded a package or issued a key, is not analyzed beyond the ledger records of S36 ([T19](threats.md#t19)).
- **Metadata ([AS02](system-model.md#as02)).** [T18](threats.md#t18) (disclosure of metadata and device identity to intermediaries) has no countermeasure that is shown to work. [S41](../../studies.md#s41) says that its end-to-end key encrypts the messages (§III-A), but its flows show encryption only for the firmware chunks (§III-B).

## Limitations and future work stated by the studies

- [S36](../../studies.md#s36) claims that an attribute with the serial number avoids softlifting, in which a paid device shares the update (§VII.D). It still lists softlifting by a malicious owner as future work (§IX). This bears on [T17](threats.md#t17).
- [S34](../../studies.md#s34) leaves server redundancy, countermeasures against distributed DoS and the detection of a stationary vehicle to future work (§7).
- [S33](../../studies.md#s33) lists privacy protection in vehicle networks as future scope (§VI), and states the revocation of attributes and keys as an aim without designing it. This bears on [T18](threats.md#t18).

## What this means for a design

A compromised intermediary on the delivery path can substitute or withhold an update without breaking any cryptography, whenever the device trusts a relay for its reference value or for its freshness. This is an argument for checking origin and freshness on the device, or in a hardware trust anchor, as [S26](../../studies.md#s26) does with a TPM.

## Limits of this model

- The model describes a class of architectures found in the literature, not one application. The attacker models of the primary studies take the place of use and abuse cases.
- Several statements are inferences of this review and not of the studies: the unauthenticated key message in [S42](../../studies.md#s42) ([T4](threats.md#t4)), the exposure of a shared key ([T14](threats.md#t14)), the source of the hash on the [S29](../../studies.md#s29) device, the forging by the trusted third party in [S24](../../studies.md#s24), the binding of identifiers in [S33](../../studies.md#s33), and the mismatch between radio and storage in [S02](../../studies.md#s02).
- The data-flow diagram does not draw the update center of [S24](../../studies.md#s24), which decrypts the update and computes the re-encryption key.
- Content on ledgers and key authorities is described here only as far as it concerns the delivery path.
