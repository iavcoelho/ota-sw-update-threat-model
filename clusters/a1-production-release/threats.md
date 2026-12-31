# Threats

This file lists the 15 threats of the production and release stage (research question RQ3) and shows which element of the data-flow diagram each one reaches. [Back to the stage overview](README.md).

**Abbreviations.** CI/CD: continuous integration and continuous delivery, the automated chain that builds and publishes software. OSS: open-source software. COTS: commercial off-the-shelf software. SBOM: software bill of materials, the list of components inside a piece of software. DoS: denial of service. IoT: Internet of Things.

## How to read the tables

**Capability** is what the attacker controls: **KEY**, a compromised signing key, an insider or the supply chain; **BACK**, a compromised back end or repository; **NET**, a network adversary on the delivery path; **INT**, a malicious intermediary (broker, gateway, distributor or peer). A fifth capability, **DEV**, a compromised or impersonated device, does not occur in this stage.

**Attack type** uses a vocabulary based on Uptane, an update framework for vehicles. A dash marks a threat that the vocabulary does not cover.

**STRIDE** letters: **S** spoofing, **T** tampering, **R** repudiation, **I** information disclosure, **D** denial of service, **E** elevation of privilege.

**Status** says whether the primary studies propose an answer; the terms are defined with the [status of each threat](mitigations.md#status-of-each-threat). No threat is fully mitigated, and [T1](#t1), [T3](#t3) and [T12](#t12) have no mitigation at all. The label (review inference) marks what this review concluded and no study states.

Two notes on scope:

- [T7](#t7) to [T9](#t9) take place on a server, which is a matter of distribution. They are analyzed here because the asset at stake is the release key and the record of signed statements, and [S09](../../studies.md#s09) is a primary study of this stage.
- [T11](#t11) is a window of exposure and not an action of an attacker. It has no STRIDE letter and is not counted among the 14 attacker threats.

## Threat list

| ID | Step | Threat | Target assets | Capability | Attack type | STRIDE | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="t1"></a>T1 | Source | Manipulation of source code by a supplier or insider, or by any party able to push to a branch that is signed automatically | [AS01](system-model.md#as01) | KEY | arbitrary software | S, T, E | [Not mitigated](mitigations.md#t1-treatment) |
| <a id="t2"></a>T2 | Source | Vulnerable or malicious third-party or OSS component enters the package | [AS01](system-model.md#as01), [AS05](system-model.md#as05) | KEY | arbitrary software | T | [Partially mitigated](mitigations.md#t2-treatment) |
| <a id="t3"></a>T3 | Build | Compromise of the build or CI/CD environment | [AS02](system-model.md#as02), [AS05](system-model.md#as05) | KEY | arbitrary software | T, E | [Not mitigated](mitigations.md#t3-treatment) |
| <a id="t4"></a>T4 | Sign | Theft or extraction of a signing key by an outsider | [AS03](system-model.md#as03) | KEY | arbitrary software | S, I | [Partially mitigated](mitigations.md#t4-treatment) |
| <a id="t5"></a>T5 | Sign | Misuse of legitimate release or signing authority by an insider | [AS03](system-model.md#as03), [AS04](system-model.md#as04) | KEY | arbitrary software | T, R | [Partially mitigated](mitigations.md#t5-treatment) |
| <a id="t6"></a>T6 | Sign | Signing events leave no verifiable record | [AS07](system-model.md#as07), [AS10](system-model.md#as10) | KEY | arbitrary software | R | [Partially mitigated](mitigations.md#t6-treatment) |
| <a id="t7"></a>T7 | Store | Key breach with a fake firmware server | [AS03](system-model.md#as03), [AS05](system-model.md#as05), [AS09](system-model.md#as09) | KEY, NET | spoofing / impersonation; arbitrary software | S | [Partially mitigated](mitigations.md#t7-treatment) |
| <a id="t8"></a>T8 | Store | Key breach with a compromised legitimate firmware server | [AS03](system-model.md#as03), [AS05](system-model.md#as05), [AS09](system-model.md#as09) | KEY, BACK | arbitrary software | T | [Partially mitigated](mitigations.md#t8-treatment) |
| <a id="t9"></a>T9 | Store | Split view: the server shows valid firmware only to the publisher | [AS03](system-model.md#as03), [AS05](system-model.md#as05), [AS07](system-model.md#as07), [AS09](system-model.md#as09) | KEY, BACK | arbitrary software | T | [Partially mitigated](mitigations.md#t9-treatment) |
| <a id="t10"></a>T10 | Log | Log misbehavior (equivocation, unfulfilled inclusion promise, gateway compromise or outage) | [AS07](system-model.md#as07) | BACK, INT | arbitrary software | T, R, D | [Partially mitigated](mitigations.md#t10-treatment) |
| <a id="t11"></a>T11 | Post-deployment | Vulnerability discovered in already certified or deployed software (exposure window, not an attacker action) | [AS05](system-model.md#as05), [AS08](system-model.md#as08) | none | - | - | [Partially mitigated](mitigations.md#t11-treatment) |
| <a id="t12"></a>T12 | Monitoring | Monitor or notification failure and delay | [AS11](system-model.md#as11) | BACK | drop requests / DoS | D, T | [Not mitigated](mitigations.md#t12-treatment) |
| <a id="t13"></a>T13 | Release gate | Package or assessment result changes between approval and release | [AS05](system-model.md#as05), [AS08](system-model.md#as08) | BACK | arbitrary software | T | [Partially mitigated](mitigations.md#t13-treatment) |
| <a id="t14"></a>T14 | Release gate | Release components mismatched, missing or incompatible | [AS04](system-model.md#as04), [AS05](system-model.md#as05) | KEY | - | T | [Partially mitigated](mitigations.md#t14-treatment) |
| <a id="t15"></a>T15 | Sign | Anonymous signer cannot be held to account | [AS03](system-model.md#as03), [AS10](system-model.md#as10) | KEY | - | R | [Partially mitigated](mitigations.md#t15-treatment) |

## Attack path, preconditions and consequence

| Threat | Attack path and preconditions | Consequence |
| --- | --- | --- |
| [T1](#t1) | The attacker manipulates source code or a component, for example as a malicious provider ([S05](../../studies.md#s05) §3), or pushes a change to the branch whose every push triggers build, signing and upload with no human approval ([S10](../../studies.md#s10) §3.3, §3.6; S10 itself recommends protected branches). Precondition: write access to the source or branch, or control of a supplier. | Malicious code enters the software before signing and is then signed and distributed as a genuine release. The effect depends on the code. |
| [T2](#t2) | OSS and COTS programs are combined into deployed software. New OSS vulnerabilities are reported daily ([S03](../../studies.md#s03) §I), so a deployed component may later be shown vulnerable. | Deployed software contains vulnerabilities, and an attack on one device can affect the whole IoT service system. |
| [T3](#t3) | The attacker alters the process that generates the binary, or abuses the runner holding the signing secret. The binary is then legitimately signed. Precondition: a foothold in the pipeline. | A malicious firmware image is legitimately signed and distributed, and devices accept it ([S10](../../studies.md#s10) §3.2). |
| [T4](#t4) | The attacker steals the publisher's or the assessment service's signing key, for example from where it is held or from build logs ([S10](../../studies.md#s10) §3.6 keeps the key out of them), signs malicious firmware or a forged assessment result and deploys it (see [T7](#t7) to [T9](#t9)). Precondition: key access. | Malicious firmware appears as legitimate as genuine releases, undermining the integrity of the whole update process. |
| [T5](#t5) | An insider uses their own role to sign or release software. [S09](../../studies.md#s09) names insider threats as a gap that signatures alone do not close (§I). [S01](../../studies.md#s01) describes insiders leaking keys and releasing software that bypasses testing and validation (§II-B, §II-D), and [S16](../../studies.md#s16) lists insider misuse among the threats it considers (§IV-A). In [S12](../../studies.md#s12) any allowlisted developer can sign. | The release process is manipulated from within, so unauthorized firmware can be signed and installed across the fleet. |
| [T6](#t6) | A signing event, by a legitimate or an illegitimate signer, is not recorded anywhere public. With signatures alone nothing shows that the signing happened ([S09](../../studies.md#s09) §I, §III-A). This is the case for every signing when no log is used; it does harm only together with a stolen key or an insider (review inference). | The signing leaves no auditable trail and cannot be detected or traced. |
| [T7](#t7) | The attacker signs a malicious version and serves it from an unauthorized server. The consumer is tricked into downloading from it ([S09](../../studies.md#s09) §II-B attack 1; how the device is steered is not described). Precondition: the stolen signing key. | The device installs attacker-signed firmware from the unauthorized server. |
| [T8](#t8) | The attacker signs and uploads malicious firmware to the real server, temporarily replacing the valid one. It stays undetected between the publisher's periodic checks. Precondition: the stolen signing key and control of the server ([S09](../../studies.md#s09) §II-B attack 2). | Any device that updates during that window installs the malicious firmware, and the attack goes unnoticed until the publisher's next check. |
| [T9](#t9) | With the stolen signing key and control of the server, the attacker serves valid firmware to the publisher's verification query and attacker-signed firmware to consumers. Precondition: the server can tell the publisher from the consumers ([S09](../../studies.md#s09) §II-B attack 3). | Consumers are persistently compromised while the publisher's verification keeps passing. |
| [T10](#t10) | A centralized log presents different views, or issues a proof for an entry it never includes (the centralized log's proof is initially only a promise of inclusion; in [S09](../../studies.md#s09)'s setup the entry appeared about 12 minutes after submission). In the ledger variant, a compromised or unavailable gateway breaks the client's view (S09 §III-C). Precondition: control of the log or the gateway, or an outage of the gateway (review inference). | The log's detection guarantee is lost for [T4](#t4) and [T6](#t6) to [T9](#t9). |
| [T11](#t11) | A vulnerability is announced after deployment. There is a time window between disclosure and a patched package during which devices run vulnerable software. It is a precondition for exploitation on devices, which happens in another stage. | Previously reliable deployed software is exposed until fallback, notification and patching occur. |
| [T12](#t12) | The monitor is absent or compromised, or alerts are delayed or altered. [S09](../../studies.md#s09) assumes that monitoring services behave as expected (§III-A). It argues that on a ledger any party can monitor independently (§III-C), but does not evaluate this, does not protect the alert to the publisher, and leaves monitor robustness to future work (§VI). | A stolen-key release goes unnoticed, and the publisher cannot revoke it or rotate keys in time. |
| [T13](#t13) | After the release owner decides to deploy, the package or its assessment result is replaced or altered before release. [S03](../../studies.md#s03)'s update server re-checks that the package's assessed reliability is the same as when its deployment was decided, and that the signatures on the assessment results are valid (§III-B step 5). It is not said to check that the package itself is unchanged; the device does that later, against the registered identifiers (§III-B step 7). Precondition: write access to the repository or assessment store. | A package that was not the one approved, or whose result is no longer valid, is released. |
| [T14](#t14) | The image, manifest and SBOM of a release do not match or are incomplete ([S14](../../studies.md#s14) §III-B step 2), or modules from different suppliers are incompatible; providers "rarely coordinate" ([S05](../../studies.md#s05) §2). | A release that does not correspond to its metadata, or whose modules do not work together, is stored and distributed. |
| [T15](#t15) | A ring signature shows that some allowlisted developer signed, not which one ([S12](../../studies.md#s12) §3.3), although S12 claims non-repudiation. A malicious or compromised developer cannot be identified. | Unauthorized releases cannot be attributed, and corrective action cannot be targeted. |

## STRIDE per element

The rows are the elements and data flows of the [data-flow diagram](diagrams.md#diagram-1-data-flow-diagram-of-the-release-stage). The categories that apply depend on the type of element:

- external entities: S and R;
- processes: all six;
- data stores: T, I and D, plus R for the log and the audit records;
- data flows: T, I and D.

`n/a` means that the category does not apply. **Gap** means that it applies, but no primary study grounds a threat. All gaps are collected in [gaps.md](gaps.md#stride-gaps-by-element). [T11](#t11) is not an action of an attacker and does not appear. [E6](diagrams.md#e6) belongs to other stages, so its cells are `n/a` here. In total, 43 cells hold a threat, 92 are gaps and 111 do not apply.

| ID | Element | Type | S | T | R | I | D | E |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [E1](diagrams.md#e1) | Developer / integrator | external entity | [T4](#t4) | n/a | [T5](#t5), [T15](#t15) | n/a | n/a | n/a |
| [E2](diagrams.md#e2) | Third-party suppliers | external entity | [T1](#t1) | n/a | Gap | n/a | n/a | n/a |
| [E3](diagrams.md#e3) | Independent assessment service | external entity | [T4](#t4) | n/a | Gap | n/a | n/a | n/a |
| [E4](diagrams.md#e4) | Log monitors and auditors | external entity | Gap | n/a | Gap | n/a | n/a | n/a |
| [E5](diagrams.md#e5) | Public vulnerability sources | external entity | Gap | n/a | Gap | n/a | n/a | n/a |
| [E6](diagrams.md#e6) | Device fleet (other stage) | external entity | n/a | n/a | n/a | n/a | n/a | n/a |
| [P1](diagrams.md#p1) | Build pipeline | process | Gap | [T3](#t3) | Gap | [T4](#t4) | Gap | [T1](#t1), T3 |
| [P2](diagrams.md#p2) | Sign and package | process | [T4](#t4) | [T5](#t5) | T5, [T6](#t6), [T15](#t15) | T4 | Gap | [T3](#t3) |
| [P3](diagrams.md#p3) | Transparency log service | process | Gap | [T10](#t10) | [T6](#t6), T10 | Gap | T10 | Gap |
| [P4](diagrams.md#p4) | Release gate | process | Gap | [T5](#t5), [T13](#t13), [T14](#t14) | T5 | Gap | Gap | Gap |
| [P5](diagrams.md#p5) | Post-release status checker and notifier | process | Gap | [T12](#t12) | Gap | Gap | T12 | Gap |
| [P6](diagrams.md#p6) | Distribution server | process | [T7](#t7) | [T8](#t8), [T9](#t9) | Gap | Gap | Gap | Gap |
| [DS1](diagrams.md#ds1) | Source repository and components | data store | n/a | [T1](#t1), [T2](#t2) | n/a | Gap | Gap | n/a |
| [DS2](diagrams.md#ds2) | Signing-key store | data store | n/a | Gap | n/a | [T4](#t4) | Gap | n/a |
| [DS3](diagrams.md#ds3) | Assessment repository | data store | n/a | [T13](#t13) | n/a | Gap | Gap | n/a |
| [DS4](diagrams.md#ds4) | Append-only log | data store (log/audit) | n/a | [T10](#t10) | [T6](#t6), T10 | Gap | Gap | n/a |
| [DS5](diagrams.md#ds5) | Release and audit records | data store (log/audit) | n/a | Gap | [T6](#t6), [T15](#t15) | Gap | Gap | n/a |
| [DS6](diagrams.md#ds6) | Published verification key | data store | n/a | Gap | n/a | Gap | Gap | n/a |
| [F1](diagrams.md#f1) | [E1](diagrams.md#e1) to [DS1](diagrams.md#ds1) source change | data flow | n/a | [T1](#t1) | n/a | Gap | Gap | n/a |
| [F2](diagrams.md#f2) | [E2](diagrams.md#e2) to [DS1](diagrams.md#ds1) component | data flow | n/a | [T2](#t2) | n/a | Gap | Gap | n/a |
| [F3](diagrams.md#f3) | [DS1](diagrams.md#ds1) to [P1](diagrams.md#p1) checkout | data flow | n/a | [T1](#t1) | n/a | Gap | Gap | n/a |
| [F4](diagrams.md#f4) | [P1](diagrams.md#p1) to [P2](diagrams.md#p2) built binary | data flow | n/a | [T3](#t3) | n/a | Gap | Gap | n/a |
| [F5](diagrams.md#f5) | [DS2](diagrams.md#ds2) to [P2](diagrams.md#p2) signing key | data flow | n/a | Gap | n/a | [T4](#t4) | Gap | n/a |
| [F6](diagrams.md#f6) | [P2](diagrams.md#p2) to [E3](diagrams.md#e3) package for assessment | data flow | n/a | Gap | n/a | Gap | Gap | n/a |
| [F7](diagrams.md#f7) | [E3](diagrams.md#e3) to [DS3](diagrams.md#ds3) signed assessment result | data flow | n/a | Gap | n/a | Gap | Gap | n/a |
| [F8](diagrams.md#f8) | [E5](diagrams.md#e5) to [E3](diagrams.md#e3) vulnerability announcement | data flow | n/a | Gap | n/a | Gap | Gap | n/a |
| [F9](diagrams.md#f9) | [P2](diagrams.md#p2) to [P3](diagrams.md#p3) signed manifest | data flow | n/a | Gap | n/a | Gap | [T10](#t10) | n/a |
| [F10](diagrams.md#f10) | [P3](diagrams.md#p3) to [DS4](diagrams.md#ds4) append statement | data flow | n/a | Gap | n/a | Gap | Gap | n/a |
| [F11](diagrams.md#f11) | [P3](diagrams.md#p3) to [P2](diagrams.md#p2) proof of inclusion | data flow | n/a | [T10](#t10) | n/a | Gap | T10 | n/a |
| [F12](diagrams.md#f12) | [P2](diagrams.md#p2) to [P4](diagrams.md#p4) bundle | data flow | n/a | [T13](#t13), [T14](#t14) | n/a | Gap | Gap | n/a |
| [F13](diagrams.md#f13) | [DS3](diagrams.md#ds3) to [P4](diagrams.md#p4) result + status | data flow | n/a | [T13](#t13) | n/a | Gap | Gap | n/a |
| [F14](diagrams.md#f14) | [P4](diagrams.md#p4) to [P6](diagrams.md#p6) approved release | data flow | n/a | Gap | n/a | Gap | Gap | n/a |
| [F15](diagrams.md#f15) | [P4](diagrams.md#p4) to [DS5](diagrams.md#ds5) release record | data flow | n/a | Gap | n/a | Gap | Gap | n/a |
| [F16](diagrams.md#f16) | [DS4](diagrams.md#ds4) to [E4](diagrams.md#e4) new entries | data flow | n/a | Gap | n/a | Gap | Gap | n/a |
| [F17](diagrams.md#f17) | [E4](diagrams.md#e4) to [E1](diagrams.md#e1) alert | data flow | n/a | [T12](#t12) | n/a | Gap | T12 | n/a |
| [F18](diagrams.md#f18) | [DS3](diagrams.md#ds3) to [P5](diagrams.md#p5) revocation or new result | data flow | n/a | Gap | n/a | Gap | Gap | n/a |
| [F19](diagrams.md#f19) | [P5](diagrams.md#p5) to [E1](diagrams.md#e1) notification | data flow | n/a | [T12](#t12) | n/a | Gap | T12 | n/a |
| [F20](diagrams.md#f20) | [P6](diagrams.md#p6) to [E1](diagrams.md#e1) publisher download | data flow | n/a | [T9](#t9) | n/a | Gap | Gap | n/a |
| [F21](diagrams.md#f21) | [E1](diagrams.md#e1) to P2orDS2 revoke or rotate | data flow | n/a | Gap | n/a | Gap | Gap | n/a |
| [F22](diagrams.md#f22) | [P6](diagrams.md#p6) to [E6](diagrams.md#e6) release bundle | data flow | n/a | [T9](#t9) | n/a | Gap | Gap | n/a |
| [F23](diagrams.md#f23) | [DS6](diagrams.md#ds6) to [E6](diagrams.md#e6) verification key | data flow | n/a | Gap | n/a | Gap | Gap | n/a |

Seven flows cross a trust boundary and carry no threat: [F6](diagrams.md#f6), [F8](diagrams.md#f8), [F14](diagrams.md#f14), [F16](diagrams.md#f16), [F18](diagrams.md#f18), [F21](diagrams.md#f21) and [F23](diagrams.md#f23). Mitigations depend on two of them: F18 brings the revocation status to the status checker ([M6](mitigations.md#m6)), and F21 carries the command to revoke a release or rotate the key ([M12](mitigations.md#m12)).
