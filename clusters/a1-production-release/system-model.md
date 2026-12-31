# System model

This file describes what the stage consists of before any threat is considered (research question RQ2): what it depends on, who may do what, where data enters and leaves, what has to be protected, and where trust changes. The same identifiers appear in the [data-flow diagrams](diagrams.md), which also define the elements (E, P, DS) and the data flows ([F1](diagrams.md#f1) to [F23](diagrams.md#f23)). [Back to the stage overview](README.md).

**Abbreviations.** CI/CD: continuous integration and continuous delivery, the automated chain that builds and publishes software. PKI: public key infrastructure, the system that issues and vouches for certificates. SBOM: software bill of materials, the list of components inside a piece of software. OEM: original equipment manufacturer, here the vehicle maker.

**Scope.** The system runs from a source commit to the publication of a signed, logged and assessed release, and includes the checks of its assessment status after release. Transport, the checks on the device and installation belong to other stages. The model is a reference decomposition built from the six primary studies ([S03](../../studies.md#s03), [S05](../../studies.md#s05), [S09](../../studies.md#s09), [S10](../../studies.md#s10), [S12](../../studies.md#s12), [S14](../../studies.md#s14)). It does not describe one product, and no study contains all of its parts.

## External dependencies

Parts that the stage relies on but does not control.

| ID | Dependency | What the primary studies assume about it | Studies |
| --- | --- | --- | --- |
| <a id="ed1"></a>ED1 | Independent assessment service and its assessment repository | Trusted to assess packages correctly and to sign the results | [S03](../../studies.md#s03) |
| <a id="ed2"></a>ED2 | Certificate-status service | Trusted to report revocation correctly and to be reachable when queried | [S03](../../studies.md#s03) (§III-C, §IV) |
| <a id="ed3"></a>ED3 | Hosted CI/CD runner and platform secret store | Operate correctly and are not compromised; the key is readable only through the signing step | [S10](../../studies.md#s10) (§3.2); [S03](../../studies.md#s03) (approved CI/CD tools) |
| <a id="ed4"></a>ED4 | Log or ledger operator (centralized log service, or permissioned ledger network with its query gateway) | Records every submitted statement and keeps it append-only, as long as auditors check it; auditors and monitors behave as expected; a ledger gateway is a single point of trust | [S09](../../studies.md#s09) (§III-A to §III-C, §IV); [S14](../../studies.md#s14) (ledger nodes trust each other, §III) |
| <a id="ed5"></a>ED5 | Public vulnerability sources | Announce new vulnerabilities in open-source and third-party components | [S03](../../studies.md#s03) |

## Trust levels

| ID | Name | What this party may do | Studies |
| --- | --- | --- | --- |
| <a id="tl1"></a>TL1 | Developer or integrator (release owner) | Writes source, decides to release, gives final approval, receives alerts, triggers revocation and key rotation | [S03](../../studies.md#s03), [S09](../../studies.md#s09), [S10](../../studies.md#s10), [S12](../../studies.md#s12) |
| <a id="tl2"></a>TL2 | Build pipeline (automated) | Builds the artifact and, where signing is automated, calls the signing step with the key released to that step only | [S03](../../studies.md#s03), [S10](../../studies.md#s10) |
| <a id="tl3"></a>TL3 | Release signer | Holds the signing key and signs manifests, packages or the tree root | [S05](../../studies.md#s05), [S09](../../studies.md#s09), [S10](../../studies.md#s10), [S12](../../studies.md#s12) |
| <a id="tl4"></a>TL4 | Independent assessor | Assesses packages, signs assessment results, revokes their certificates | [S03](../../studies.md#s03) |
| <a id="tl5"></a>TL5 | Log operator | Appends statements to the log and issues signed proofs of inclusion | [S09](../../studies.md#s09) |
| <a id="tl6"></a>TL6 | Log monitor or auditor | Reads the log, checks its consistency, alerts the publisher | [S09](../../studies.md#s09) |
| <a id="tl7"></a>TL7 | Release gate operator | Validates assessment status, integrity and completeness before a release is stored or deployed | [S03](../../studies.md#s03), [S14](../../studies.md#s14) |
| <a id="tl8"></a>TL8 | Distribution operator | Stores and serves the release; compromisable in [S09](../../studies.md#s09), trusted in [S10](../../studies.md#s10) and [S14](../../studies.md#s14) | S09, S10; [S03](../../studies.md#s03), [S12](../../studies.md#s12), S14 |
| <a id="tl9"></a>TL9 | Third-party supplier | Supplies source components or modules that enter the release | [S03](../../studies.md#s03), [S05](../../studies.md#s05) |
| <a id="tl10"></a>TL10 | Unauthorized party holding a stolen key | Signs and serves malicious firmware as the publisher; has no legitimate access | [S09](../../studies.md#s09) (§II-B) |

## Entry points

| ID | Name | Description | Who may use it |
| --- | --- | --- | --- |
| <a id="ep1"></a>EP1 | Source commit | A change is committed to the source repository | [TL1](#tl1) |
| <a id="ep1-1"></a>EP1.1 | Automatic pipeline trigger | A push to the designated branch starts build, signing and upload with no human approval ([S10](../../studies.md#s10)) | [TL1](#tl1) (and any party able to push) |
| <a id="ep2"></a>EP2 | Component and module intake | Third-party components or supplier modules enter the repository | [TL9](#tl9) |
| <a id="ep3"></a>EP3 | Signing request | The built binary and the key reach the signing step | [TL2](#tl2), [TL3](#tl3) |
| <a id="ep4"></a>EP4 | Assessment-result intake | A signed assessment result and its certificate are stored | [TL4](#tl4) |
| <a id="ep5"></a>EP5 | Log submission | A signed statement is submitted to the log | [TL3](#tl3), [TL5](#tl5) |
| <a id="ep6"></a>EP6 | Hand-over to distribution | The approved release is handed to the distribution server | [TL7](#tl7), [TL8](#tl8) |
| <a id="ep7"></a>EP7 | Vulnerability announcement intake | A newly found vulnerability reaches the assessor | [TL4](#tl4) (source: [ED5](#ed5)) |
| <a id="ep8"></a>EP8 | Revocation and key-rotation command | The release owner revokes a release or rotates the signing key | [TL1](#tl1) |

Not every threat enters through one of these points. Threats that start from a foothold inside the pipeline, from a stolen key or from a compromised server or monitor ([T3](threats.md#t3), [T4](threats.md#t4), [T7](threats.md#t7), [T8](threats.md#t8), [T12](threats.md#t12)) name none.

## Exit points

| ID | Name | Data that leaves | Who receives it |
| --- | --- | --- | --- |
| <a id="xp1"></a>XP1 | Release bundle to the device fleet | Artifact, signed manifest, proof of inclusion | [TL8](#tl8) (serves it); devices (other stage) |
| <a id="xp2"></a>XP2 | Alerts and notifications | Alert that a statement appears under the publisher's identity; notice that a deployed release is no longer valid | [TL1](#tl1) |
| <a id="xp3"></a>XP3 | Verification key to devices | Published verification key or trust anchor | Devices (other stage) |
| <a id="xp4"></a>XP4 | Package for assessment | The package, for assessment | [TL4](#tl4) |
| <a id="xp5"></a>XP5 | Publisher's verification download | What the distribution server returns when the publisher checks | [TL1](#tl1) |
| <a id="xp6"></a>XP6 | Log entries to monitors | New statements in the log | [TL6](#tl6) |

## Assets

Ten of the eleven assets are the target of at least one threat. [AS06](#as06) is not: the primary studies depend on the trust anchor, but none names an attack on it at release.

| ID | Asset | Security objective | Why it matters | Who has access | Threats |
| --- | --- | --- | --- | --- | --- |
| <a id="as01"></a>AS01 | Source code, repositories and incorporated third-party components | Integrity; authorized modification; access control; assurance concerning known vulnerabilities in first-party and third-party code | Unauthorized modification can introduce malicious behavior before the package is signed, and the manipulated source propagates to every downstream signed artifact. Incorporated components may carry upstream vulnerabilities into the final result. | [TL1](#tl1), [TL2](#tl2), [TL9](#tl9) | [T1](threats.md#t1), [T2](threats.md#t2) |
| <a id="as02"></a>AS02 | Build and CI/CD environment | Integrity; authenticity of the build process | A compromised build environment lets a malicious binary be legitimately signed and distributed. | [TL1](#tl1), [TL2](#tl2) | [T3](threats.md#t3) |
| <a id="as03"></a>AS03 | Release signing keys (publisher and assessment-service signing keys) | Confidentiality; integrity; availability; authorized use; appropriate lifetime; controlled replacement or revocation | A stolen or misused key lets an attacker produce malicious artifacts that verify as genuine. This is the primary scenario motivating [S09](../../studies.md#s09). Revocation and rotation depend on these keys. | [TL2](#tl2), [TL3](#tl3), [TL4](#tl4) | [T4](threats.md#t4), [T5](threats.md#t5), [T7](threats.md#t7), [T8](threats.md#t8), [T9](threats.md#t9), [T15](threats.md#t15) |
| <a id="as04"></a>AS04 | Release metadata (manifest and other signed release information) | Integrity; authenticity; freshness; correct association with the corresponding release | Devices decide whether to proceed after checking that the release package matches its metadata. A valid signature on unrelated metadata is insufficient, and an authentic signature does not establish legitimate approval if the key is compromised. | [TL3](#tl3), [TL5](#tl5), [TL6](#tl6), [TL7](#tl7), [TL8](#tl8) | [T5](threats.md#t5), [T14](threats.md#t14) |
| <a id="as05"></a>AS05 | Firmware, update package artifacts and installed software | Integrity; authenticity; update assurance | Tampered or substituted artifacts directly deliver malicious code. A legitimate but outdated package can leave the system vulnerable. | [TL2](#tl2), [TL3](#tl3), [TL4](#tl4), [TL7](#tl7), [TL8](#tl8) | [T2](threats.md#t2), [T3](threats.md#t3), [T7](threats.md#t7), [T8](threats.md#t8), [T9](threats.md#t9), [T11](threats.md#t11), [T13](threats.md#t13), [T14](threats.md#t14) |
| <a id="as06"></a>AS06 | Trust anchors and public verification credentials (PKI, root certificate, embedded public key, hardware trust anchor) | Authenticity; integrity; validity; trusted identity binding | All signature verification depends on the correct anchor. If an attacker can replace it, every later check is meaningless. | [TL1](#tl1), [TL3](#tl3) | None |
| <a id="as07"></a>AS07 | Transparency log and history of signed release statements | Integrity (append-only); consistency across views; verifiable inclusion; availability | A misbehaving log can equivocate or issue proofs without recording entries. This would void the detection guarantee for key compromise. | [TL3](#tl3), [TL5](#tl5), [TL6](#tl6) | [T6](threats.md#t6), [T9](threats.md#t9), [T10](threats.md#t10) |
| <a id="as08"></a>AS08 | Vulnerability assessment results and certificates | Authenticity; integrity; freshness and up-to-date status; correct package association; revocability | Deployment and mitigation decisions depend on these results, and they carry the claim that software is vulnerability-free. A stale or forged result gives false assurance, even if its signature still verifies. Revocation triggers post-deployment response. | [TL1](#tl1), [TL4](#tl4), [TL7](#tl7) | [T11](threats.md#t11), [T13](threats.md#t13) |
| <a id="as09"></a>AS09 | Update distribution and management infrastructure (firmware server, update server, repository) | Availability; integrity; authorized access and operation; authenticity of origin | Compromise or unavailability can interrupt delivery, prevent security fixes from reaching devices, permit artifact replacement or split views, or alter update selection and processing. | [TL7](#tl7), [TL8](#tl8) | [T7](threats.md#t7), [T8](threats.md#t8), [T9](threats.md#t9) |
| <a id="as10"></a>AS10 | Release and audit records (who signed, approved or published what) | Integrity; non-repudiation; traceability; availability for forensics | These records show who released what and when. They support corrective action and forensic reconstruction. If tampered with, a compromise can go unnoticed. | [TL1](#tl1), [TL3](#tl3), [TL7](#tl7) | [T6](threats.md#t6), [T15](threats.md#t15) |
| <a id="as11"></a>AS11 | Monitoring and notification channel | Availability; integrity of alerts; timeliness | It turns detection into action. If it fails or is delayed, the publisher or integrator never learns of unauthorized signing or revoked assessments. | [TL1](#tl1), [TL6](#tl6) | [T12](threats.md#t12) |

## Trust boundaries

A trust boundary separates parts that do not trust each other to the same degree. Sixteen of the 23 data flows cross at least one.

| ID | Boundary | Inside | Outside | Flows that cross it | Primary studies that place it |
| --- | --- | --- | --- | --- | --- |
| <a id="tb1"></a>TB1 | Release authority | [E1](diagrams.md#e1), [DS1](diagrams.md#ds1), [P1](diagrams.md#p1), [P2](diagrams.md#p2), [DS2](diagrams.md#ds2), [P4](diagrams.md#p4), [P5](diagrams.md#p5), [DS5](diagrams.md#ds5) | Suppliers, assessor, log, monitors, distribution, devices | [F2](diagrams.md#f2) ([EP2](#ep2)), [F6](diagrams.md#f6) ([XP4](#xp4)), [F9](diagrams.md#f9), [F11](diagrams.md#f11) ([EP5](#ep5)), [F13](diagrams.md#f13), [F18](diagrams.md#f18), [F14](diagrams.md#f14) ([EP6](#ep6)), [F17](diagrams.md#f17) ([XP2](#xp2)), [F20](diagrams.md#f20) ([XP5](#xp5)) | [S03](../../studies.md#s03), [S05](../../studies.md#s05), [S09](../../studies.md#s09), [S10](../../studies.md#s10), [S12](../../studies.md#s12), [S14](../../studies.md#s14) (each trusts its release authority) |
| <a id="tb2"></a>TB2 | Signing zone (nested in [TB1](#tb1)) | [P2](diagrams.md#p2), [DS2](diagrams.md#ds2) | Rest of TB1 and everything else | [F4](diagrams.md#f4) ([EP3](#ep3)), [F6](diagrams.md#f6), [F9](diagrams.md#f9), [F11](diagrams.md#f11) ([EP5](#ep5)), [F12](diagrams.md#f12), [F21](diagrams.md#f21) ([EP8](#ep8)) ([F5](diagrams.md#f5) stays inside) | [S10](../../studies.md#s10) in part (key released to the signing step only, §3.5; build and signing share one trusted runner, so the separate zone is this review's decomposition) |
| <a id="tb3"></a>TB3 | External assessor | [E3](diagrams.md#e3), [DS3](diagrams.md#ds3), [ED2](#ed2) | Everything else | [F6](diagrams.md#f6) ([XP4](#xp4)), [F8](diagrams.md#f8) ([EP7](#ep7)), [F13](diagrams.md#f13), [F18](diagrams.md#f18) ([F7](diagrams.md#f7) stays inside) | [S03](../../studies.md#s03) |
| <a id="tb4"></a>TB4 | Log operator | [P3](diagrams.md#p3), [DS4](diagrams.md#ds4) | Everything else | [F9](diagrams.md#f9), [F11](diagrams.md#f11) ([EP5](#ep5)), [F16](diagrams.md#f16) ([XP6](#xp6)) ([F10](diagrams.md#f10) stays inside) | [S09](../../studies.md#s09) (§III-A, §III-C) |
| <a id="tb5"></a>TB5 | Distribution | [P6](diagrams.md#p6) | Everything else | [F14](diagrams.md#f14) ([EP6](#ep6)), [F20](diagrams.md#f20) ([XP5](#xp5)), [F22](diagrams.md#f22) ([XP1](#xp1)) | [S09](../../studies.md#s09) (§II-B), [S03](../../studies.md#s03) (the code repository is also the distribution endpoint) |
| <a id="tb6"></a>TB6 | Stage edge | The whole stage | Transport, device checks and installation (other stages) | [F22](diagrams.md#f22) ([XP1](#xp1)), [F23](diagrams.md#f23) ([XP3](#xp3)) | None: a scope boundary of this review |

[E2](diagrams.md#e2), [E4](diagrams.md#e4) and [E5](diagrams.md#e5) are outside all boundaries. What each boundary says about trust:

- **[TB1](#tb1), release authority.** Every primary study trusts the authority itself, but [S09](../../studies.md#s09) treats the signing key inside it as stealable. The source and build threats inside it ([T1](threats.md#t1), [T3](threats.md#t3)) have no mitigation.
- **[TB2](#tb2), signing zone.** It is nested in [TB1](#tb1). The key stays inside it: [F5](diagrams.md#f5) releases it to the signing step only.
- **[TB3](#tb3), external assessor.** Trusted by the study that uses it.
- **[TB4](#tb4), log operator.** Not trusted by itself: its behavior is checked by [E4](diagrams.md#e4).
- **[TB5](#tb5), distribution.** Can be compromised in [S09](../../studies.md#s09).
- **[TB6](#tb6), stage edge.** It only marks where this stage ends.

### How the studies differ in what they trust

Every primary study puts the release authority inside its trust boundary. They differ in which supporting services they also trust, and in whether anything watches the signer:

1. **Signer trusted, with no independent watcher.** In [S05](../../studies.md#s05), the OEM repository builds and signs the release, with no attacker model. [S14](../../studies.md#s14) checks each submission at a registration node, but assumes that all nodes trust each other and leaves an attacker in the storage node to future work. [S12](../../studies.md#s12) lets any allowlisted developer sign, and leaves the governance of the allowlist and of developer identities off-chain.
2. **Signing pipeline trusted, delivery path untrusted.** [S10](../../studies.md#s10) trusts the CI/CD runner, its secret store, the bootloader, the public key provisioned on the device and the official update server, and models only a network attacker. Compromise of the signing key or of the pipeline is outside its threat model.
3. **Third parties gate or watch the release, and are themselves trusted.** [S03](../../studies.md#s03) relies on the assessment service, its assessment repository, the integrator, the certificate-status responder and its own update server. Packages come from the code repository, which is also the distribution endpoint, but the device checks them against the metadata of the update server (§III-B step 7). [S09](../../studies.md#s09) treats the signing key and the firmware server as compromisable, but trusts the auditors and monitors of the log and the notification channel.

No primary study places the source repository, the build environment or the record store outside its trust boundary. [S03](../../studies.md#s03) requires approved CI/CD tools so that the build can be monitored, and [S10](../../studies.md#s10) recommends protected branches, reproducible builds, provenance and audit logging; neither builds any of them. This is why the threats to them stay unmitigated (see [the gaps](gaps.md#gaps)).
