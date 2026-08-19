# Access Control List (ACL) in Linux

Access Control Lists (ACLs) provide more fine-grained permissions for files and directories beyond the traditional Unix `rwx` model. ACLs allow specifying access rights for multiple users and groups individually, enabling complex permission scenarios.

## ACL Support in XFS File System

- XFS file system has built-in support for ACLs without needing special mount options.
- For other file systems (like ext3, ext4), ACL support must be enabled via mount options such as `acl` in `/etc/fstab`.
- Example `/etc/fstab` entry enabling ACL:

```bash
/dev/sda1 /xfs_mount xfs defaults 0 0
```

(XFS supports ACL by default, so no special option is needed).


## Key Commands for ACLs

| Command | Description | Example |
| :-- | :-- | :-- |
| `getfacl` | View ACLs of files and directories | `getfacl /etc/passwd` |
| `setfacl` | Set or modify ACL entries | `setfacl -m u:user1:rw demo1.txt` |
| `setfacl` | Remove an ACL entry | `setfacl -x u:user1 demo1.txt` |
| `setfacl` | Remove all extended ACL entries | `setfacl -b demo1.txt` |
| `chacl` | Change ACL permissions (less common command) | Varies by system |

## Examples of ACL Usage

- Grant read-write for user 'armour'

```bash
setfacl -m u:armour:rw /etc/passwd
```

```bash
setfacl -m u:armour:rw /etc/sudoers
```

- Modify ACL to give read-write-execute to armour

```bash
setfacl -m u:armour:rwx /etc/passwd
```

- Remove user1 from ACL

```bash
setfacl -x u:armour /etc/passwd
```

- Remove all extended ACL entries

```bash
setfacl -b /etc/passwd
```

- View ACL for /etc/passwd

```bash
getfacl /etc/passwd
```

- Recursively view ACL with extra options on key system folders

```bash
getfacl -t -s -R -p / 2>/dev/null
```

```bash
getfacl -t -s -R -p /bin /etc /home /opt /root /sbin /usr /tmp 2>/dev/null
```


## Explanation of ACL Entries

- `user::rwx` — Owner permissions
- `group::r-x` — Group permissions
- `other::r--` — Permissions for other users
- `user:username:rwx` — ACL entry for a specific user
- `group:groupname:rwx` — ACL entry for a specific group
- `mask::rwx` — Maximum effective permissions for named users and groups; it masks permissions beyond this

When listing ACLs with `getfacl`, a `+` sign in `ls -l` output indicates the file/directory has extended ACLs.

## Notes

- ACLs are particularly useful when multiple users need tailored permissions on the same files or directories.
- Files and directories inherit default ACLs from parent directories if set.
- Mask entry controls the maximum permissions that will be effective for named users and groups.
- Removing the mask entry or setting it incorrectly may cause ACL permissions to not work as expected.

## Privilege Escalation with ACL

Privilege escalation through Access Control List (ACL) misconfigurations occurs when overly permissive or incorrectly assigned ACLs allow unauthorized users to gain higher privileges or access sensitive resources beyond their intended rights.

### How ACL Misconfiguration Leads to Privilege Escalation

- ACLs regulate access to files, directories, and objects by defining permissions for users and groups.
- If ACLs are too permissive or incorrectly assigned, for example granting write or execute permissions where not intended, attackers can manipulate or replace files to execute malicious code with elevated privileges.
- Common in network shares, services, or Active Directory environments, weak ACLs can lead to unauthorized access, data breaches, and system disruption.
- Misconfigured ACLs can also expose privileged functions or data to lower-privileged users, enabling vertical or horizontal privilege escalation.


### Example Scenarios

| Scenario | Cause | Potential Impact |
| :-- | :-- | :-- |
| Writable configuration files | ACL allows untrusted user write access | Modify configs to gain root access |
| Unrestricted network share ACLs | Public or weak ACLs on shares | Access or alter sensitive data |
| Improperly set AD object ACLs | Excessive permissions on AD objects | Abuse AD permissions via tools like BloodHound |
| Executable files with wrong ACLs | Execute permissions granted insecurely | Run malware with elevated privileges |

## Related
- [Critical Linux System File Permissions](Critical-Linux-System-File-Permissions.md) — sibling permissions hardening
- [Finding Files and Directories with Special Permissions](Finding-Files-and-Directories-with-Special-Permissions.md) — find permissive files
- [Finding and Reviewing SUID SGID](Finding-and-Reviewing-SUID-SGID.md) — related permission-based escalation
- [Permissions in Linux](Permissions-in-Linux.md) — parent permissions overview
