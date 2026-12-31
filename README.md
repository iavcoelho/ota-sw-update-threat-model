# Threat model for over-the-air software updates: supplementary repository

## The threat model, stage by stage

| Code | Stage | Primary studies | Article |
| --- | --- | --- | --- |
| [A1](clusters/a1-production-release/README.md) | Software production and release | 6 |
| [A2](clusters/a2-backend-distribution/README.md) | Back end, repository and distribution infrastructure | 10 |
| [A3](clusters/a3-delivery-path/README.md) | Delivery path and intermediaries | 8 |
| [A4](clusters/a4-device-identity-attestation/README.md) | Device-side identity, authorization and attestation | 13 |
| [A5](clusters/a5-installation-recovery/README.md) | Installation, activation and recovery | 4 |
| [REF](clusters/ref-cross-stage/README.md) | Cross-stage reference architectures | 2 |

Every stage folder has the same files:

| File | Content | Research question |
| --- | --- | --- |
| `README.md` | Scope, studies and key figures of the stage | |
| `synthesis.md` | What each study proposes, assumes and evaluates | |
| `requirements.md` | Security requirements | RQ1 |
| `system-model.md` | External dependencies, trust levels, entry and exit points, assets, trust boundaries | RQ2 |
| `threats.md` | Threats with attack path, preconditions and consequence, and STRIDE per element | RQ3 |
| `mitigations.md` | Mitigations, the threats they answer, and the status of each threat | RQ4 |
| `gaps.md` | Comparison of the studies, and what is left open | RQ5 |
| `diagrams.md` | Data-flow, sequence and coverage diagrams | RQ2 to RQ4 |
| `attack-defense-trees.md` | How an attacker may reach a goal, and what stands in the way | RQ3, RQ4 |

## How to read the identifiers

| Prefix | Meaning | Example |
| --- | --- | --- |
| `S` | A study of the review ([list](studies.md)) | S09 |
| `A1-R` to `A5-R`, `REF-R` | A requirement of a stage. The article drops the stage prefix | A1-R05 |
| `AS`, `TB`, `TL`, `EP`, `XP`, `ED` | Asset, trust boundary, trust level, entry point, exit point, external dependency | AS03 |
| `T`, `M` | Threat, mitigation | T4, M2 |

Apart from the studies, identifiers are local to a stage: T4 of one stage is not T4 of another.

Attacker capabilities: **KEY**, a compromised signing key or an insider; **BACK**, a compromised back end; **NET**, a network adversary; **INT**, a malicious intermediary; **DEV**, a compromised or impersonated device.
 STRIDE letters: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege.
