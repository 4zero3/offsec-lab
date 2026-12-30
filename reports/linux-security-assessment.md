# Linux security assessment

[← Selected assessments](README.md) · [Portfolio](../README.md)

| Context | Status |
| --- | --- |
| Environment | TryHackMe — Basic Pentesting |
| Scope | Authorized training exercise |
| Evidence basis | Author's exercise notes |
| Remediation verification | Not performed |

## Executive summary

Several independent configuration weaknesses combined into a broader access-control risk. The central lesson was that credential hygiene alone cannot compensate for overly permissive file access or unnecessarily exposed information.

## Findings and recommended controls

| Observation documented during training | Potential impact | Recommended control |
| --- | --- | --- |
| Internal account information was anonymously accessible. | Unnecessary disclosure of internal identities. | Restrict anonymous access and review public-facing file locations. |
| Weak authentication and insufficient protection against repeated login attempts. | Increased risk of account compromise. | Enforce strong authentication and monitor repeated failures. |
| Private authentication material had excessive read permissions. | Exposure of credentials to unrelated local users. | Restrict ownership and access to the authorized identity; rotate exposed material. |
| Sensitive information was retained in plaintext backups. | Disclosure even when the primary authentication mechanism is protected. | Remove plaintext secrets from backups and use controlled secret storage. |

## Validation criteria

A remediation review should confirm that anonymous access is denied where unnecessary, authentication protections are enforced, private keys are accessible only to authorized identities, and backup contents do not expose secrets.

These are proposed criteria, not completed retests.

## Lesson learned

The security impact of an individual weakness depends on the surrounding system. Review related controls together, document what is actually observed, and address the underlying access and credential-management decisions.

