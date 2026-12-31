# Requirements

This file lists the 27 security requirements of the stage on device-side identity, authorization and attestation (research question RQ1), each with the study sections it was derived from, how the studies meet or miss it, and which mitigations satisfy it. [Back to the stage overview](README.md).

**Abbreviations.** ECU: electronic control unit, one of the computers of a vehicle. OEM: original equipment manufacturer, here the vehicle maker. TPM: Trusted Platform Module, a security chip that stores keys. HSM: hardware security module, a protected device for keys. TLS: Transport Layer Security, the usual protection of internet connections; in mutual TLS both sides prove their identity. Attestation: evidence, bound to a protected key, of which software a device runs. Nonce: a random number used once, which makes an exchange fresh.

## How to read the list

The words MUST and SHOULD mark what is mandatory and what is recommended. The **basis** says how each requirement relates to the primary studies:

- **Reported**: a primary study describes this property as part of its design.
- **Inferred**: this review derived it from what the primary studies leave open or show by a counter-example. No study states it in this form.

Of the 27 requirements, 17 are reported, five are reported with an inferred part ([A4-R04](#a4-r04), [A4-R13](#a4-r13), [A4-R14](#a4-r14), [A4-R23](#a4-r23), [A4-R24](#a4-r24)) and five are inferred ([A4-R20](#a4-r20), [A4-R21](#a4-r21), [A4-R22](#a4-r22), [A4-R25](#a4-r25), [A4-R27](#a4-r27)).

**Satisfied by** names the [mitigations](mitigations.md) that satisfy the requirement, or a part of it, within the study that proposes them. It does not mean that the other studies meet it. Four requirements are satisfied by none: [A4-R03](#a4-r03), [A4-R20](#a4-r20), [A4-R25](#a4-r25) and [A4-R27](#a4-r27).

## Requirement list

| ID | Short name | Requirement | Basis | Satisfied by |
| --- | --- | --- | --- | --- |
| <a id="a4-r01"></a>A4-R01 | Authentic statement of the running software | An ECU's statement of the software it runs MUST be authentic, fresh and verifiable against the expected version. | Reported: [S25](../../studies.md#s25) (its own R02), §4.4 | [M1](mitigations.md#m1), [M2](mitigations.md#m2) |
| <a id="a4-r02"></a>A4-R02 | Keys shielded from a compromised host | Keys and security-critical operations SHOULD be shielded from a compromised host. Keys for decryption and other privileged operations MUST be unusable by any party other than the one they are meant for, and every use of such a key MUST be authorized. | Reported: [S25](../../studies.md#s25) (its own R05); [S38](../../studies.md#s38) §§3, 4.2; [S26](../../studies.md#s26) §4.2, Table 1 R03 | [M1](mitigations.md#m1), [M2](mitigations.md#m2), [M5](mitigations.md#m5), [M19](mitigations.md#m19), [M21](mitigations.md#m21), [M27](mitigations.md#m27) |
| <a id="a4-r03"></a>A4-R03 | Feasible on constrained devices | Device-side identity, authentication and attestation MUST be feasible on heterogeneous, resource-constrained ECUs and buses. | Reported: [S25](../../studies.md#s25) (its own R07); [S18](../../studies.md#s18) §V-D; [S16](../../studies.md#s16) §IV-E | None |
| <a id="a4-r04"></a>A4-R04 | Unique identity per device | Each ECU or device MUST hold a unique identity and credential that is not shared with other devices. | Reported: [S25](../../studies.md#s25) §4.1; [S18](../../studies.md#s18) §IV-B; [S16](../../studies.md#s16) Phase 1; [S38](../../studies.md#s38) §4; [S21](../../studies.md#s21) §V; [S26](../../studies.md#s26) §4.2;<br>Inferred: [S17](../../studies.md#s17) §III-A | [M2](mitigations.md#m2), [M5](mitigations.md#m5), [M11](mitigations.md#m11), [M21](mitigations.md#m21), [M24](mitigations.md#m24), [M30](mitigations.md#m30), [M31](mitigations.md#m31) |
| <a id="a4-r05"></a>A4-R05 | Proof of possession before release | Before firmware, or the key that decrypts it, is released to a device, the device MUST prove possession of its own credential to the party that releases it. | Reported: [S16](../../studies.md#s16) Phase 3; [S38](../../studies.md#s38) §4.2; [S21](../../studies.md#s21) §VI-A | [M14](mitigations.md#m14), [M25](mitigations.md#m25) |
| <a id="a4-r06"></a>A4-R06 | Long-term keys never protect single updates | Long-term device keys MUST NOT directly protect individual updates: a key exposed for one update MUST NOT expose other updates or the device's long-term key. | Reported: [S18](../../studies.md#s18) §IV-B(b); [S26](../../studies.md#s26) §4.1 | [M5](mitigations.md#m5), [M27](mitigations.md#m27) |
| <a id="a4-r07"></a>A4-R07 | Fresh exchanges | Authentication, authorization and attestation exchanges MUST be fresh, and verifiers MUST reject an exchange that is reused. | Reported: [S25](../../studies.md#s25) §4.4; [S18](../../studies.md#s18) §IV-B(b)(vi); [S16](../../studies.md#s16) Phases 3–5; [S38](../../studies.md#s38) §4; [S26](../../studies.md#s26) §4.3 | [M1](mitigations.md#m1), [M6](mitigations.md#m6), [M14](mitigations.md#m14), [M15](mitigations.md#m15), [M22](mitigations.md#m22) |
| <a id="a4-r08"></a>A4-R08 | Replaceable credentials | Device credentials MUST be replaceable, including after suspected leakage, and a replacement credential MUST reach the device authenticated, integrity-protected and confidential. | Reported: [S18](../../studies.md#s18) §IV-B(c) | In part: [M7](mitigations.md#m7) |
| <a id="a4-r09"></a>A4-R09 | Controlled requests for new credentials | Requests to replace a device's credentials MUST be authorized by more than the device's own credential and MUST be limited in rate, so that an authenticated device cannot harvest keys or exhaust the key service. | Reported: [S18](../../studies.md#s18) §IV-B(c)(i) | [M8](mitigations.md#m8), [M9](mitigations.md#m9) |
| <a id="a4-r10"></a>A4-R10 | Revocable devices and credentials | Device credentials and device authorization MUST be revocable, and a revoked device MUST be refused wherever firmware or keys are released to it. | Reported: [S25](../../studies.md#s25) §4.3; [S16](../../studies.md#s16) §III-C; [S19](../../studies.md#s19) Fig. 2; [S28](../../studies.md#s28) §IV | [M17](mitigations.md#m17); in part: [M3](mitigations.md#m3), [M33](mitigations.md#m33) |
| <a id="a4-r11"></a>A4-R11 | Authorization for each transaction | Authorization MUST be re-evaluated for each transaction. Enrollment alone MUST NOT confer a standing right to receive firmware. | Reported: [S16](../../studies.md#s16) §§I, III | [M16](mitigations.md#m16), [M17](mitigations.md#m17) |
| <a id="a4-r12"></a>A4-R12 | Decision from evidence the verifier holds | The authorization or trust decision MUST be derived by the verifier from evidence the verifier holds, not from a score or status the device reports. | Reported: [S16](../../studies.md#s16) §III-C | [M16](mitigations.md#m16), [M17](mitigations.md#m17) |
| <a id="a4-r13"></a>A4-R13 | Identity bound to hardware | Device identity SHOULD be bound to a property of the device's hardware, so that a copied credential does not work on other hardware. Where it is, the property MUST be re-checked at authentication, not only at enrollment; its reference data MUST be confidential at the verifier; a captured response MUST NOT be accepted again; and the comparison MUST tolerate measurement noise while still rejecting a different device. A mismatch MUST block the device automatically. | Reported: [S16](../../studies.md#s16) Phase 2, §IV-F; [S21](../../studies.md#s21) §V;<br>Inferred: [S17](../../studies.md#s17) §III-A | In part: [M12](mitigations.md#m12), [M13](mitigations.md#m13), [M24](mitigations.md#m24) |
| <a id="a4-r14"></a>A4-R14 | Firmware only for the intended device | Plaintext firmware, or the key that decrypts it, MUST be obtainable only by devices that have authenticated, satisfy the release policy and are the intended recipient. No side path (a public content address, a shared broker topic, unauthenticated storage) may give it to any other device. | Reported: [S38](../../studies.md#s38) §4.2; [S21](../../studies.md#s21) §VI-B;<br>Inferred: [S17](../../studies.md#s17) Figs. 1–2; [S28](../../studies.md#s28) §III-C; [S19](../../studies.md#s19) Fig. 1 | [M20](mitigations.md#m20); in part: [M17](mitigations.md#m17), [M26](mitigations.md#m26) |
| <a id="a4-r15"></a>A4-R15 | Attestation evidence that cannot be made elsewhere | Attestation evidence MUST be producible only by the intended ECU while it runs the expected software. | Reported: [S25](../../studies.md#s25) §4.1 | [M2](mitigations.md#m2) |
| <a id="a4-r16"></a>A4-R16 | No driving before all controllers attest | The vehicle MUST NOT move from the update-ready state to the drive state until every participating ECU has attested successfully. | Reported: [S25](../../studies.md#s25) §4.4 | [M4](mitigations.md#m4) |
| <a id="a4-r17"></a>A4-R17 | Authentic policies without secrets | Authorization policies kept on untrusted hosts MUST contain no secrets and MUST be authentic to an authorized issuer. | Reported: [S25](../../studies.md#s25) §§2.3, 5; [S26](../../studies.md#s26) §4.1 | [M1](mitigations.md#m1), [M3](mitigations.md#m3), [M27](mitigations.md#m27), [M28](mitigations.md#m28) |
| <a id="a4-r18"></a>A4-R18 | Tamper-evident identity log | Identity and authorization events MUST be recorded so that the record cannot be altered undetected: failed authentications, hardware-binding results, authorization decisions, and credential issuance, registration and revocation. | Reported: [S16](../../studies.md#s16) §III-D, Table V; [S18](../../studies.md#s18) §IV-A(3); [S28](../../studies.md#s28) §IV | [M33](mitigations.md#m33); in part: [M10](mitigations.md#m10), [M18](mitigations.md#m18) |
| <a id="a4-r19"></a>A4-R19 | Remote party verified before keys are shared | The integrity of a remote party MUST be verified before keys are shared with it. | Reported: [S38](../../studies.md#s38) §4 | [M23](mitigations.md#m23) |
| <a id="a4-r20"></a>A4-R20 | Fail closed | When the authorization or attestation service is unreachable, the system MUST fail closed: no firmware or key is released and no state transition is authorized, unless an explicitly governed emergency policy applies. | Inferred, see [below](#why-the-model-asks-to-fail-closed) | None |
| <a id="a4-r21"></a>A4-R21 | Trusted time | Freshness decisions that depend on time MUST rely on a time source the verifier trusts, with a stated bound on clock skew. | Inferred: [S18](../../studies.md#s18) §IV-B(b)(vi); [S16](../../studies.md#s16) Phase 5, Step 5.3; [S21](../../studies.md#s21) §VI | [M6](mitigations.md#m6), [M15](mitigations.md#m15) |
| <a id="a4-r22"></a>A4-R22 | Protected provisioning | Provisioning of device secrets and trust anchors MUST be authenticated and confidential, because every later guarantee rests on it. | Inferred: [S25](../../studies.md#s25) §4.2; [S18](../../studies.md#s18) §IV-B(a); [S38](../../studies.md#s38) §4; [S26](../../studies.md#s26) §4.2; [S21](../../studies.md#s21) §V-D | [M30](mitigations.md#m30) |
| <a id="a4-r23"></a>A4-R23 | Origin verified by the device itself | The device MUST verify the update's origin itself, against a trust anchor it holds, so that compromise or bypass of the backend, a ledger, a gateway or another intermediary cannot make it accept a forged update. | Reported: [S18](../../studies.md#s18) §§I, IV-A;<br>Inferred: [S28](../../studies.md#s28) §§III-C, V-B; [S04](../../studies.md#s04); [S19](../../studies.md#s19); [S43](../../studies.md#s43) | In part: [M5](mitigations.md#m5), [M32](mitigations.md#m32) |
| <a id="a4-r24"></a>A4-R24 | No outsider holds the device keys | No party outside the device and its in-vehicle trust anchor SHOULD hold, or be able to derive, the device's secret or private keys. | Reported: [S26](../../studies.md#s26) §§2.2, 3.1; [S16](../../studies.md#s16) Phase 1;<br>Inferred: [S21](../../studies.md#s21) §V-D; [S18](../../studies.md#s18) Eq. 2; [S13](../../studies.md#s13) §IV-B; [S43](../../studies.md#s43) §3.1 | [M11](mitigations.md#m11), [M30](mitigations.md#m30) |
| <a id="a4-r25"></a>A4-R25 | Revocation checked on the device | A device or its in-vehicle trust anchor MUST check, when it verifies an update, that the keys it relies on have not been revoked. Revocation enforced only at an intermediary or at the issuer does not satisfy this. | Inferred: [S19](../../studies.md#s19) §4; [S28](../../studies.md#s28) §V-B; [S21](../../studies.md#s21) §I-C | None |
| <a id="a4-r26"></a>A4-R26 | Authenticated owner consent | Where installation requires the owner's consent, the consent MUST be authenticated as the owner's, and the classification that decides whether consent is needed MUST be protected against unauthorized change. | Reported: [S13](../../studies.md#s13) §IV-B; [S26](../../studies.md#s26) §3.1, Table 1 R04, Appendix B; [S21](../../studies.md#s21) §VI-A | In part: [M29](mitigations.md#m29), [M34](mitigations.md#m34) |
| <a id="a4-r27"></a>A4-R27 | Authenticated reports before blocking | A report that causes a device, a session or a region to be blocked or quarantined MUST be authenticated and attributable, and a false or mistaken report MUST NOT lock a legitimate device out of updates. | Inferred: [S43](../../studies.md#s43) §§3.1, 3.3, 6(v) | None |

## Support, counter-examples and limits

This section says which studies meet a requirement, and which do not. Requirements that are not listed here have no note. The label [review inference] marks what this review concluded and no study states. A tag is a short code, computed with a secret key, that shows that a message is authentic (also called a message authentication code, or MAC).

### A4-R01: Authentic statement of the running software

[S25](../../studies.md#s25) attests the state of each ECU. [S13](../../studies.md#s13), [S19](../../studies.md#s19), [S21](../../studies.md#s21), [S28](../../studies.md#s28) and [S43](../../studies.md#s43) do not describe how the status report after an update is authenticated [review inference: unauthenticated].

### A4-R02: Keys shielded from a compromised host

Supported by the secondary study [S37](../../studies.md#s37) §III, which asks for authenticated calls to such keys.

### A4-R04: Unique identity per device

- One identity per vehicle only, not per ECU: [S19](../../studies.md#s19), [S43](../../studies.md#s43).
- Derived from a hardware property: [S17](../../studies.md#s17).
- A key shared by all devices of a tier: [S32](../../studies.md#s32).
- No device identity: [S04](../../studies.md#s04), [S13](../../studies.md#s13).
- No credential specified for devices: [S28](../../studies.md#s28), which keeps update records per device [review inference].

### A4-R05: Proof of possession before release

- Not met by [S19](../../studies.md#s19) and, by its protocol steps, [S18](../../studies.md#s18). Only the origin authenticates to the vehicle, although both studies claim more [review inference].
- [S17](../../studies.md#s17) uses a static device proof that can be replayed.
- [S43](../../studies.md#s43) holds a download request until the vehicle is verified as registered, §6(i) [this review's reading].
- Supported by the secondary study [S27](../../studies.md#s27), which requires mutual TLS with a certificate per vehicle before any payload is sent.

### A4-R07: Fresh exchanges

[S17](../../studies.md#s17) and [S32](../../studies.md#s32) have no freshness. [S13](../../studies.md#s13) names freshness of the package as a required property, but gives no mechanism for an authentication exchange. The credential presentation of [S19](../../studies.md#s19) shows and describes no nonce.

### A4-R08: Replaceable credentials

The limits that [S18](../../studies.md#s18) itself states for remote renewal are listed in [gaps.md](gaps.md#limitations-and-future-work-stated-by-the-studies).

### A4-R09: Controlled requests for new credentials

[S18](../../studies.md#s18) uses a token held by the user, with an issuance limit that is not given as a number.

### A4-R10: Revocable devices and credentials

- [S16](../../studies.md#s16) keeps a quarantined and a revoked status for each device.
- [S25](../../studies.md#s25) has a policy counter. This is partial, because it revokes authorizations for a software state and not a device credential.
- [S19](../../studies.md#s19) keeps a status list at the issuer. No check on the vehicle side is described.
- [S28](../../studies.md#s28) keeps a registry of group keys that is enforced at the edge server.

### A4-R13: Identity bound to hardware

- [S16](../../studies.md#s16) quarantines a device whose fingerprint does not match at re-enrollment. At authentication it checks again, but against a hash that the device reports itself. That check only adds to a score: a valid signature and a fresh counter reach the trust threshold without it, so a drift failure alone does not block.
- [S21](../../studies.md#s21) checks the fingerprint at enrollment only.
- [S17](../../studies.md#s17) keeps the reference data on public storage, reuses the same challenges and needs an exact match.

### A4-R14: Firmware only for the intended device

- Met by design: [S38](../../studies.md#s38), whose enclave checks the list of permitted ECUs.
- Partial: [S21](../../studies.md#s21), whose gateway selects the target ECUs and continues only if the request is "reasonable", a rule the study does not define. Otherwise it raises an alarm to the owner.
- Possible side path: the plaintext topics of [S28](../../studies.md#s28), for which no access control is described [review inference], and the download of [S17](../../studies.md#s17) from public storage, which is drawn after validation but which no step enforces (reading of the figures).
- [S19](../../studies.md#s19) claims access rights in the vehicle credential but does not enforce them on the device.

### A4-R18: Tamper-evident identity log

[S16](../../studies.md#s16) claims "immutable" logs (Table V) without a mechanism. [S18](../../studies.md#s18) logs the use of tokens in an HSM. [S28](../../studies.md#s28) records key events on a ledger.

### A4-R21: Trusted time

[S18](../../studies.md#s18) and [S21](../../studies.md#s21) give no threshold value. [S16](../../studies.md#s16) uses 120 s, and checks a device timestamp only when one is provided.

### A4-R22: Protected provisioning

- Assumed to take place in a trusted factory or plant: [S25](../../studies.md#s25), [S26](../../studies.md#s26).
- Keys passed through the gateway at manufacture: [S18](../../studies.md#s18).
- Written by the manufacturer, with a method that is not detailed: [S38](../../studies.md#s38).
- Private keys generated at the OEM and delivered to the ECU: [S21](../../studies.md#s21).

### A4-R23: Origin verified by the device itself

- **Signature checked on the device:** [S28](../../studies.md#s28) (the source of the verification key is not stated).
- **Authentication tag under a key that the server derives from a master secret:** [S18](../../studies.md#s18) (independent of the gateway on the update path only).
- **Tag under a key issued by an in-vehicle anchor, which is therefore trusted:** [S21](../../studies.md#s21) (gateway), [S26](../../studies.md#s26) (TPM).
- **Tag under a key shared with the cloud:** [S13](../../studies.md#s13).
- **Decryption with an unkeyed hash and no tag:** [S38](../../studies.md#s38).
- **Reference value taken from a ledger or registry, with no stated binding to the issuer:** [S19](../../studies.md#s19), [S43](../../studies.md#s43). [S04](../../studies.md#s04) may compare an on-chain hash on the device ("can use", §1) [review inference: no issuer binding].
- **Image not verified at the ECU:** [S25](../../studies.md#s25) (future work), [S16](../../studies.md#s16), [S17](../../studies.md#s17), [S32](../../studies.md#s32).
- **Support from secondary studies:** [S27](../../studies.md#s27) (design; its update manager is an orchestration component that is not said to run on the target ECU) and [S37](../../studies.md#s37) §III, whose §IV-C notes that end nodes without validation may be compromised. [S08](../../studies.md#s08) checks the signature at the telematics unit, not at the end ECU (design section, Table 2).

### A4-R24: No outsider holds the device keys

- Met by [S26](../../studies.md#s26), which keeps the secrets of each ECU only in the ECU and in the TPM of the vehicle.
- Met by [S16](../../studies.md#s16), whose device generates its key pair locally and registers only the public key. The key is held in software.
- Held or derivable by an authority: [S21](../../studies.md#s21) (keys generated at the OEM), [S18](../../studies.md#s18) (derived from a server master secret), [S13](../../studies.md#s13) (a suggested option: matching generators on both ends [review inference: fleet-wide]) and [S43](../../studies.md#s43) (assigned at manufacture).

### A4-R25: Revocation checked on the device

No primary study describes this check on the device:

- [S28](../../studies.md#s28) revokes only the group key, at the edge server.
- [S19](../../studies.md#s19) revokes at the issuer. It does not say whether the vehicle checks the revocation status of the OEM's credential, and nothing checks the vehicle's own credential.
- [S21](../../studies.md#s21) claims revocation without a mechanism.

### A4-R26: Authenticated owner consent

- [S13](../../studies.md#s13): consent on a phone paired over Bluetooth. Critical updates cannot be declined. The description authenticates neither the consent channel nor the administrator's classification.
- [S26](../../studies.md#s26): the owner's confirmation is the signed answer of one component. It is trusted rather than attested.
- [S21](../../studies.md#s21): the update starts only after the owner agrees, with no mechanism.

### A4-R27: Authenticated reports before blocking

[S43](../../studies.md#s43) describes no authentication of the alert, although it says that the manager verifies it.

## How the requirements fit together

Overall, the stage converges on a layered view of authorization. A unique credential for each device ([A4-R04](#a4-r04) to [A4-R06](#a4-r06)) must be paired with freshness ([A4-R07](#a4-r07)), with revocation ([A4-R10](#a4-r10), [A4-R25](#a4-r25)), and with key custody that keeps device secrets in hardware and away from central authorities ([A4-R02](#a4-r02), [A4-R24](#a4-r24)).

The studies diverge on where the decision is taken:

| Where the decision is taken | Studies |
| --- | --- |
| A TPM in the vehicle | [S25](../../studies.md#s25), [S26](../../studies.md#s26) |
| The ECU | [S18](../../studies.md#s18) |
| The gateway | [S21](../../studies.md#s21) |
| A score computed by a server | [S16](../../studies.md#s16) |
| An enclave (an isolated part of the server's processor) | [S38](../../studies.md#s38) |
| An edge server | [S28](../../studies.md#s28) |
| The registry of the OEM | [S43](../../studies.md#s43) |
| The administrator of the OEM | [S13](../../studies.md#s13) |
| Tier managers | [S32](../../studies.md#s32) |
| A contract or a ledger lookup | [S04](../../studies.md#s04), [S17](../../studies.md#s17), [S19](../../studies.md#s19) |

Several studies change the authorization state over time. [S25](../../studies.md#s25) and [S26](../../studies.md#s26) invalidate policies through a counter, [S16](../../studies.md#s16) keeps quarantined and revoked statuses, [S19](../../studies.md#s19) and [S28](../../studies.md#s28) revoke credentials or the group key, [S18](../../studies.md#s18) replaces ECU keys, [S43](../../studies.md#s43) blocks sessions and regions, and [S32](../../studies.md#s32) names a transaction that removes devices. None specifies what happens when the authority is unavailable ([A4-R20](#a4-r20)), apart from the drive state of [S25](../../studies.md#s25), which is inhibited by default.

### Why the model asks to fail closed

To fail closed means to refuse when a check cannot be made. [A4-R20](#a4-r20) rests on two observations.

First, connectivity is a real constraint. [S38](../../studies.md#s38) notes that connections between vehicle and server "may be of very short duration" (§1) and, after detecting a man-in-the-middle, lets the ECU repeat the request several times before aborting (§4.2). [S16](../../studies.md#s16) cites the delays of low-power networks and recommends nonce expiry, backoff and session resumption.

Second, no primary study describes what happens when the authorization or attestation service itself is unreachable:

- [S25](../../studies.md#s25) keeps the vehicle in a safe state that inhibits driving, by default, until attestation succeeds (§3.2). This is a gate that fails closed inside the vehicle, but it does not address an unreachable backend.
- [S43](../../studies.md#s43) defines waiting and canceled request states when no node is available (Fig. 5), but for load rather than for an unreachable authority.
- [S26](../../studies.md#s26) runs the installation authorization offline in the vehicle once the policy has arrived.
