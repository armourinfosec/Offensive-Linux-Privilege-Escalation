# Finding Files and Directories with Special or Insecure Permissions

To identify files and directories with special permissions in Linux, particularly those that are world-writable or have the sticky bit set, a series of find commands can be used to precisely filter by permission and type. Below is a structured and comprehensive guide with command explanations to accomplish these tasks, especially focusing on permissions like 777 and 1777.

## Key Linux Directories of Interest

- **/tmp**: World-writable temporary storage, usually with sticky bit (1777) for security.
- **/var/tmp**: Similar to /tmp, but intended for files required between system reboots.
- **/dev/shm**: Memory-backed temporary filesystem, often world-writable.


## Commands to Find Special Permissions

| Purpose | Command | Suppresses Errors? |
| :-- | :-- | :-- |
| All files/dirs with 777 | `find / -perm 777` | No |
| All files/dirs with 777 (suppress errors) | `find / -perm 777 2>/dev/null` | Yes |
| Only files with 777 | `find / -perm 777 -type f 2>/dev/null` | Yes |
| Only directories with 777 | `find / -perm 777 -type d 2>/dev/null` | Yes |
| Directories with 1777 (sticky bit) | `find / -perm 1777 -type d 2>/dev/null` | Yes |
| Files writable by others | `find / -perm -o=w -type f 2>/dev/null` | Yes |
| Files writable/readable/executable by others | `find / -perm -o=wrx -type f 2>/dev/null` | Yes |
| Files writable/readable by others | `find / -perm -o=wr -type f 2>/dev/null` | Yes |
| Directories writable by others | `find / -perm -o=w -type d 2>/dev/null` | Yes |
| Directories writable/readable/executable by others | `find / -perm -o=wrx -type d 2>/dev/null` | Yes |
| Directories writable/readable by others | `find / -perm -o=wr -type d 2>/dev/null` | Yes |
| Any writable directory | `find / -writable -type d 2>/dev/null` | Yes |
| Any writable file | `find / -writable -type f 2>/dev/null` | Yes |
| Any readable directory | `find / -readable -type d 2>/dev/null` | Yes |
| Any readable file | `find / -readable -type f 2>/dev/null` | Yes |
| Find all httpd.conf files | `find / -type f -name httpd.conf 2>/dev/null` | Yes |

### Explanation of Special Permissions

- **777** means read, write, and execute for owner, group, and others (world-writable and world-executable).
- **1777** is used for directories like `/tmp`, which are world-writable but with the sticky bit set so only file owners can delete their own files.
- **-o=w** finds files/directories writable by others (group or world).
- **-perm -o=wrx** specifically locates files or directories where others can read, write, and execute.

## Search in Common World-Writable Locations

- These are usually **world-writable (1777)** directories.

```bash
ls -ld /tmp /var/tmp /dev/shm
```

## Files and Directories with 777 Permissions

- All files & directories:

```bash
find / -perm 777 2>/dev/null
```

- Only files:

```bash
find / -perm 777 -type f 2>/dev/null
```

- Only directories:

```bash
find / -perm 777 -type d 2>/dev/null
```

## Sticky Bit (1777) Directories

- (Examples: `/tmp`, `/var/tmp`, `/dev/shm`)

```bash
find / -perm 1777 -type d 2>/dev/null
```

## Files/Dirs Writable by Others

- Files:

```bash
find / -perm -o=w -type f 2>/dev/null
```

- Directories:

```bash
find / -perm -o=w -type d 2>/dev/null
```

- Files writable **and executable** by others:

```bash
find / -perm -o=wrx -type f 2>/dev/null
```

- Directories writable **and executable** by others:

```bash
find / -perm -o=wrx -type d 2>/dev/null
```

- Files writable **and readable** by others:

```bash
find / -perm -o=wr -type f 2>/dev/null
```

- Directories writable **and readable** by others:

```bash
find / -perm -o=wr -type d 2>/dev/null
```

## General Writable & Readable Search

- Writable directories:

```bash
find / -writable -type d 2>/dev/null
```

- Writable files:

```bash
find / -writable -type f 2>/dev/null
```

- Readable directories:

```bash
find / -readable -type d 2>/dev/null
```

- Readable files:

```bash
find / -readable -type f 2>/dev/null
```


## Specific Config Files

- Find Apache `httpd.conf`:

```bash
find / -type f -name httpd.conf 2>/dev/null
```

## Related
- [Finding and Reviewing SUID SGID](Finding-and-Reviewing-SUID-SGID.md) — focused SUID/SGID search
- [Access Control List (ACL) in Linux](Access-Control-List-(ACL)-in-Linux.md) — ACL-based permissions
- [Critical Linux System File Permissions](Critical-Linux-System-File-Permissions.md) — sensitive file permissions
- [Linux Capabilities](../Linux-Capabilities.md) — capability-based privilege files
- [Permissions in Linux](Permissions-in-Linux.md) — parent permissions overview
