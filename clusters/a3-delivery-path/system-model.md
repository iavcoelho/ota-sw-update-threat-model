# System model

This file describes what the delivery path consists of before any threat is considered (research question RQ2): what it depends on, who may do what, where data enters and leaves, what has to be protected, and where trust changes. The same identifiers appear in the [data-flow diagrams](diagrams.md), which also define the elements (EE, P, DS) and the flows ([F1](diagrams.md#f1) to [F15](diagrams.md#f15)). [Back to the stage overview](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. TLS: Transport Layer Security, the usual protection of internet connections; in mTLS both sides prove their identity. MQTT: a messaging protocol in which a broker passes messages from publishers to subscribers. CID: content identifier, the address of a file in content-addressed storage. CAN, LIN, SPI: wired links inside a vehicle or between chips. HMAC: a code that shows that a message comes from someone who holds a shared key. TPM: Trusted Platform Module, a security chip.

All names are generic. The label [review inference] marks what this review concluded and no study states.

## External dependencies

What the delivery path relies on but does not control.

| ID | Dependency | What the primary studies assume about it | Studies |
| --- | --- | --- | --- |
| <a id="ed1"></a>ED1 | Certificate authority or public-key infrastructure | Keys and certificates are issued correctly, and the receiver validates them. [S24](../../studies.md#s24) requires such an infrastructure (§4). [S41](../../studies.md#s41) never says how certificates are validated or who the authority is. [S42](../../studies.md#s42) has ECUs register public keys with an authority, but the check does not appear in its key exchange (Fig. 1). [S29](../../studies.md#s29) verifies the vendor against stored registration data. | [S24](../../studies.md#s24), [S29](../../studies.md#s29), [S41](../../studies.md#s41), [S42](../../studies.md#s42) |
| <a id="ed2"></a>ED2 | Key authority (trusted third party, attribute authority, or root key of the manufacturer) | Acts as "a faithful body" ([S24](../../studies.md#s24) §4) and issues partial or payload keys only to entitled parties. In S24, the update center, not the third party, computes the re-encryption key (§5.1). In [S36](../../studies.md#s36), the manufacturer holds the attribute master key. Compromise or misbehavior of the authority is not modeled. | [S24](../../studies.md#s24), [S33](../../studies.md#s33), [S36](../../studies.md#s36) |
| <a id="ed3"></a>ED3 | Public ledger network | A non-malicious majority of nodes keeps the record unchanged and available ([S36](../../studies.md#s36) §IV.A). | [S24](../../studies.md#s24), [S36](../../studies.md#s36) |
| <a id="ed4"></a>ED4 | Content-addressed storage or file server | Storage is "assumed to be secure from attackers" ([S36](../../studies.md#s36) §IV.A) and serves the image that the origin uploaded. The file server of [S34](../../studies.md#s34) sees plaintext and is not treated as an adversary. | [S24](../../studies.md#s24), [S29](../../studies.md#s29), [S34](../../studies.md#s34), [S36](../../studies.md#s36) |
| <a id="ed5"></a>ED5 | Message broker | Honest but curious ([S41](../../studies.md#s41)), trusted through transport security ([S34](../../studies.md#s34)), or hosted on the trusted gateway itself ([S29](../../studies.md#s29) §III). The stated model of S41 is honest but curious (§I). | [S29](../../studies.md#s29), [S34](../../studies.md#s34), [S41](../../studies.md#s41) |
| <a id="ed6"></a>ED6 | Server-side infrastructure of the release side | "Server-side security is impenetrable" ([S34](../../studies.md#s34) §1.3). The manufacturer's server holds the root key and the eligibility list ([S33](../../studies.md#s33)). | [S33](../../studies.md#s33), [S34](../../studies.md#s34) |
| <a id="ed7"></a>ED7 | Private or local link that is assumed secure | Traffic between the owner relay and the devices travels over a "private and secure network" ([S36](../../studies.md#s36) §IV.A). [S34](../../studies.md#s34) checks an undefined "secure network connection" before uploading to the microcontroller (Alg. 3). [S24](../../studies.md#s24) assumes a "secure channel" for the encrypted update (§5) and a "confidential communication channel" for issuing keys (§5). | [S24](../../studies.md#s24), [S34](../../studies.md#s34), [S36](../../studies.md#s36) |
| <a id="ed8"></a>ED8 | Secure storage on the device or relay (hardware security module) | Holds the reference root hash and the topic credentials ([S34](../../studies.md#s34) §4.1, §4.2). Device attributes are set in hardware and "unforgeable" ([S36](../../studies.md#s36) §VI.E.2). | [S34](../../studies.md#s34), [S36](../../studies.md#s36) |
| <a id="ed9"></a>ED9 | In-vehicle bus | Frames "do not carry sender identity information", and an attacking node can attach to the bus ([S42](../../studies.md#s42) §I). | [S01](../../studies.md#s01), [S42](../../studies.md#s42) |

## Trust levels

Who takes part, and what each party may do.

| ID | Name | What this party may do | Studies |
| --- | --- | --- | --- |
| <a id="tl1"></a>TL1 | Release authority | Produces and encrypts or signs the update, announces it, uploads it and receives status reports. Its compromise belongs to the release stage. | all primary except [S42](../../studies.md#s42) |
| <a id="tl2"></a>TL2 | Key authority | Issues partial or payload keys; in some designs it can derive or forge what relays cannot. | [S24](../../studies.md#s24), [S33](../../studies.md#s33), [S36](../../studies.md#s36) |
| <a id="tl3"></a>TL3 | Trusted relay | Edge gateway, owner relay or update center that the end device relies on to decrypt, verify, re-key or distribute keys. It sees plaintext or keys. | [S24](../../studies.md#s24), [S29](../../studies.md#s29), [S34](../../studies.md#s34), [S36](../../studies.md#s36), [S42](../../studies.md#s42) |
| <a id="tl4"></a>TL4 | Untrusted or honest-but-curious relay | Broker, proxy, storage, cloud or ledger operator, or an interface unit that only forwards ciphertext ([S01](../../studies.md#s01)). It handles ciphertext and metadata and is trusted at most for availability. The file server of [S34](../../studies.md#s34) is the exception, because it holds plaintext. | [S01](../../studies.md#s01), [S24](../../studies.md#s24), [S29](../../studies.md#s29), [S33](../../studies.md#s33), [S34](../../studies.md#s34), [S36](../../studies.md#s36), [S41](../../studies.md#s41) |
| <a id="tl5"></a>TL5 | Unauthenticated network party | Any party able to observe, replay, alter or inject traffic on the wide-area path. | all primary except [S42](../../studies.md#s42) |
| <a id="tl6"></a>TL6 | Bus node or local peer | Any node on the in-vehicle bus or on a device-local link, including a compromised one. | [S01](../../studies.md#s01), [S29](../../studies.md#s29), [S42](../../studies.md#s42) |
| <a id="tl7"></a>TL7 | End device | The final consuming node (target ECU or IoT device): receives, verifies where it can, installs, and holds keys and freshness state. | all primary |
| <a id="tl8"></a>TL8 | Device owner or entitled recipient | A party that may obtain the payload or its key after an eligibility or payment check. | [S33](../../studies.md#s33), [S36](../../studies.md#s36) |

## Entry points

Where data or requests enter.

| ID | Name | Description | Trust levels that may use it |
| --- | --- | --- | --- |
| <a id="ep1"></a>EP1 | Update-notification topic | Channel on the message broker that carries update notifications. | [TL1](#tl1), [TL3](#tl3), [TL4](#tl4), [TL7](#tl7) |
| <a id="ep1-1"></a>EP1.1 | Publish to the topic | Announce an update ([F2](diagrams.md#f2)). Authenticated by topic credentials in [S34](../../studies.md#s34) (§4.2). | [TL1](#tl1); [TL3](#tl3) where the gateway publishes ([S29](../../studies.md#s29) §III); [TL7](#tl7) for the device's own requests ([S41](../../studies.md#s41) §III-B) |
| <a id="ep1-2"></a>EP1.2 | Subscribe to the topic | Receive notifications ([F4](diagrams.md#f4)). | [TL3](#tl3), [TL7](#tl7) |
| <a id="ep2"></a>EP2 | Package store interface | Upload ([F1](diagrams.md#f1)) and download ([F5](diagrams.md#f5)) of the package. In [S34](../../studies.md#s34), both are restricted to a list of allowed parties (§4). | [TL1](#tl1), [TL3](#tl3), [TL4](#tl4), [TL7](#tl7) |
| <a id="ep3"></a>EP3 | Ledger interface | Post signed update records ([F3](diagrams.md#f3)), read announcements and wrapped keys ([F8](diagrams.md#f8)), post installation confirmations ([F14](diagrams.md#f14)). Public to ledger readers. | [TL1](#tl1), [TL3](#tl3), [TL7](#tl7), [TL8](#tl8) |
| <a id="ep4"></a>EP4 | Edge external interface | Connection from the wide-area network into the vehicle or site gateway, over a tunnel or transport security. | [TL1](#tl1), [TL3](#tl3), [TL4](#tl4), [TL5](#tl5) |
| <a id="ep5"></a>EP5 | Bus or local-link port | Port on the in-vehicle bus or device-local link ([F10](diagrams.md#f10), [F11](diagrams.md#f11)). | [TL3](#tl3), [TL6](#tl6), [TL7](#tl7) |
| <a id="ep6"></a>EP6 | Key-establishment interface | Key issuance, certificate exchange and key distribution ([F6](diagrams.md#f6), [F9](diagrams.md#f9), [F11](diagrams.md#f11)). | [TL1](#tl1), [TL2](#tl2), [TL3](#tl3), [TL4](#tl4), [TL6](#tl6), [TL7](#tl7) |
| <a id="ep7"></a>EP7 | Key-release request interface | Eligibility token or payment request that unlocks the payload key ([F15](diagrams.md#f15)). | [TL1](#tl1), [TL2](#tl2), [TL3](#tl3), [TL4](#tl4), [TL7](#tl7), [TL8](#tl8) |

## Exit points

Where data leaves.

| ID | Name | Data that leaves | Trust levels that receive it |
| --- | --- | --- | --- |
| <a id="xp1"></a>XP1 | Relay plaintext output | Decrypted image and reference hash that leave a relay that decrypts or verifies ([F10](diagrams.md#f10)). | [TL3](#tl3), [TL6](#tl6), [TL7](#tl7) |
| <a id="xp2"></a>XP2 | Broker-visible metadata | Version, board, hash, location and topic names seen by the relay. | [TL4](#tl4); [TL5](#tl5) where the topic is unauthenticated |
| <a id="xp3"></a>XP3 | Status and verification-failure reports | Update status and error reports sent towards the release side ([F12](diagrams.md#f12)). | [TL1](#tl1), [TL3](#tl3), [TL4](#tl4) |
| <a id="xp4"></a>XP4 | Ledger records | Announcements, wrapped keys and installation confirmations on the public ledger ([F3](diagrams.md#f3), [F8](diagrams.md#f8), [F14](diagrams.md#f14)). | [TL1](#tl1) to [TL5](#tl5), [TL8](#tl8) (any ledger reader) |
| <a id="xp5"></a>XP5 | Bus broadcast | Update data and key messages broadcast on the bus ([F10](diagrams.md#f10), [F11](diagrams.md#f11)). | every node on the bus ([TL6](#tl6)) |

## Assets

What has to be protected. Every asset is the target of at least one [threat](threats.md).

| ID | Asset | Security objective | Why it matters | Trust levels with access |
| --- | --- | --- | --- | --- |
| <a id="as01"></a>AS01 | Firmware or update image (payload) on the path | Confidentiality; integrity; authenticity; freshness | Tampering installs malicious code; disclosure enables reverse engineering. Plaintext sits at many relays: the gateway in [S29](../../studies.md#s29), the update center in [S24](../../studies.md#s24), the file server and gateway in [S34](../../studies.md#s34) (transport security only), and the bus where firmware is not encrypted. | [TL1](#tl1), [TL3](#tl3), [TL4](#tl4) (ciphertext), [TL6](#tl6), [TL7](#tl7), [TL8](#tl8) |
| <a id="as02"></a>AS02 | Update metadata and control messages (version, hash, hash-tree root, URL, CID, timestamp, notifications, "up-to-date" replies) | Integrity; authenticity; freshness | Forged or replayed metadata redirects downloads, masks a bad image or keeps a device on old software. [S34](../../studies.md#s34) sends its root hash in an unsigned MQTT message. [S24](../../studies.md#s24) notes that providers see which updates each vehicle requests. | [TL1](#tl1), [TL3](#tl3), [TL4](#tl4), [TL5](#tl5) (public ledger), [TL7](#tl7), [TL8](#tl8) |
| <a id="as03"></a>AS03 | Session, distribution, end-to-end, group and re-encryption keys | Confidentiality; integrity; freshness | Disclosure lets an attacker decrypt traffic or forge authentication tags. | [TL1](#tl1), [TL2](#tl2), [TL3](#tl3), [TL6](#tl6) (group key), [TL7](#tl7) |
| <a id="as04"></a>AS04 | Trust anchors and certificates (roots of certificate authorities, device and publisher certificates) | Integrity; authenticity | A substituted anchor lets a rogue server, broker or ECU be accepted. [S41](../../studies.md#s41) never says how certificates are validated or who the authority is. | [TL1](#tl1), [TL2](#tl2), [TL7](#tl7) |
| <a id="as05"></a>AS05 | Key-update state (key segments, and the state that determines their next order) | Confidentiality; integrity; synchronization | Loss of synchronization breaks decryption; exposure reveals the next order of the key. | [TL3](#tl3), [TL6](#tl6), [TL7](#tl7) |
| <a id="as06"></a>AS06 | Freshness state (sequence numbers, session identifiers, timestamps, nonces) | Integrity; availability | Corrupted state permits replay or rejects legitimate updates. | [TL3](#tl3), [TL7](#tl7) |
| <a id="as07"></a>AS07 | Communication channels (internet and wireless links, broker topics, in-vehicle buses such as CAN, LIN and SPI, device-local links) | Confidentiality; integrity; availability | Open to eavesdropping, injection, jamming and flooding. | [TL4](#tl4), [TL5](#tl5), [TL6](#tl6) |
| <a id="as08"></a>AS08 | Relays trusted for availability only (message brokers, proxies, storage) | Availability; integrity; confidentiality | A compromised or overloaded relay halts updates, leaks what it carries or forwards altered messages. The end device should not rely on it for confidentiality or verification. | [TL1](#tl1), [TL2](#tl2), [TL4](#tl4) |
| <a id="as09"></a>AS09 | Credentials that authorize access to delivery channels (for example, broker topic credentials) | Confidentiality; availability | Stolen credentials give rogue access to update topics. | [TL1](#tl1), [TL3](#tl3), [TL7](#tl7) |
| <a id="as10"></a>AS10 | Relays trusted with plaintext, keys or verification (central gateway, owner relay, update center) | Integrity; confidentiality; availability | A relay that decrypts, verifies or re-keys on behalf of the end device becomes part of what the device has to trust. The gateway in [S29](../../studies.md#s29) decrypts and most plausibly supplies the hash that the device checks; the update center in [S24](../../studies.md#s24) sees plaintext. | [TL3](#tl3) |

## Trust boundaries

Lines across which the level of trust changes. Every flow that crosses one needs protection of its own.

| ID | Boundary | Inside | Outside | What crosses it | Primary studies that place it |
| --- | --- | --- | --- | --- | --- |
| <a id="tb1"></a>TB1 | Between the release side and the wide-area network | [EE1](diagrams.md#ee1), [EE2](diagrams.md#ee2) ([TL1](#tl1), [TL2](#tl2)) | [TL4](#tl4) relays, [TL5](#tl5) network parties | [F1](diagrams.md#f1), [F2](diagrams.md#f2), [F3](diagrams.md#f3), [F6](diagrams.md#f6), [F9](diagrams.md#f9), [F12](diagrams.md#f12), [F15](diagrams.md#f15); [EP1.1](#ep1-1), [EP2](#ep2), [EP3](#ep3), [EP6](#ep6), [EP7](#ep7) | all primary except [S42](../../studies.md#s42) |
| <a id="tb2"></a>TB2 | Around the third-party infrastructure | [P1](diagrams.md#p1), [P2](diagrams.md#p2), [DS1](diagrams.md#ds1), [DS2](diagrams.md#ds2) ([TL4](#tl4)) | release side and edge | [F1](diagrams.md#f1) to [F9](diagrams.md#f9), [F14](diagrams.md#f14); [EP1](#ep1), [EP2](#ep2), [EP3](#ep3); [XP2](#xp2), [XP4](#xp4) | [S24](../../studies.md#s24), [S29](../../studies.md#s29), [S34](../../studies.md#s34), [S36](../../studies.md#s36), [S41](../../studies.md#s41) |
| <a id="tb3"></a>TB3 | At the edge of the vehicle or site | [P3](diagrams.md#p3) ([TL3](#tl3)) and what sits behind it | wide-area network, [TL4](#tl4), [TL5](#tl5) | [F4](diagrams.md#f4), [F5](diagrams.md#f5), [F7](diagrams.md#f7), [F8](diagrams.md#f8), [F9](diagrams.md#f9), [F12](diagrams.md#f12), [F14](diagrams.md#f14), [F15](diagrams.md#f15); [EP4](#ep4), [EP7](#ep7); [XP3](#xp3) | [S01](../../studies.md#s01), [S29](../../studies.md#s29), [S34](../../studies.md#s34), [S36](../../studies.md#s36) |
| <a id="tb4"></a>TB4 | At the in-vehicle bus or device-local link | [P4](diagrams.md#p4) ([TL7](#tl7)) | [P3](diagrams.md#p3) and other bus nodes ([TL6](#tl6)) | [F10](diagrams.md#f10), [F11](diagrams.md#f11), [F12](diagrams.md#f12), [F14](diagrams.md#f14), and [F4](diagrams.md#f4), [F7](diagrams.md#f7) and [F9](diagrams.md#f9) where they reach the end device directly; [EP5](#ep5), [EP6](#ep6); [XP1](#xp1), [XP5](#xp5) | [S01](../../studies.md#s01), [S29](../../studies.md#s29), [S34](../../studies.md#s34), [S42](../../studies.md#s42) |

## Trust patterns

Three patterns recur across the 18 studies of the stage. A study can sit in more than one, because the pattern can change from hop to hop.

**1. Transport security on each hop only.** TLS, or nothing, protects each hop and ends at every intermediary, which sees plaintext.

- [S34](../../studies.md#s34): TLS to the broker for the metadata, and to the HTTPS file server for the firmware.
- [S39](../../studies.md#s39) (secondary): a single HTTPS hop.
- [S22](../../studies.md#s22) (secondary): no channel protection described.

**2. End-to-end protection through untrusted relays.** The payload is protected between the origin and the end device, so relays are not trusted for confidentiality, integrity or both.

- [S41](../../studies.md#s41): end-to-end channel against a curious broker.
- [S01](../../studies.md#s01): encrypted at the manufacturer, decrypted in the ECU.
- [S24](../../studies.md#s24) on the proxy hop: re-encryption through a proxy whose trust is not modeled.
- [S33](../../studies.md#s33) by its claim only: the package is encrypted at the origin, but its key passes through the cloud.
- [S36](../../studies.md#s36) on the storage hop: encrypted binary on content-addressed storage, with the key released through the ledger.
- Secondary studies:
  - [S40](../../studies.md#s40): package encrypted to the key of the vehicle; the gateway only routes, for speed.
  - [S10](../../studies.md#s10): signed manifest; the trust in the edge node is not stated.
  - [S26](../../studies.md#s26): TPM inside an untrusted telematics unit.
  - [S07](../../studies.md#s07): signature checked at the destination, no encryption.
  - [S27](../../studies.md#s27): mTLS ends at the gateway ECU, but the signature of the manifest is checked further in.

**3. A trusted relay that verifies or re-keys for the end device.** A relay performs the authenticity check or holds the keys, so the end device has to trust it.

- [S29](../../studies.md#s29): the gateway decrypts, checks the manifest and gives the device its reference hash.
- [S42](../../studies.md#s42): the gateway ECU distributes one group key.
- [S36](../../studies.md#s36) on the owner-relay hop: the owner checks hash and version, outside the device.
- [S24](../../studies.md#s24) on the update-center hop: the update center decrypts and sees plaintext.
- [S34](../../studies.md#s34): the gateway checks an unsigned root.
- Secondary studies:
  - [S18](../../studies.md#s18): the gateway verifies the signatures, and the ECU checks only an HMAC.
  - [S21](../../studies.md#s21): the gateway issues the key of each package.

[S24](../../studies.md#s24) and [S36](../../studies.md#s36) therefore sit in patterns 2 and 3, hop by hop, and [S34](../../studies.md#s34) sits in patterns 1 and 3. In S24, the update center is a trusted relay and the proxy is semi-trusted or not modeled. In S36, the storage is untrusted in this reading and the owner relay is trusted.

Several designs in patterns 2 and 3 move trust to a key authority rather than removing it. The update server of [S18](../../studies.md#s18), which can derive every ECU key from a master key, and the gateway of [S21](../../studies.md#s21) can decrypt or forge what the relays cannot. The trusted third party in [S24](../../studies.md#s24) can forge signatures from the partial keys that it issues [review inference].
