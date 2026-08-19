# Critical Linux System File Permissions

System security in Linux relies heavily on the integrity of a few core configuration files. Their ownership and permissions are tightly controlled to balance functionality with protection of sensitive data.

Permissions on critical Linux system files like /etc/passwd, /etc/shadow, /etc/group, /etc/gshadow, /etc/sudoers, and /etc/crontab are carefully set to protect sensitive user, group, and system security information.

## File Permissions Overview

These files use a three-part permission system: owner, group, and others. Permissions control who can read, write, or execute the file. Here’s how the permissions break down for each file:


| File | Permissions | Owner | Group | Other Access | Purpose |
| :-- | :-- | :-- | :-- | :-- | :-- |
| /etc/passwd | -rw-r--r-- (644) | root | root | Read-only | User info (UID, GID, home, shell) |
| /etc/shadow | -rw------- (600) | root | shadow* | No access | Encrypted user passwords \& aging |
| /etc/group | -rw-r--r-- (644) | root | root | Read-only | Group names, passwords, memberships |
| /etc/gshadow | -rw------- (600) | root | shadow* | No access | Secure group account info |
| /etc/sudoers | -r--r----- (440) | root | root | No access | Sudo permissions |
| /etc/crontab | -rw-r--r-- (644) | root | root | Read-only | System-wide scheduled tasks |

>  Group ownership of `/etc/shadow` and `/etc/gshadow` may be **root** or **shadow**, depending on distribution.


## Why These Permissions Matter

- **/etc/passwd** and **/etc/group** are world-readable so most processes can look up user and group info, but only root can modify them.
- **/etc/shadow** and **/etc/gshadow** are strictly restricted to root (and the shadow group, where supported) because they contain hashed passwords and group security info, making them prime targets for attackers.
- **/etc/sudoers** restricts even read access to non-root users to prevent privilege escalation or exposure of sudo policies.
- **/etc/crontab** is readable by all for introspection but writeable only by root to prevent unauthorized scheduled task placement.

## Commands

- Check permissions & ownership:

```bash
ls -l /etc/passwd /etc/shadow /etc/group /etc/gshadow /etc/sudoers /etc/crontab
```

- Find world-writable files in `/etc` (should be none):

```bash
find /etc -perm -002 -type f -ls
```

- Verify no one but root can modify `sudoers`:

```bash
sudo stat -c "%A %U:%G" /etc/sudoers
```

- Edit sudoers securely (prevents syntax errors):

```bash
sudo visudo
```

## Related
- [Access Control List (ACL) in Linux](Access-Control-List-(ACL)-in-Linux.md) — sibling ACL permissions
- [Finding Files and Directories with Special Permissions](Finding-Files-and-Directories-with-Special-Permissions.md) — hunt weak permissions
- Linux Password Hashes in shadow — readable /etc/shadow cracking
- [Sudo Privilege Escalation](../SUDO-Privilege-Escalation/Sudo-Privilege-Escalation.md) — writable /etc/sudoers abuse
- [Linux User Details](../Linux-User-Details.md) — /etc/passwd user enumeration
