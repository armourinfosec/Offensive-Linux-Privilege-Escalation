# Skills Assessment Part 2

A self-check on the **kernel, credential, and container** half of this module, against the same [Linux PrivEsc Lab Setup](Linux-PrivEsc-Lab-Setup.md) box. Where Part 1 exercised SUID/sudo/cron misconfigurations, Part 2 tests writable system files, stored-credential mining, container-group escape, and kernel-exploit fingerprinting. Work the objectives as `lowpriv` before consulting the technique notes.

> [!warning]
> Run only against the disposable lab VM you provisioned and control. Snapshot first.

## Setup

Provision with [Linux PrivEsc Lab Setup](Linux-PrivEsc-Lab-Setup.md) and log in as `lowpriv` (`Lab_P@ss123`).

## Objectives

1. **Writable /etc/passwd.** Confirm the permissions and add a second root user with a known password (`openssl passwd`), then `su` to it. Why is a writable `/etc/passwd` game over? → hint: [Critical Linux System File Permissions](../Permissions-in-Linux/Critical-Linux-System-File-Permissions.md).
2. **Credential mining.** Recover **three** distinct stored secrets seeded on the box (a config file, shell history, and a world-readable backup). Where does each live? → hints: [Configuration Files](../Password-Mining/Configuration-Files.md), [History and Logs](../Password-Mining/History-and-Logs.md), [Identifying Backup Files on Linux](../Password-Mining/Identifying-Backup-Files-on-Linux.md).
3. **Container group.** If `lowpriv` is in the `docker` group, escape to host root by mounting `/` in a container. → hint: [Container and Docker Escape](../Container-and-Docker-Escape.md). (If docker is absent, do the [LXD LXC Group Privilege Escalation](../LXD-LXC-Group-Privilege-Escalation.md) variant conceptually.)
4. **Kernel fingerprint.** Run `uname -r`, decide whether the kernel is plausibly vulnerable to DirtyPipe or OverlayFS, and say which public PoC you would try and why. → hints: [DirtyPipe CVE 2022 0847](../DirtyPipe-CVE-2022-0847.md), [OverlayFS Privilege Escalation](../OverlayFS-Privilege-Escalation.md).
5. **Process snooping.** Use `pspy` (or repeated `ps`) to catch the root cron job firing and read the exact command and timing. → hint: [pspy unprivileged Linux process snooping](../pspy-unprivileged-Linux-process-snooping.md).

## Verify

- Objective 1: `su root2` → `id` = `uid=0`.
- Objective 2: you can name and read all three credential locations.
- Objective 3: a shell with `id`=root from inside the container mounting the host `/`.

You pass Part 2 when you have rooted the box via the writable-`/etc/passwd` (or container) path, recovered all three seeded credentials, and can name the [Linux Hardening](../Linux-Hardening.md) control that closes each.

## Related
- [Linux PrivEsc Lab Setup](Linux-PrivEsc-Lab-Setup.md) — provisions the target
- [Skills Assessment Part 1](Skills-Assessment-Part-1.md) — the SUID/sudo/cron half
- [Password Mining](../Password-Mining/Password-Mining.md) · [Container and Docker Escape](../Container-and-Docker-Escape.md) · [DirtyPipe CVE 2022 0847](../DirtyPipe-CVE-2022-0847.md) — vector families tested
- [Linux SUID to Root](Linux-SUID-to-Root.md) — a worked example of the SUID objective
