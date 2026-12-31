# Threats

This file lists the 19 threats of the delivery path (research question RQ3), how each study treats them, and which element of the data-flow diagram each one reaches. [Back to the stage overview](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. TLS: Transport Layer Security, the usual protection of internet connections; in mTLS both sides prove their identity. MITM: man in the middle, an attacker placed between two parties. DoS: denial of service. DNS: the system that translates names into network addresses. ARP: the protocol that finds a device on a local network; ARP spoofing redirects its traffic. MAC and HMAC: codes that show that a message comes from someone who holds a shared key. CRC: cyclic redundancy check, a test for accidental errors in data. TPM: Trusted Platform Module, a security chip; its NV counter is a protected value that can only grow. MQTT: a messaging protocol in which a broker passes messages from publishers to subscribers. AVISPA and ProVerif: tools that search a formal model of a protocol for attacks.

## How to read the table

**Capability** is what the attacker controls: **KEY**, a compromised signing key, an insider or the supply chain; **BACK**, a compromised backend or repository; **NET**, a network adversary on the delivery path, including a node on the in-vehicle bus; **INT**, a malicious intermediary (broker, gateway, proxy, distributor or relay); **DEV**, a compromised or impersonated device or ECU.

**STRIDE** letters: **S** spoofing, **T** tampering, **R** repudiation, **I** information disclosure, **D** denial of service, **E** elevation of privilege. The 19 threats carry S 8 times, T 7, R once, I 10, D 4 and E 3.

**Attack type** uses the vocabulary with which the studies were coded. It has no value for a replay, for repudiation or for the disclosure of metadata, so [T8](#t8) is coded as a rollback, [T18](#t18) as eavesdropping and [T19](#t19) has no type.

**Status** says how far the mitigations of the primary studies cover the threat. Two threats are mitigated ([T2](#t2), [T10](#t10)), thirteen are partially mitigated and four are not mitigated ([T5](#t5), [T13](#t13), [T14](#t14), [T18](#t18)).

The label [review inference] marks what this review concluded and no study states.

## Threat list

| ID | Threat | Assets | Capability | Attack type | STRIDE | Attack path and preconditions | Consequence | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="t1"></a>T1 | On-path modification of firmware or metadata, including a false reference value supplied by a relay | [AS01](system-model.md#as01), [AS02](system-model.md#as02) | NET; INT | arbitrary software | T, S | Attacker alters the payload, hash or reply between server and vehicle, including when transport security is broken or bypassed, or supplies the hash, root or "up-to-date" reply that the device checks the image against. Precondition: no end-to-end integrity check rooted in the release authority, so the device trusts the relay or an unsigned message for its reference value. | Malicious software installed, or the device believes it is current. | [Partially mitigated](mitigations.md#t1-treatment) |
| <a id="t2"></a>T2 | Passive capture of firmware on the external link | [AS01](system-model.md#as01), [AS07](system-model.md#as07) | NET | eavesdrop / reverse-engineer | I | Attacker records traffic. | Firmware reverse engineered. | [Mitigated](mitigations.md#t2-treatment) |
| <a id="t3"></a>T3 | Eavesdropping on the in-vehicle bus or a device-local link | [AS01](system-model.md#as01), [AS07](system-model.md#as07) | NET; DEV | eavesdrop / reverse-engineer | I | A physical tap, a malicious node or an observer of the local link reads frames. Precondition: access to the bus or local link. | Firmware and data read on the bus or link. | [Partially mitigated](mitigations.md#t3-treatment) |
| <a id="t4"></a>T4 | Interception, manipulation or injection of key-establishment messages | [AS03](system-model.md#as03) | NET; DEV | eavesdrop / reverse-engineer; spoofing / impersonation | I, S, T | Attacker captures or alters the message that carries a key, or sends one of its own. A key message that is encrypted to the receiver but not signed by the sender can come from any node ([S42](../../studies.md#s42), [review inference]). | Session key recovered, or a key chosen by the attacker accepted. | [Partially mitigated](mitigations.md#t4-treatment) |
| <a id="t5"></a>T5 | Exposure of a long-lived symmetric key through extended use | [AS03](system-model.md#as03), [AS05](system-model.md#as05) | NET | eavesdrop / reverse-engineer | I | Attacker collects ciphertext over a long period. The realistic concern is a key that lives long and is held by many nodes (see [T14](#t14)); recovery from ciphertext alone is not shown for AES-128. | Symmetric key cracked; eavesdropping and forgery on the bus become possible. | [Not mitigated](mitigations.md#t5-treatment) |
| <a id="t6"></a>T6 | Message forgery or ECU masquerade on the bus | [AS01](system-model.md#as01), [AS03](system-model.md#as03), [AS07](system-model.md#as07) | NET; DEV | spoofing / impersonation; arbitrary software | S, T | Attacker sends forged frames or a forged key-confirmation frame. | Update disrupted; gateway believes that key distribution is complete; malicious messages spread. | [Partially mitigated](mitigations.md#t6-treatment) |
| <a id="t7"></a>T7 | Interception, drop or jamming of frames | [AS01](system-model.md#as01), [AS03](system-model.md#as03), [AS07](system-model.md#as07) | NET | drop requests / DoS | D | Attacker blocks frames; a key assignment or data frame is lost. | Key assignment fails; update stalls until retransmission. | [Partially mitigated](mitigations.md#t7-treatment) |
| <a id="t8"></a>T8 | Replay of captured messages, including re-sending an update already applied | [AS01](system-model.md#as01), [AS06](system-model.md#as06) | NET; INT | rollback (replay) | T, S | Attacker resends a captured frame, packet or update. | Stale data accepted as new; unnecessary re-flash. | [Partially mitigated](mitigations.md#t8-treatment) |
| <a id="t9"></a>T9 | Downgrade to an older valid version | [AS01](system-model.md#as01), [AS02](system-model.md#as02), [AS06](system-model.md#as06) | NET; INT; BACK | rollback | T | Attacker delivers an older, validly signed image. Success depends on the absence, at the device, of a version check that only moves forward. | Known vulnerabilities reinstalled; the freshness state is defeated. | [Partially mitigated](mitigations.md#t9-treatment) |
| <a id="t10"></a>T10 | Server or broker spoofing (DNS, proxy, rogue certificate) | [AS04](system-model.md#as04), [AS08](system-model.md#as08) | NET | spoofing / impersonation | S | Compromised DNS or proxy redirects the device to a server of the attacker. | Fake packages delivered. | [Mitigated](mitigations.md#t10-treatment) |
| <a id="t11"></a>T11 | Honest-but-curious intermediary reads the payload | [AS01](system-model.md#as01), [AS08](system-model.md#as08) | INT | eavesdrop / reverse-engineer | I | Broker, proxy or storage node follows the protocol but inspects what it relays. | Firmware confidentiality lost. | [Partially mitigated](mitigations.md#t11-treatment) |
| <a id="t12"></a>T12 | Compromised or actively malicious relay (broker, proxy, on-vehicle gateway or telematics unit), including one that supplies the device's reference value | [AS01](system-model.md#as01), [AS03](system-model.md#as03), [AS08](system-model.md#as08), [AS10](system-model.md#as10) | INT | arbitrary software; eavesdrop / reverse-engineer; drop requests / DoS | T, I, D, E | The relay forwards, alters, withholds or injects messages toward the device, or hands the device the hash or root that it will check against. A relay trusted for verification or keys exceeds its role (elevation). | Tampered or withheld updates; the in-vehicle path is exposed. | [Partially mitigated](mitigations.md#t12-treatment) |
| <a id="t13"></a>T13 | Resource exhaustion (DoS, bus flooding) | [AS07](system-model.md#as07), [AS08](system-model.md#as08) | NET | drop requests / DoS | D | Attacker floods server, broker or bus. | Update service disrupted. | [Not mitigated](mitigations.md#t13-treatment) |
| <a id="t14"></a>T14 | Shared key compromised through one device | [AS03](system-model.md#as03) | DEV | spoofing / impersonation; eavesdrop / reverse-engineer | S, I, E | One ECU or vehicle that holds a key shared by many is compromised. | Every holder of that key is exposed and can be impersonated; one holder gains the rights of all. | [Not mitigated](mitigations.md#t14-treatment) |
| <a id="t15"></a>T15 | Withholding or delaying update notifications (notification only; withholding of the payload is [T12](#t12)) | [AS02](system-model.md#as02) | INT; NET | freeze | D | A relay or the network blocks or delays the announcement of a new update. | Device stays on old software. | [Partially mitigated](mitigations.md#t15-treatment) |
| <a id="t16"></a>T16 | Rogue publisher or subscriber on an update topic | [AS02](system-model.md#as02), [AS09](system-model.md#as09) | NET; DEV | spoofing / impersonation | S, I | A client with stolen credentials, or none, publishes to an update topic and injects notifications, or subscribes to it and reads them. Precondition: topic access not restricted to authenticated clients. | Forged or replayed notifications reach devices; notifications and device identity leak. | [Partially mitigated](mitigations.md#t16-treatment) |
| <a id="t17"></a>T17 | Unentitled recipient obtains the payload or its key | [AS01](system-model.md#as01), [AS03](system-model.md#as03) | NET; DEV | eavesdrop / reverse-engineer; spoofing / impersonation | I, E, S | A device that fails the eligibility policy or has not paid, or an outsider, obtains the payload or its key, including by spoofing the identifiers that an eligibility check relies on. | Firmware or license key disclosed to a party not entitled to it. | [Partially mitigated](mitigations.md#t17-treatment) |
| <a id="t18"></a>T18 | Disclosure of update metadata and device identity to intermediaries | [AS02](system-model.md#as02) | INT | eavesdrop / reverse-engineer | I | A relay or provider observes which device requests which version, and the version and board carried in request and job messages. | Fleet composition and update status exposed. | [Not mitigated](mitigations.md#t18-treatment) |
| <a id="t19"></a>T19 | Repudiation or falsification of delivery records | [AS02](system-model.md#as02) | KEY; INT; DEV | none in the vocabulary | R, T | A party to the delivery denies having announced, delivered or installed an update, or falsifies the record: a dishonest origin receives payment without delivering, or alters its delivery record. Precondition: no tamper-evident record held by a party that the denier does not control. | Disputes cannot be settled; non-delivery or a false record goes undetected; no audit evidence. | [Partially mitigated](mitigations.md#t19-treatment) |

## How each study treats the threats

**Addressed** means that the study describes an answer, in whole or in part. The points below it say what that answer leaves out.

### T1: On-path modification

- **Addressed:** [S10](../../studies.md#s10), [S18](../../studies.md#s18), [S21](../../studies.md#s21), [S22](../../studies.md#s22), [S24](../../studies.md#s24), [S27](../../studies.md#s27), [S29](../../studies.md#s29), [S34](../../studies.md#s34), [S36](../../studies.md#s36), [S40](../../studies.md#s40), [S41](../../studies.md#s41).
  - [S34](../../studies.md#s34) argues that its root hash is a backup if TLS fails, but the root is unsigned and travels in the same MQTT message as the URL. Its expected root comes from secure storage in Alg. 2, but from the server in the text.
  - The device of [S29](../../studies.md#s29) "will also receive the hash value", most plausibly from the gateway [review inference]. That hop authenticates the gateway by certificate, but not the origin of the image.
- **Not shown:** [S33](../../studies.md#s33) claims integrity, but its package carries no MAC or signature.
- **A false reference value** is also possible in [S07](../../studies.md#s07) (unauthenticated "up-to-date" reply) and [S39](../../studies.md#s39) (source of the hash not stated).

The precondition about the reference value is stated by this review. [S34](../../studies.md#s34) considers an altered hash and root (§5.1) and a compromised root on the server (§6), but it answers the first with the same unsigned root and leaves the second out of scope. [S01](../../studies.md#s01) lists tampering at the server and on the cloud links (Table I, §II-C) without offering an integrity check, and dismisses it on the bus (§II-F).

### T2: Passive capture on the external link

- **End to end:** [S01](../../studies.md#s01), [S41](../../studies.md#s41), [S40](../../studies.md#s40). Table I of S01 lists attacks on the cloud links.
- **Encrypted on untrusted links, but decrypted or decryptable at a relay:** [S24](../../studies.md#s24) (update center), [S29](../../studies.md#s29) (gateway), [S21](../../studies.md#s21) (the gateway issues the key).
- **Not shown:** [S33](../../studies.md#s33) claims confidentiality, but its package key passes through the cloud and is only base64-decoded at the vehicle.
- **Unclear:** [S36](../../studies.md#s36), which gives three descriptions of the encryption.
- **TLS only:** [S34](../../studies.md#s34), [S10](../../studies.md#s10), [S18](../../studies.md#s18), [S27](../../studies.md#s27), [S39](../../studies.md#s39). **Nothing:** [S07](../../studies.md#s07), [S22](../../studies.md#s22), [S26](../../studies.md#s26).

### T3: Eavesdropping on the bus or a local link

- **Addressed:** [S42](../../studies.md#s42) (encryption on the bus), [S01](../../studies.md#s01).
- **Not protected:** [S29](../../studies.md#s29), where the link from the wireless module to the microcontroller carries the decrypted image in plaintext with a CRC only (the hop before it, from the gateway, uses TLS); [S34](../../studies.md#s34), whose upload from the gateway to the microcontroller relies on an undefined "secure network connection".
- Firmware crosses the bus in plaintext in [S18](../../studies.md#s18) and [S26](../../studies.md#s26).

### T4: Attacks on key-establishment messages

- **Addressed:** [S18](../../studies.md#s18), [S21](../../studies.md#s21), [S41](../../studies.md#s41), [S42](../../studies.md#s42).
- **Assumed away:** [S24](../../studies.md#s24) assumes a confidential channel for issuing keys (§5).
- **The sender of the key message.** [S42](../../studies.md#s42) has the ECU compare the identifier of the gateway to determine who sent the message (§II-B), but any node that holds the public key of the ECU could write that identifier [review inference]. [S41](../../studies.md#s41) authenticates both ends with certificates, whose validation is not described. [S18](../../studies.md#s18) provisions ECU keys through a trusted device or repair shop without further authentication (§IV-B(a)).

### T5: Exposure of a long-lived key

- [S42](../../studies.md#s42) only, and only asserted: the attacker "will eventually be able to crack the symmetric encryption key as time goes by" (§II-A), with no cryptanalytic argument for AES-128. No primary study shows a feasible attack on AES-128.

### T6: Forgery on the bus

- **Addressed:** [S18](../../studies.md#s18), [S42](../../studies.md#s42).
- [S21](../../studies.md#s21) covers only the exchange between gateway and cloud.

### T7: Dropped or jammed frames

- **Addressed:** [S42](../../studies.md#s42) (retransmission claimed, not shown), [S10](../../studies.md#s10) (a Wi-Fi cut during the download aborts safely).
- **Accidental errors only:** [S29](../../studies.md#s29) (retransmission after a CRC error).

### T8: Replay

- **Addressed:** [S18](../../studies.md#s18), [S21](../../studies.md#s21) (handshake only), [S24](../../studies.md#s24), [S26](../../studies.md#s26), [S34](../../studies.md#s34) (re-sent update, equality of the root hash only), [S41](../../studies.md#s41) (session setup, from the challenge-response, [review inference]), [S42](../../studies.md#s42). [S07](../../studies.md#s07) compares MD5 values on the device.
- [S24](../../studies.md#s24) has no freshness value and [S33](../../studies.md#s33) has a timestamp that is never checked, yet both claim resistance to replay. [S22](../../studies.md#s22) claims to prevent replay with no freshness value.

### T9: Downgrade

- **Checked on the device:** [S10](../../studies.md#s10) (the version only moves forward), [S27](../../studies.md#s27) (counter in tamper-resistant memory). [S39](../../studies.md#s39) claims a version check without describing it.
- **Checked away from the ECU:** [S29](../../studies.md#s29) (gateway); [S36](../../studies.md#s36) (the owner relay compares versions, although Table 3 also credits the signature and the ledger); [S26](../../studies.md#s26) (TPM NV counter in the telematics unit); [S21](../../studies.md#s21) (manifest at the gateway; at the ECU, a timestamp check is claimed to reject an older, replayed package, §VI-C, although a timestamp is not a version check); [S07](../../studies.md#s07) (version comparison on the server side).
- **Not covered:** [S01](../../studies.md#s01), [S24](../../studies.md#s24), [S33](../../studies.md#s33), [S34](../../studies.md#s34) (equality check only), [S40](../../studies.md#s40), [S41](../../studies.md#s41) (version exchanged, no rule), [S42](../../studies.md#s42), [S18](../../studies.md#s18) (version signed but not checked at the ECU) and [S22](../../studies.md#s22) (admits no rollback protection, §III-B).

### T10: Server or broker spoofing

- **Addressed:** [S10](../../studies.md#s10), [S18](../../studies.md#s18), [S21](../../studies.md#s21), [S27](../../studies.md#s27) (mTLS, with the gateway attested by a TPM), [S29](../../studies.md#s29), [S34](../../studies.md#s34), [S39](../../studies.md#s39), [S41](../../studies.md#s41).

### T11: Curious intermediary

- [S41](../../studies.md#s41): the central threat of the study, answered with an end-to-end key. Its §I describes brokers that can read what they relay as the normal case.
- [S24](../../studies.md#s24): proxy re-encryption, with no analysis of confidentiality.
- [S36](../../studies.md#s36): content-addressed storage and attribute-based encryption.
- The file server of [S34](../../studies.md#s34) sees plaintext and is not considered as an adversary.

### T12: Compromised relay

- **Trusted by design:** [S29](../../studies.md#s29) and [S42](../../studies.md#s42) trust their gateway. The gateway of S29 is in effect the trust anchor for integrity and holds plaintext.
- **Excluded:** by [S34](../../studies.md#s34) ("server-side security is impenetrable", §1.3) and by the stated model of [S41](../../studies.md#s41) (honest-but-curious broker, §I).
- **Not stated:** [S24](../../studies.md#s24) gives no trust model for its proxy.
- **Secondary studies:**
  - [S26](../../studies.md#s26) places a TPM in an untrusted telematics unit and excludes DoS.
  - [S18](../../studies.md#s18) claims independence from the central gateway, but the gateway handles ECU keys during provisioning and rekeying.
  - [S21](../../studies.md#s21) trusts its gateway.
  - [S27](../../studies.md#s27) attests its gateway with a TPM, but the mTLS connection ends there.
  - [S40](../../studies.md#s40) routes past the gateway for speed.
  - [S10](../../studies.md#s10) and [S22](../../studies.md#s22) trust their servers.

### T13: Resource exhaustion

- [S34](../../studies.md#s34) states that TLS and Merkle trees "do not provide sufficient defense against DoS attacks" (§5.1). It says that firewalls and DDoS mitigation "are required" (§5.1), and leaves server redundancy and countermeasures against distributed DoS to future work (§7).
- [S36](../../studies.md#s36) claims high availability from its ledger and distributed storage (§II-C, §V-C), and [S29](../../studies.md#s29) says that its storage avoids single points of failure (§II-C). Neither analyzes flooding.
- [S42](../../studies.md#s42) names congestion of the bus without a defense.
- [S26](../../studies.md#s26) excludes DoS. [S27](../../studies.md#s27) claims mitigation through failover across several channels.

### T14: Shared key compromised through one device

- [S42](../../studies.md#s42): one group key for all ECUs. The study itself raises malicious ECUs (§I).
- [S01](../../studies.md#s01): keys per software, so all vehicles share one decryption key [review inference].
- [S21](../../studies.md#s21): one distribution key for all ECUs that receive a package (§VI-B).
- None of the three considers what the compromise of one holder means for the others.

### T15: Withheld notifications

- [S36](../../studies.md#s36) argues that the ledger prevents it (Theorem 1).
- The failover of [S27](../../studies.md#s27) covers delivery, not notification.
- In [S34](../../studies.md#s34), the vehicle periodically asks the server for the latest firmware (§4.3.1). In [S41](../../studies.md#s41), the device itself asks for available updates (§III-B). The gateway of [S29](../../studies.md#s29) checks an expiration date (§II-J). None of them presents this as a defense against withholding.
- The threat is kept apart from [T12](#t12) because it freezes only the announcement ([AS02](system-model.md#as02)), which [S36](../../studies.md#s36) treats on its own.

### T16: Rogue client on an update topic

- [S34](../../studies.md#s34): topic credentials in secure hardware (§4.2), and spoofing as a class of attack (§2.3 and Table 1).
- [S41](../../studies.md#s41): authentication of clients, and of publisher and subscriber, as goals (§IV).
- [S29](../../studies.md#s29) only describes such a channel (devices subscribe to a channel on the gateway, §III) and does not consider a rogue client.
- [T10](#t10) covers only the impersonation of a server or broker.

### T17: Unentitled recipient

- [S33](../../studies.md#s33): the eligibility check is the central purpose of the study. Whether its identifiers can be spoofed is unclear [review inference], and the key reaches the vehicle through the cloud.
- [S36](../../studies.md#s36): attacks on confidentiality and attempts to obtain the update without paying (§IV.B, Theorems 2 and 7). Against a paid device that shares the update (softlifting), it adds the serial number as an attribute "to avoid softlift attacks" (§VII.D), but it still lists softlifting by a malicious owner as future work (§IX).

### T18: Disclosure of metadata

- [S24](../../studies.md#s24): cloud providers and manufacturers can "determine what updates each vehicle requests" (§1). The design does not address it.
- [S41](../../studies.md#s41): the privacy of update messages is a goal (§IV). Its §III-A says that the messages are encrypted, but the flows show this only for the firmware chunks (§III-B).

### T19: Repudiation of delivery records

- [S36](../../studies.md#s36): attacks by non-delivery and by false update records (§IV.B, Theorems 5 and 6), and installation confirmations posted to the ledger (§VI.E.3). It argues informally that a ledger makes falsification exponentially hard (Proofs 5 and 6).
- [S24](../../studies.md#s24) notes the value of a ledger for audits (§1), without a threat analysis.

## STRIDE per element

Rows are the elements and flows of the [data-flow diagram](diagrams.md). A cell holds the threats of that category, `n/a` where the category does not apply to that type of element, or **Gap** where it applies but no primary study grounds a threat. An external entity takes S and R; a process takes all six; a data store takes T, I and D, plus R for the ledger, which serves as an audit record; a flow takes T, I and D. The nine gaps are discussed in [gaps.md](gaps.md#gap-stride).

| Element | S | T | R | I | D | E |
| --- | --- | --- | --- | --- | --- | --- |
| [EE1](diagrams.md#ee1) Release origin | [T1](#t1), [T10](#t10), [T16](#t16) | `n/a` | [T19](#t19) | `n/a` | `n/a` | `n/a` |
| [EE2](diagrams.md#ee2) Key authority | [T4](#t4), [T17](#t17) | `n/a` | **Gap** | `n/a` | `n/a` | `n/a` |
| [EE3](diagrams.md#ee3) Device owner / entitled recipient | [T17](#t17) | `n/a` | [T19](#t19) | `n/a` | `n/a` | `n/a` |
| [P1](diagrams.md#p1) Message broker | [T10](#t10), [T16](#t16) | [T1](#t1), [T12](#t12) | **Gap** | [T11](#t11), [T18](#t18) | [T13](#t13), [T15](#t15) | [T12](#t12) |
| [P2](diagrams.md#p2) Re-encryption proxy | [T10](#t10) | [T12](#t12) | **Gap** | [T11](#t11), [T12](#t12) | [T12](#t12), [T13](#t13) | [T12](#t12) |
| [P3](diagrams.md#p3) Edge relay | [T6](#t6), [T8](#t8), [T10](#t10) | [T1](#t1), [T8](#t8), [T9](#t9), [T12](#t12) | **Gap** | [T11](#t11), [T12](#t12) | [T7](#t7), [T12](#t12), [T13](#t13) | [T12](#t12), [T17](#t17) |
| [P4](diagrams.md#p4) End device | [T4](#t4), [T6](#t6), [T8](#t8), [T10](#t10), [T14](#t14) | [T1](#t1), [T8](#t8), [T9](#t9) | [T19](#t19) | [T14](#t14) | [T7](#t7), [T13](#t13) | [T14](#t14) |
| [DS1](diagrams.md#ds1) Package store | `n/a` | [T1](#t1) | `n/a` | [T11](#t11) | [T12](#t12), [T13](#t13) | `n/a` |
| [DS2](diagrams.md#ds2) Public ledger | `n/a` | [T19](#t19) | [T19](#t19) | [T17](#t17), [T18](#t18) | [T15](#t15) | `n/a` |
| [DS3](diagrams.md#ds3) Device key and freshness state | `n/a` | **Gap** | `n/a` | [T5](#t5), [T14](#t14) | **Gap** | `n/a` |
| [F1](diagrams.md#f1) Package upload | `n/a` | [T1](#t1) | `n/a` | [T2](#t2) | [T13](#t13) | `n/a` |
| [F2](diagrams.md#f2) Update notification | `n/a` | [T1](#t1), [T8](#t8) | `n/a` | [T2](#t2), [T16](#t16), [T18](#t18) | [T13](#t13), [T15](#t15) | `n/a` |
| [F3](diagrams.md#f3) Signed update record | `n/a` | [T19](#t19) | `n/a` | [T17](#t17), [T18](#t18) | [T15](#t15) | `n/a` |
| [F4](diagrams.md#f4) Notification forwarded | `n/a` | [T1](#t1), [T8](#t8), [T9](#t9) | `n/a` | [T2](#t2), [T18](#t18) | [T13](#t13), [T15](#t15) | `n/a` |
| [F5](diagrams.md#f5) Package download | `n/a` | [T1](#t1) | `n/a` | [T2](#t2) | [T13](#t13) | `n/a` |
| [F6](diagrams.md#f6) Re-encryption key | `n/a` | [T4](#t4) | `n/a` | [T4](#t4) | [T7](#t7) | `n/a` |
| [F7](diagrams.md#f7) Re-encrypted package | `n/a` | [T1](#t1) | `n/a` | [T2](#t2) | [T7](#t7), [T13](#t13) | `n/a` |
| [F8](diagrams.md#f8) Ledger read | `n/a` | [T1](#t1), [T9](#t9) | `n/a` | [T18](#t18) | [T15](#t15) | `n/a` |
| [F9](diagrams.md#f9) End-to-end channel | `n/a` | [T1](#t1), [T8](#t8) | `n/a` | [T2](#t2), [T4](#t4), [T11](#t11) | [T13](#t13) | `n/a` |
| [F10](diagrams.md#f10) Package on bus or local link | `n/a` | [T6](#t6), [T8](#t8), [T9](#t9) | `n/a` | [T3](#t3) | [T7](#t7), [T13](#t13) | `n/a` |
| [F11](diagrams.md#f11) Key distribution and confirmation | `n/a` | [T4](#t4), [T6](#t6) | `n/a` | [T4](#t4), [T5](#t5) | [T7](#t7) | `n/a` |
| [F12](diagrams.md#f12) Status and failure report | `n/a` | [T1](#t1) | `n/a` | [T18](#t18) | [T12](#t12) | `n/a` |
| [F13](diagrams.md#f13) Device state read and update | `n/a` | **Gap** | `n/a` | **Gap** | **Gap** | `n/a` |
| [F14](diagrams.md#f14) Installation confirmation | `n/a` | [T19](#t19) | `n/a` | [T18](#t18) | [T12](#t12) | `n/a` |
| [F15](diagrams.md#f15) Key-release request and release | `n/a` | [T4](#t4) | `n/a` | [T4](#t4), [T17](#t17) | [T13](#t13) | `n/a` |
