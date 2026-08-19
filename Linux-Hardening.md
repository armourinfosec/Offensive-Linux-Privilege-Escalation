# Linux Hardening

Every escalation technique in this module exploits an avoidable misconfiguration — an over-broad sudo rule, an unnecessary SUID bit, a writable cron script, a cached credential. This note consolidates the defenses into one checklist; hardening Linux against privilege escalation is mostly about **removing** those conditions. Work it top to bottom on a host you defend, and each item names the offensive note it closes. Verify the result by re-running [Linux Privilege Escalation Enumeration](Linux-Privilege-Escalation-Enumeration.md) — a hardened box should show no `[+]` findings.

## Users, sudo, and groups

- **Least privilege sudo.** Grant specific commands, never `ALL`; avoid shell-escape-prone binaries (`vi`, `less`, `find`, `awk`, GTFOBins) and `!root` negation rules; set `env_reset` and remove `LD_PRELOAD`/`LD_LIBRARY_PATH` from `env_keep`. Keep **sudo patched**. Closes [Sudo Privilege Escalation](SUDO-Privilege-Escalation/Sudo-Privilege-Escalation.md), [LD_PRELOAD Privilege Escalation via Misconfigured sudo](SUDO-Privilege-Escalation/LD_PRELOAD-Privilege-Escalation-via-Misconfigured-sudo.md), [Sudo Version and Policy Bypasses](SUDO-Privilege-Escalation/Sudo-Version-and-Policy-Bypasses.md).
- **Root-equivalent groups.** Treat `docker`, `lxd`/`lxc`, and `disk` membership as root — grant only to admins. Closes [Container and Docker Escape](Container-and-Docker-Escape.md), [LXD LXC Group Privilege Escalation](LXD-LXC-Group-Privilege-Escalation.md).

## Files, SUID, and capabilities

- **Minimise SUID/SGID.** Audit `find / -perm -4000` and strip the bit from anything that does not need it; monitor for new SUID files. Closes [SUID Privilege Escalation](Permissions-in-Linux/SUID-Privilege-Escalation/SUID-Privilege-Escalation.md), [Finding and Reviewing SUID SGID](Permissions-in-Linux/Finding-and-Reviewing-SUID-SGID.md).
- **Least-privilege capabilities.** Remove dangerous file capabilities (`cap_setuid`, `cap_dac_override`, `cap_sys_admin`); prefer them over SUID only when scoped. Closes [Linux Capabilities](Linux-Capabilities.md).
- **Correct critical-file permissions.** `/etc/passwd`, `/etc/shadow`, and service configs writable only by root; no world-writable files in sensitive paths. Closes [Critical Linux System File Permissions](Permissions-in-Linux/Critical-Linux-System-File-Permissions.md), [Finding Files and Directories with Special Permissions](Permissions-in-Linux/Finding-Files-and-Directories-with-Special-Permissions.md).

## Scheduled tasks and services

- **Secure cron and systemd units.** Cron scripts, timer/unit files, and their directories writable only by root; use absolute paths in cron to defeat PATH hijacking; quote/validate wildcards. Closes [Cron Jobs and Systemd Timers](Cron-Jobs-and-Systemd-Timers/Cron-Jobs-and-Systemd-Timers.md) (and [Cron (Path)](Cron-Jobs-and-Systemd-Timers/Cron-(Path).md) / [Cron (Wildcards)](Cron-Jobs-and-Systemd-Timers/Cron-(Wildcards).md) / [Cron (File Overwrite)](Cron-Jobs-and-Systemd-Timers/Cron-(File-Overwrite).md)).

## Kernel, containers, and namespaces

- **Patch the kernel.** Closes [DirtyPipe CVE 2022 0847](DirtyPipe-CVE-2022-0847.md), [OverlayFS Privilege Escalation](OverlayFS-Privilege-Escalation.md), [Kernel Exploitation Using Dirty COW Vulnerability](Kernel-Exploitation-Using-Dirty-COW-Vulnerability.md), [PwnKit (CVE 2021 4034)](PwnKit-(CVE-2021-4034).md), [Baron Samedit CVE 2021 3156](Baron-Samedit-CVE-2021-3156.md).
- **Disable unprivileged user namespaces** where not needed (`kernel.unprivileged_userns_clone=0`); use cgroups v2; drop `CAP_SYS_ADMIN` and apply seccomp/AppArmor to containers. Closes [Namespace and Unshare Escape](Namespace-and-Unshare-Escape.md).
- **NFS:** export with `root_squash` (never `no_root_squash`). Closes [NFS Root Squashing](NFS-Root-Squashing.md).

## Credentials and sessions

- **No cleartext secrets** in configs, history, backups, or process arguments; restrict `/var/backups`, rotate keys, and protect SSH private keys (`0600`). Closes [Password Mining](Password-Mining/Password-Mining.md), [Configuration Files](Password-Mining/Configuration-Files.md), [SSH Keys and Configuration](Password-Mining/SSH-Keys-and-Configuration.md).
- **Do not run `screen`/`tmux` as root on shared hosts;** keep session sockets owner-only. Closes [Screen and Tmux Session Hijacking](Screen-and-Tmux-Session-Hijacking.md).

## Monitoring

- Enable **auditd** on `/etc/passwd`, SUID paths, and cron/unit files; deploy process monitoring; review logs. This is the telemetry that catches everything above.

## Related
- [Linux Privilege Escalation](README.md) — module MOC (each technique note has its own "Defense" section)
- [Linux Privilege Escalation Enumeration](Linux-Privilege-Escalation-Enumeration.md) — run it to verify the hardening holds
- [Critical Linux System File Permissions](Permissions-in-Linux/Critical-Linux-System-File-Permissions.md) — the permission baseline
