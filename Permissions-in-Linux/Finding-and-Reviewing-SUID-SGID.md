# Finding and Reviewing SUID / SGID

Finding and reviewing SUID (Set User ID) and SGID (Set Group ID) files or directories on Linux systems is crucial for system security audits, as improper settings can lead to privilege escalation vulnerabilities.

## Reviewing SUID Files

SUID files execute with the privileges of their file owner, commonly root. This can be risky if the binaries are exploitable or misconfigured. A typical example is `/usr/bin/passwd`, which requires root privileges to update user passwords but allows any user to execute it, temporarily running as root.[^2][^3]

**Find all SUID files (suppressing errors):**

```bash
find / -type f -perm -u=s 2>/dev/null
```

```bash
find / -type f -perm -04000 2>/dev/null
```

These commands search for regular files with the SUID bit set.[^4][^1]

**Common default SUID files include:**

- `/usr/bin/passwd`
- `/usr/bin/sudo`
- `/usr/bin/chsh`
- `/usr/bin/chfn`
- `/usr/bin/su`
- `/usr/bin/crontab`
- `/usr/bin/at`
- `/usr/bin/gpasswd`
- `/usr/bin/chage`
- `/usr/bin/newgrp`


## Reviewing SGID Directories

SGID directories ensure new files inherit the group ownership of the directory, aiding collaboration but introducing risks if set carelessly.[^6][^2]

**Find directories with the SGID bit set (suppressing errors):**

```bash
find / -type d -perm -g=s 2>/dev/null
```

```bash
find / -type d -perm -2000 2>/dev/null
```

**Find files with the SGID bit:**

```bash
find / -type f -perm -g=s 2>/dev/null
```

```bash
find / -type f -perm -2000 2>/dev/null
```


### Advanced Usage: Combined \& Detailed Searches

- Files with both SUID and SGID bits:

```bash
find / -type f -perm -6000 2>/dev/null
```

- Directories with both SUID and SGID:

```bash
find / -type d -perm -6000 2>/dev/null
```


### Command Table

| Purpose | Command |
| :-- | :-- |
| SUID files | `find / -type f -perm -u=s 2>/dev/null` |
| SUID files (octal) | `find / -type f -perm -04000 2>/dev/null` |
| SGID directories | `find / -type d -perm -g=s 2>/dev/null` |
| SGID directories (octal) | `find / -type d -perm -2000 2>/dev/null` |
| SGID files | `find / -type f -perm -g=s 2>/dev/null` |
| Both SUID and SGID (files) | `find / -type f -perm -6000 2>/dev/null` |
| Both SUID and SGID (dirs) | `find / -type d -perm -6000 2>/dev/null` |

## SUID (Set User ID) Files

SUID allows a program to run with the **privileges of its owner** (often root), even if executed by a normal user.

- Find all SUID files:

```bash
find / -type f -perm -u=s 2>/dev/null
```

- With `rws` explicitly for owner:

```bash
find / -type f -perm -u=rws 2>/dev/null
```

- Using octal notation (`04000`):

```bash
find / -type f -perm -04000 2>/dev/null
```

 **Why dangerous?**  
If a SUID binary is misconfigured or has a vulnerability (buffer overflow, command injection, path hijacking), attackers can escalate privileges to root.


## SGID (Set Group ID) Files & Directories

SGID ensures that files created within a directory inherit its **group ownership**.  
Useful in collaborative directories, but can be abused.

- Find SGID directories:

```bash
find / -type d -perm -g=rws 2>/dev/null
```

- Find SGID files:

```bash
find / -type f -perm -g=rws 2>/dev/null
```

- SGID set but execute bit missing (capital `S`):

```bash
find / -type d -perm -g=rwS 2>/dev/null
```

```bash
find / -type f -perm -g=rwS 2>/dev/null
```

- Directories with **both SUID & SGID**:

```bash
find / -type d -perm -06000 2>/dev/null
```


## Default System SUID Binaries

On most Linux systems, you will find these by default (may vary by distro):

```bash
/usr/bin/chage
/usr/bin/gpasswd
/usr/bin/newgrp
/usr/bin/fusermount3
/usr/bin/mount
/usr/bin/umount
/usr/bin/fusermount
/usr/bin/su
/usr/bin/pkexec
/usr/bin/crontab
/usr/bin/sudo
/usr/bin/vmware-user-suid-wrapper
/usr/bin/at
/usr/bin/passwd
/usr/bin/chfn
/usr/bin/chsh
```

## Related
- [Finding Files and Directories with Special Permissions](Finding-Files-and-Directories-with-Special-Permissions.md) — broader special-perm search
- [Exploiting Shared Library Misconfigurations](SUID-Privilege-Escalation/Exploiting-Shared-Library-Misconfigurations.md) — exploit SUID via libraries
- [Path Hijacking Path Abusing](SUID-Privilege-Escalation/Path-Hijacking-Path-Abusing.md) — exploit SUID via $PATH
- [NFS Root Squashing](../NFS-Root-Squashing.md) — plant SUID binary via NFS
- [SUID Privilege Escalation](SUID-Privilege-Escalation/SUID-Privilege-Escalation.md) — parent SUID overview
- [PwnKit (CVE 2021 4034)](../PwnKit-(CVE-2021-4034).md) — exploitable SUID `pkexec` local root
