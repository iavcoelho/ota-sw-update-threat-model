# Requirements

This file lists the 18 security requirements of the delivery path (research question RQ1), each with the study sections that it was derived from, the counter-examples, and the mitigations that meet it. [Back to the stage overview](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. TLS: Transport Layer Security, the usual protection of internet connections; in mTLS both sides prove their identity. MAC and HMAC: codes that show that a message comes from someone who holds a shared key. CRC: cyclic redundancy check, a test for accidental errors in data. MQTT: a messaging protocol in which a broker passes messages from publishers to subscribers. TPM: Trusted Platform Module, a security chip. ECDH: a method by which two parties agree on a key. "Relay" means any party between the release side and the end device: a broker, a proxy, storage or a gateway.

## How to read the list

The words MUST and SHOULD mark what is mandatory and what is recommended. Fourteen requirements use MUST only, two use SHOULD only ([A3-R10](#a3-r10), [A3-R18](#a3-r18)) and two use both ([A3-R04](#a3-r04), [A3-R14](#a3-r14)). A requirement states what must hold, not how to reach it.

The requirements are derived from the eight primary studies. Secondary studies appear only after the words "supported by". A **counter-example** is a study whose design does not satisfy the requirement and so shows why it is needed. The label [review inference] marks what this review concluded and no study states.

**Met by** names the mitigations of [mitigations.md](mitigations.md) that satisfy the requirement. "None" means that no mitigation of a primary study does.

## Requirement list

| ID | Short name | Requirement | Met by |
| --- | --- | --- | --- |
| <a id="a3-r01"></a>A3-R01 | Confidential on untrusted links | Update payloads MUST remain confidential on every untrusted link. | [M2](mitigations.md#m2), [M5](mitigations.md#m5), [M10](mitigations.md#m10); [M6](mitigations.md#m6) (hop by hop); [M18](mitigations.md#m18) (up to the relay) |
| <a id="a3-r02"></a>A3-R02 | Both ends authenticated | Whenever a connection is established, both endpoints MUST authenticate each other before any update data is exchanged. | [M9](mitigations.md#m9) (partial: one hop is one-way); [M12](mitigations.md#m12) (partial) |
| <a id="a3-r03"></a>A3-R03 | Integrity and origin checked at the end device | The integrity and origin of the firmware MUST be verified at the final consuming node, independently of transport security and of any verification by intermediaries. | [M14](mitigations.md#m14) |
| <a id="a3-r04"></a>A3-R04 | Confidential from relays | Payloads SHOULD stay confidential from relaying intermediaries, and MUST do so where the message may be relayed by untrusted intermediaries. | [M5](mitigations.md#m5), [M10](mitigations.md#m10); [M15](mitigations.md#m15) (partial: the proxy cannot read the payload, the update center can); [M16](mitigations.md#m16) (partial: the owner relay can decrypt under one description) |
| <a id="a3-r05"></a>A3-R05 | Freshness value in every message | Every delivered message MUST contain a freshness value, such as a nonce, counter or timestamp, that the receiver checks to prevent replay. | [M3](mitigations.md#m3), [M12](mitigations.md#m12); [M11](mitigations.md#m11) (partial) |
| <a id="a3-r06"></a>A3-R06 | Keys renewed | Message-encryption keys MUST be renewed per session or per update, so that recovering one key does not expose traffic protected under other sessions or updates. | None |
| <a id="a3-r07"></a>A3-R07 | Key messages protected | Key-establishment messages MUST be protected against interception, forgery and loss, MUST be authenticated by the sender, and MUST be confirmed by the receiver. | [M1](mitigations.md#m1) (partial: the receiver confirms, the sender is not authenticated) |
| <a id="a3-r08"></a>A3-R08 | Lost and stale messages detected | Receivers MUST detect lost, out-of-order and stale messages, and a lost message MUST be recoverable without a stale one being accepted. | [M4](mitigations.md#m4); [M3](mitigations.md#m3) (partial) |
| <a id="a3-r09"></a>A3-R09 | Protection on the in-vehicle network | The in-vehicle network MUST provide confidentiality and per-sender authenticity for update messages. | [M2](mitigations.md#m2) (confidentiality only) |
| <a id="a3-r10"></a>A3-R10 | Failures logged and raised | Verification failures SHOULD be logged and raised to support detection. | None |
| <a id="a3-r11"></a>A3-R11 | Replay state survives resets | Replay state (last accepted sequence number, seen session identifiers) MUST survive resets for as long as the messages it guards remain valid, and counters MUST NOT wrap within that period. | None |
| <a id="a3-r12"></a>A3-R12 | Reference value from the release authority | The reference value a device checks the image against (hash, Merkle root, signature) MUST come from the release authority with its own authentication, not from the relay that delivers the image. | [M14](mitigations.md#m14) |
| <a id="a3-r13"></a>A3-R13 | Notifications authenticated | Notifications and status replies (new-update announcements, "up-to-date" replies) MUST be authenticated by the release authority. | [M17](mitigations.md#m17) (argued) |
| <a id="a3-r14"></a>A3-R14 | No reliance on widely shared keys | Keys shared by many devices or ECUs SHOULD NOT be the only protection on a delivery hop; a compromised holder MUST NOT be able to impersonate other senders. | None |
| <a id="a3-r15"></a>A3-R15 | Restricted update channel | Only authenticated and authorized parties MUST be able to publish to, or subscribe to, the channel that carries update notifications and payloads. | [M21](mitigations.md#m21) |
| <a id="a3-r16"></a>A3-R16 | Release only to entitled recipients | A payload, and the key that unlocks it, MUST be released only to recipients entitled to the update. | [M16](mitigations.md#m16); [M13](mitigations.md#m13) (claimed only) |
| <a id="a3-r17"></a>A3-R17 | Records nobody can deny | The announcement, delivery and installation of an update MUST be recorded so that no party can later deny or falsify them. | [M22](mitigations.md#m22) |
| <a id="a3-r18"></a>A3-R18 | Metadata and identity hidden | Update metadata and device identity SHOULD be hidden from intermediaries that do not need them. | None |

## Sources, support and counter-examples

### A3-R01: Confidential on untrusted links

- **End to end:** [S01](../../studies.md#s01), [S41](../../studies.md#s41); supported by [S40](../../studies.md#s40).
- **Encrypted on untrusted links, but decrypted or decryptable at a relay:** [S24](../../studies.md#s24), [S29](../../studies.md#s29); supported by [S21](../../studies.md#s21), whose gateway issues the key.
- **Unclear:** [S36](../../studies.md#s36), which describes the encryption in three incompatible ways.
- **TLS only:** [S34](../../studies.md#s34); supported by [S10](../../studies.md#s10), [S18](../../studies.md#s18), [S27](../../studies.md#s27) and [S39](../../studies.md#s39).
- **Not shown:** [S33](../../studies.md#s33), whose package key passes through the cloud and is only base64-decoded at the vehicle.
- **None:** [S07](../../studies.md#s07), [S22](../../studies.md#s22) and [S26](../../studies.md#s26) (secondary studies).

### A3-R02: Both ends authenticated

- [S41](../../studies.md#s41) §III-B.
- [S29](../../studies.md#s29): the gateway and the device authenticate each other with certificates, but the hop from vendor to gateway authenticates the vendor only, as described.
- Supported by the mTLS of [S21](../../studies.md#s21) and [S27](../../studies.md#s27). [S18](../../studies.md#s18) authenticates both sides only between servers and for rekeying, while its update flow authenticates the server to the ECU one way. [S10](../../studies.md#s10) validates the certificate of the server; whether the client is authenticated is unclear.

### A3-R03: Integrity and origin checked at the end device

- **Origin signature checked on the device:** [S24](../../studies.md#s24) and [S41](../../studies.md#s41); supported by [S10](../../studies.md#s10) and [S40](../../studies.md#s40), [S07](../../studies.md#s07) (with a private key that the relaying root node also holds) and [S27](../../studies.md#s27).
- **HMAC checked at the ECU, under a key that a relay or an authority can derive:** [S18](../../studies.md#s18), [S21](../../studies.md#s21) and [S26](../../studies.md#s26) (secondary studies).
- **Counter-examples, check at a relay only:** [S29](../../studies.md#s29), [S34](../../studies.md#s34), and [S36](../../studies.md#s36) in its message flow, although its Proof 3 says that the device verifies the signature. The hash-tree root of S34 is meant as a check that does not depend on the transport, but it is unsigned and sent on the same channel.

### A3-R04: Confidential from relays

- [S41](../../studies.md#s41) and [S01](../../studies.md#s01). [S24](../../studies.md#s24) only on the proxy hop, since its update center sees plaintext.
- Supported by [S40](../../studies.md#s40).

### A3-R05: Freshness value in every message

- [S42](../../studies.md#s42): sequence numbers.
- [S41](../../studies.md#s41): fresh random numbers, which the paper introduces "to differentiate different sessions" (§III-B). Reading them as replay protection is a [review inference].
- Supported by the timestamps of [S18](../../studies.md#s18) and [S21](../../studies.md#s21).
- **Counter-examples:** [S33](../../studies.md#s33) attaches a timestamp that is never checked, and [S24](../../studies.md#s24) and [S22](../../studies.md#s22) carry no freshness value. All three claim resistance to replay.

### A3-R06: Keys renewed

- **Per update** [review inference]: [S24](../../studies.md#s24), whose signcryption draws a fresh random value each time (§5.1); [S36](../../studies.md#s36), with a key per binary (§VI.D.4); and [S01](../../studies.md#s01), with keys "unique for that particular Software" (§I).
- **Per session:** none in full. The key derivation that the text of [S41](../../studies.md#s41) describes is static, because it uses ECDH between certificate keys.
- Supported by [S18](../../studies.md#s18), [S21](../../studies.md#s21) and [S26](../../studies.md#s26).
- **Counter-example:** [S42](../../studies.md#s42) reorders the segments of one key, which adds no fresh key material.
- No mitigation is credited with this requirement: the renewal per update is an inference of this review, and the key derivation that [S41](../../studies.md#s41) describes is static.

### A3-R07: Key messages protected

- [S42](../../studies.md#s42): the receiver confirms, and it can check the sender only by an identifier inside the message (§II-B).
- [S41](../../studies.md#s41): device and publisher authenticate each other with certificates, without a description of how these are validated (§III-B).
- **Counter-example (secondary):** [S18](../../studies.md#s18) provisions keys through a trusted device or repair shop without further authentication.

### A3-R08: Lost and stale messages detected

- [S42](../../studies.md#s42) §II-C; [S29](../../studies.md#s29) sends blocks again when the CRC shows a transfer error.

### A3-R09: Protection on the in-vehicle network

- [S42](../../studies.md#s42) gives confidentiality only, with a shared key.
- [S18](../../studies.md#s18) and [S26](../../studies.md#s26) (secondary studies) give authenticity through an HMAC, without confidentiality.

### A3-R10: Failures logged and raised

- [S29](../../studies.md#s29) reports errors to the vendor; [S34](../../studies.md#s34) proposes to feed verification logs to an intrusion detection system.
- Supported by the alert of [S27](../../studies.md#s27) to the backend of the manufacturer.

### A3-R11: Replay state survives resets

- **Counter-example:** the 6-bit and 8-bit sequence counters of [S42](../../studies.md#s42) wrap [review inference; the paper does not discuss it].

### A3-R12: Reference value from the release authority

- [S24](../../studies.md#s24): the vehicle checks the manufacturer's signature (§5.1). [S41](../../studies.md#s41): as well (§III-A).
- **Counter-examples:** [S34](../../studies.md#s34), whose firmware hash arrives in the same unsigned MQTT message as the URL; [S29](../../studies.md#s29), and [S39](../../studies.md#s39) among the secondary studies, where the source of the hash is not stated.

### A3-R13: Notifications authenticated

- [S36](../../studies.md#s36): the update message is signed by the manufacturer and checked by a smart contract (§VI.C.2).
- **Counter-examples:** [S34](../../studies.md#s34); supported by the unauthenticated reply of [S07](../../studies.md#s07).

### A3-R14: No reliance on widely shared keys

- [S24](../../studies.md#s24) re-encrypts per vehicle (§5.1) and [S41](../../studies.md#s41) derives a key per device and publisher (§III-B). Neither presents this as an answer to a shared key.
- **Counter-examples:** the group key of [S42](../../studies.md#s42) and the per-software key of [S01](../../studies.md#s01); supported by [S21](../../studies.md#s21), with one distribution key for all ECUs that receive a package.

### A3-R15: Restricted update channel

- [S34](../../studies.md#s34): topic credentials kept in secure hardware, and upload and download restricted to a list (§4, §4.2).
- [S41](../../studies.md#s41): authentication of clients, and of publisher and subscriber, as goals (§IV).

### A3-R16: Release only to entitled recipients

- [S33](../../studies.md#s33): eligibility check before the key is released, with the key reaching the vehicle through the cloud.
- [S36](../../studies.md#s36): key released through the ledger against payment and attributes (§IV.A and Theorem 7).

### A3-R17: Records nobody can deny

- [S36](../../studies.md#s36): update records that cannot be changed and installation confirmations on the ledger (§IV.B, §VI.E.3).

### A3-R18: Metadata and identity hidden

- [S24](../../studies.md#s24) §1 states the exposure to cloud providers and manufacturers.
- [S41](../../studies.md#s41) lists the privacy of update messages against a curious broker as a goal (§IV). Its §III-A says that the end-to-end key encrypts the messages between publisher and subscriber. Its §III-B and Figs. 7 and 8 show encryption only for the firmware chunks: the job and request messages, which carry version and board, are plain JSON, and the device name is part of the topic.

## Requirements that no mitigation meets

[A3-R06](#a3-r06), [A3-R10](#a3-r10), [A3-R11](#a3-r11), [A3-R14](#a3-r14) and [A3-R18](#a3-r18) are met by none of the 22 mitigations. The [gaps](gaps.md#gap-requirements) explain what the studies offer instead.
