# Permissions in Linux

Map-of-Content for Linux file and directory permissions as they relate to privilege escalation — how standard permissions, ACLs, and special bits (SUID/SGID/sticky) can be enumerated and abused to elevate access. Part of [Linux Privilege Escalation](../README.md).

## Notes in this folder
- [Access Control List (ACL) in Linux](Access-Control-List-(ACL)-in-Linux.md) — extended, per-user/per-group permissions beyond the classic owner/group/other model
- [Critical Linux System File Permissions](Critical-Linux-System-File-Permissions.md) — sensitive system files whose permissions matter for security and escalation
- [Finding Files and Directories with Special Permissions](Finding-Files-and-Directories-with-Special-Permissions.md) — locating files carrying special permission bits
- [Finding and Reviewing SUID SGID](Finding-and-Reviewing-SUID-SGID.md) — enumerating and reviewing SUID/SGID binaries

## Topics
- [SUID Privilege Escalation](SUID-Privilege-Escalation/SUID-Privilege-Escalation.md) — abusing set-user-ID / set-group-ID binaries to escalate privileges

## Related
- [Linux Privilege Escalation](../README.md) — parent hub
- [Finding and Reviewing SUID SGID](Finding-and-Reviewing-SUID-SGID.md) — locating SUID/SGID binaries
- [SUID Privilege Escalation](SUID-Privilege-Escalation/SUID-Privilege-Escalation.md) — abusing SUID binaries for root
- [Linux Capabilities](../Linux-Capabilities.md) — file-capability escalation
- [Access Control List (ACL) in Linux](Access-Control-List-(ACL)-in-Linux.md) — ACL misconfiguration abuse
