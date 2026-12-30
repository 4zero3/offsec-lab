# IIS configuration review

[← Selected assessments](README.md) · [Portfolio](../README.md)

| Context | Status |
| --- | --- |
| Environment | TryHackMe — Web Server Attacks II |
| Scope | Authorized training exercise |
| Evidence basis | Author's exercise screenshots and notes |
| Remediation verification | Not performed |

## Executive summary

The exercise highlighted how ordinary web-server configuration decisions can expose unnecessary information. The key distinction was between a visible security concern, the actual permissions of a service identity and an unverified assumption about additional impact.

## Observations

| Evidence recorded during the exercise | Security interpretation |
| --- | --- |
| Directory browsing displayed a backup file and a configuration filename. | Unnecessary file listings may expose internal structure or sensitive material. Visibility alone does not establish that the contents were accessible. |
| The Windows web application ran under an IIS application-pool identity. | Service identity and assigned privileges must be evaluated separately from application behavior. The observation does not establish administrator access. |
| Diagnostic information exposure was a topic in the exercise. | Production diagnostics should be reviewed; their actual exposure was not verified in the supplied evidence. |

## Recommendations

- Disable directory browsing where it has no business requirement.
- Keep backup and sensitive configuration artifacts outside publicly accessible content.
- Apply least privilege to service identities and periodically review assigned permissions.
- Restrict production diagnostics and review logging for unintended disclosure.

## Validation criteria

Confirm that non-public files cannot be accessed through normal web requests, directory listings are disabled where intended, service permissions match documented requirements, and diagnostic information is unavailable to unauthorized users.

No remediation retest was performed.

## Lesson learned

A strong report separates a visible indicator from its proven impact. A configuration concern does not automatically establish access, privilege escalation or data disclosure.

