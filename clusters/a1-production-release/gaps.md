# Gaps

This file compares how the six primary studies protect a release, and what they leave open (research question RQ5). [Back to the stage overview](README.md).

**Abbreviations.** CI/CD: continuous integration and continuous delivery, the automated chain that builds and publishes software. ECU: electronic control unit, one of the computers of a vehicle. OEM: original equipment manufacturer, here the vehicle maker. SBOM: software bill of materials, the list of components inside a piece of software. A/B: two copies of the system storage, one active and one inactive. ESP32: a low-cost microcontroller. IPFS: InterPlanetary File System, a distributed file store. PBFT: Practical Byzantine Fault Tolerance, a way for a group of nodes to agree even if some misbehave. TLS: Transport Layer Security, the usual protection of internet connections. MQTT: a lightweight messaging protocol for devices. A Merkle tree combines many hashes into one root value.

"No primary study" means none of [S03](../../studies.md#s03), [S05](../../studies.md#s05), [S09](../../studies.md#s09), [S10](../../studies.md#s10), [S12](../../studies.md#s12) and [S14](../../studies.md#s14).

## Comparison of the key mechanisms

| Study | Approach | Main guarantee | Threats best covered | Key assumptions |
| --- | --- | --- | --- | --- |
| [S09](../../studies.md#s09) | Append-only transparency registry with proof of inclusion; auditors and monitors | A stolen key or covert release is detectable, with recovery driven by the publisher | [T4](threats.md#t4), [T6](threats.md#t6), [T7](threats.md#t7), [T8](threats.md#t8), [T9](threats.md#t9) (detection) | Honest auditors and monitors |
| [S03](../../studies.md#s03) | Third-party assessment service, certificate revocation, A/B fallback | Post-deployment vulnerabilities trigger revocation, notification and a pre-set mitigation | [T11](threats.md#t11), [T2](threats.md#t2), [T13](threats.md#t13) (assessment result only) | Trusted assessment service, assessment repository, integrator, certificate-status responder and update server; approved CI/CD tools |
| [S10](../../studies.md#s10) | CI/CD-automated signing with a repository-held key | On-device hash, signature and version checks plus TLS; artifacts bound to a commit, no per-release key handling | [T4](threats.md#t4) in part (reduces key exposure; stolen key and runner compromise out of scope) | Network-only attacker; trusted runner, secret store and bootloader |
| [S05](../../studies.md#s05) | OEM repository builds a Merkle tree over the modules of a release and signs its root with the key assigned to the target ECU; product-line coupling metrics split the tree into subtrees | The ECU verifies every module of a multi-supplier release against one signed root | [T1](threats.md#t1) is named (a malicious provider) but not mitigated: the scheme protects the signed release, and the signer is trusted | OEM repository fully trusted; no attacker model; key setup out of scope (§6) |
| [S12](../../studies.md#s12) | Ring-signed release with its Merkle root on an Ethereum-compatible ledger; allowlist of developers and distribution servers | Devices learn that some allowlisted developer signed, not which one; only pre-approved server accounts can push updates | [T7](threats.md#t7) in part (an unapproved server cannot record an update); [T5](threats.md#t5) and [T15](threats.md#t15) in part | No attacker model; developer key storage, ring membership rules and revocation not described; identity governance left off-chain (§5.4) |
| [S14](../../studies.md#s14) | Consortium blockchain with author, registration, store and tracker nodes; manifest and SBOM on-chain, image in IPFS | A registration node checks the image (signature or hash) and the completeness of manifest and SBOM before storage; the SBOM is meant to identify affected devices when a component vulnerability appears | [T11](threats.md#t11) (detects), [T2](threats.md#t2) (after the fact), [T14](threats.md#t14) (conceptual) | All nodes trust each other; PBFT consensus; who runs the registration node, and under what policy, is not specified; an attacker in the store node is future work |

## What each study provides

**Where it acts, how it handles keys, and which log it uses**

| Study | Part of the supply chain covered | Key storage and revocation | Log or ledger |
| --- | --- | --- | --- |
| [S09](../../studies.md#s09) | Sign, store, distribute and install (device verification). | Publisher key custody is not reported. Recovery after detection: the publisher may revoke the firmware, publish an alert or rotate signing keys (§III-A). No automated revocation. | Two variants: centralized Merkle-tree log (Certificate-Transparency style) and permissioned blockchain. |
| [S03](../../studies.md#s03) | Build (approved CI/CD tools), assess (assessment service), sign (the assessment service signs results), distribute, install, post-deployment. The source step is covered only in part (role of the code repository). | Key storage is not reported. The assessment service revokes the certificate behind an assessment result, and the update server checks status through a certificate-status service (§III-C, §III-E, §IV). | None. |
| [S10](../../studies.md#s10) | Build, sign, distribute, install (CI/CD pipeline). | The key is generated offline and provisioned manually as an encrypted repository secret (§3.5, §3.6). Revocation and dynamic key rotation are not implemented; a transitional update signed with the existing key is described as a way to replace it (§3.5). | None. |
| [S05](../../studies.md#s05) | Sign (OEM repository) and install (ECU verification). | One signing key per target ECU; key setup is "beyond the scope of this study" (§6). No revocation. | None. |
| [S12](../../studies.md#s12) | Develop, sign (ring signature), store (distribution server) and distribute (ledger record). | Not described: no key storage, ring membership rules or revocation. | Ethereum-compatible ledger recording the Merkle root and ring signature (§3.5.1). |
| [S14](../../studies.md#s14) | Produce, register (verification), store (IPFS) and track (version). | Not described; author signing is invoked as desirable but is not a step of the procedure (§IV). | Private or consortium blockchain (PBFT) holding manifest and SBOM. |

**What record it leaves**

| Study | Proof of inclusion, or equivalent | Monitoring and notification | Records for a later investigation |
| --- | --- | --- | --- |
| [S09](../../studies.md#s09) | The centralized log returns a signed JSON proof of approximately 3,880 bytes. It is initially a promise, and entries appeared about 12 minutes after submission. Ledger entries were committed in approximately 4 seconds. Ledger inclusion cannot be verified offline and needs a gateway query. | A custom monitor for the centralized log (queries certificates by subject and issuer) and a custom ledger monitor (checks each new record against the publisher's identifier). Both detect matching entries; notifying the publisher is part of the design (§III) and not described as implemented. | The registry gives a public, immutable record of every release signing. Forensics of installation are not reported. |
| [S03](../../studies.md#s03) | A signed assessment result with its certificate, validated by the update server (step 5). The device matches package identifiers (hash, certificate, signature) against the update server's metadata (step 7). | The update server audits new assessment results and certificate status, and notifies the integrator, with SMTP or webhook given as an example (§III-C, steps 4'-6'). It fetches assessment results and queries certificate status (§IV, Fig. 3). | The update server keeps an update-status table. Devices store status in persistent memory and report it. |
| [S10](../../studies.md#s10) | A signed manifest (version, hash, signature; §3.3, §4.2.5) and a commit-bound version string (§4.2.2, Table 7). | The update server publishes update notifications to devices over MQTT with TLS; a separate web client shows update status to operators. No alerting to publishers (§3.1). | Commit and build traceability (Table 7). Audit logging is recommended only (§3.2). |
| [S05](../../studies.md#s05) | Signed Merkle root plus each module's authentication path (§4). | None. | Not reported. |
| [S12](../../studies.md#s12) | The ledger record of the Merkle root and ring signature; chunks verified against the Merkle root. | None. | The ledger keeps a record of each release, but ring anonymity hides which developer signed. |
| [S14](../../studies.md#s14) | On-chain manifest and SBOM; no device-side verification described. | The tracker node compares device versions with the latest on-chain version (§III-B). | The on-chain SBOM is meant to trace affected devices (conceptual). |

## Gaps

### Threats without a mitigation

- **Monitoring and notification are trusted, not hardened ([T12](threats.md#t12)).** The detection guarantee of [S09](../../studies.md#s09) depends on its monitors and notification services behaving correctly, and S09 leaves their robustness to future work (§VI). It argues that monitoring is more robust on a ledger, where any party can follow the records (§III-C), but it does not evaluate this, and no primary study protects the alert to the publisher.
- **The steps before signing are unprotected ([T1](threats.md#t1), [T3](threats.md#t3)).** No primary study mitigates the manipulation of source code (T1) or a compromise of the build or CI/CD environment (T3); [M10](mitigations.md#m10) only supports an investigation afterwards. [S03](../../studies.md#s03) requires approved CI/CD tooling ([A1-R09](requirements.md#a1-r09)) without giving a mechanism, and [S10](../../studies.md#s10) places compromise of the runner and of the signing key out of scope. In S10 every push to the release branch is signed automatically, and S10 recommends protected branches without building them.
- **Only the signing event is recorded in a way that shows tampering ([AS10](system-model.md#as10), [DS5](diagrams.md#ds5)).** [S09](../../studies.md#s09) logs every signed release statement in an append-only log, and [S12](../../studies.md#s12) and [S14](../../studies.md#s14) put release metadata on a ledger. No primary study protects the other release and audit records, such as who approved a release and on what assessment, and none names tampering with them as a threat. It is therefore a gap (tampering on a data store) and not a listed threat. Only secondary studies raise it: the threat table of [S08](../../studies.md#s08) has attackers erasing or modifying logs to hide tampering, and [S16](../../studies.md#s16) answers insider threat and audit tampering with immutable audit logging.

### Threats answered only in part

- **Misuse by an insider ([T5](threats.md#t5)).** [S12](../../studies.md#s12) restricts signing to an allowlist on the ledger, but an allowlisted insider can still sign.
- **Revocation check for the key that signs releases.** [S03](../../studies.md#s03) checks revocation only for the certificates behind assessment results ([A1-R03](requirements.md#a1-r03)). No primary study describes a check for the key that signs the release itself.
- **A package replaced after approval ([T13](threats.md#t13)).** The release gate re-checks the assessed status, not the package. A replaced package is caught only by the check on the device, in another stage. In addition, the gate of [S03](../../studies.md#s03) leaves the final decision to a human, so the automatic block ([M8](mitigations.md#m8)) is an extension made by this review.
- **Compatibility between supplier modules ([T14](threats.md#t14)).** [S05](../../studies.md#s05) makes the OEM responsible for detecting incompatibilities before release ([A1-R16](requirements.md#a1-r16)) and claims that its verification confirms compatibility (§1), but describes no check that decides it.
- **Accountability of an anonymous signer ([T15](threats.md#t15)).** [S12](../../studies.md#s12) leaves identity verification and process governance off-chain (§5.4), and does not say how a malicious member of the ring is identified.
- **The log works only if devices use it ([T6](threats.md#t6) to [T9](threats.md#t9)).** A stolen key becomes visible in the log only if devices refuse releases without a proof of inclusion. [S09](../../studies.md#s09) describes this check, but did not build it.

### Categories that are thinly covered

For information disclosure, denial of service and elevation of privilege, the primary studies ground only the exposure of the key ([T4](threats.md#t4)), the availability of the monitoring channel, the log and its gateway ([T10](threats.md#t10), [T12](threats.md#t12)), and the cases of automatic signing and of the pipeline ([T1](threats.md#t1), [T3](threats.md#t3)).

Two more are named but not analyzed. [S14](../../studies.md#s14) names denial of service against a centralized update server (§IV), which belongs to distribution and not to this stage. [S09](../../studies.md#s09) notes that a public log lets attackers discover new entries and pick targets (§V), and leaves this to related work.

Two are not covered by any primary study: the disclosure of unreleased source code or firmware as a threat of this stage ([S12](../../studies.md#s12) encrypts packages but names no threat), and the unavailability of the assessment service or the certificate-status service, on which a release gate that blocks by default ([A1-R12](requirements.md#a1-r12)) depends.

### STRIDE gaps by element

These are the **Gap** cells of the [STRIDE table](threats.md#stride-per-element): the category applies to the element, and no primary study names a threat of this stage for it. Three cells are named in passing, as said above: denial of service on [P6](diagrams.md#p6) ([S14](../../studies.md#s14)), and information disclosure on [P3](diagrams.md#p3) and [DS4](diagrams.md#ds4) ([S09](../../studies.md#s09)).

| Category | Elements with a gap |
| --- | --- |
| Spoofing | [E4](diagrams.md#e4), [E5](diagrams.md#e5), [P1](diagrams.md#p1), [P3](diagrams.md#p3), [P4](diagrams.md#p4), [P5](diagrams.md#p5) |
| Tampering | [DS2](diagrams.md#ds2), [DS5](diagrams.md#ds5), [DS6](diagrams.md#ds6), [F5](diagrams.md#f5) to [F10](diagrams.md#f10), [F14](diagrams.md#f14) to [F16](diagrams.md#f16), [F18](diagrams.md#f18), [F21](diagrams.md#f21), [F23](diagrams.md#f23) |
| Repudiation | [E2](diagrams.md#e2), [E3](diagrams.md#e3), [E4](diagrams.md#e4), [E5](diagrams.md#e5), [P1](diagrams.md#p1), [P5](diagrams.md#p5), [P6](diagrams.md#p6) |
| Information disclosure | [P3](diagrams.md#p3), [P4](diagrams.md#p4), [P5](diagrams.md#p5), [P6](diagrams.md#p6), [DS1](diagrams.md#ds1), [DS3](diagrams.md#ds3), [DS4](diagrams.md#ds4), [DS5](diagrams.md#ds5), [DS6](diagrams.md#ds6), [F1](diagrams.md#f1) to [F4](diagrams.md#f4), [F6](diagrams.md#f6) to [F23](diagrams.md#f23) |
| Denial of service | [P1](diagrams.md#p1), [P2](diagrams.md#p2), [P4](diagrams.md#p4), [P6](diagrams.md#p6), [DS1](diagrams.md#ds1), [DS2](diagrams.md#ds2), [DS3](diagrams.md#ds3), [DS4](diagrams.md#ds4), [DS5](diagrams.md#ds5), [DS6](diagrams.md#ds6), [F1](diagrams.md#f1) to [F8](diagrams.md#f8), [F10](diagrams.md#f10), [F12](diagrams.md#f12) to [F16](diagrams.md#f16), [F18](diagrams.md#f18), [F20](diagrams.md#f20) to [F23](diagrams.md#f23) |
| Elevation of privilege | [P3](diagrams.md#p3), [P4](diagrams.md#p4), [P5](diagrams.md#p5), [P6](diagrams.md#p6) |

## Limitations and future work stated by the primary studies

- **[S03](../../studies.md#s03):** formal verification and threat analysis are future work, and the assessment service, device client, fallback and notification were not built (§IV, §V-C, §VI).
- **[S05](../../studies.md#s05):** key setup is out of scope, and the work is "a first theoretical step" (§6, §7).
- **[S09](../../studies.md#s09):** the robustness of monitors is future work; the inclusion promise is not followed up; auditors and the verifier on the device were not built (§IV, §VI).
- **[S10](../../studies.md#s10):** compromise of the signing key or pipeline is outside the threat model; revocation and dynamic rotation are not implemented (§3.2, §3.5).
- **[S12](../../studies.md#s12):** key storage, ring membership rules and revocation are not described, and no attack is evaluated (§5).
- **[S14](../../studies.md#s14):** an attacker in the store node is future work (§V); the format, generation and matching of the SBOM are not described.

## Limits of this model

- The model is derived from published studies. It was not validated against a running system.
- It combines parts of six studies into one reference system. No study describes or trusts the whole of it.
- Six of the 16 secondary studies ([S02](../../studies.md#s02), [S04](../../studies.md#s04), [S15](../../studies.md#s15), [S17](../../studies.md#s17), [S19](../../studies.md#s19), [S28](../../studies.md#s28)) contribute nothing to this stage. The other ten support what a primary study established.
- The attack type vocabulary has no term for [T11](threats.md#t11), [T14](threats.md#t14) and [T15](threats.md#t15).
- Seven data flows cross a trust boundary without a threat, because no primary study names one (see [threats.md](threats.md#stride-per-element)).
