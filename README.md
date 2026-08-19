# Offensive Linux Privilege Escalation

A structured, hands-on reference on **escalating from a low-privileged Linux foothold to root** — enumeration and methodology, sudo and SUID abuse, capabilities, cron and systemd timers, kernel exploits, container and namespace escapes, and credential mining — written from an offensive-security perspective (escalate, then detect and defend).

> [!WARNING]
> **Educational use only**
> These are personal study notes. Every technique here is documented for use **only against systems you own or are explicitly authorized to test** (your own lab, a CTF, an authorized engagement). Escalating privileges on a host you do not have written permission to assess is unlawful in most jurisdictions. Examples use lab placeholders (`10.10.14.7` attacker, a VM you control) — substitute your own.

## What's inside

- **50+ notes** organized by escalation vector, each in a consistent shape: concept → hands-on enumeration/exploitation (`bash`) → detection → defenses → related notes.
- **Full vector coverage** — automated enumeration (LinPEAS/LinEnum/pspy + an in-repo bash enum script), sudo misconfig & version bypasses (GTFOBins, LD_PRELOAD, Baron Samedit, `sudo -u#-1`), SUID/SGID & shared-library/PATH hijacking, Linux capabilities, cron & systemd-timer abuse, kernel LPEs (DirtyCow, DirtyPipe, OverlayFS, PwnKit), NFS `no_root_squash`, Docker/LXD group & namespace escapes, session/IPC abuse (screen/tmux, D-Bus), and credential mining (configs, history, backups, SSH keys, memory).
- A **methodology checklist**, a **hardening** consolidation, two guided **labs** + a **lab-setup** script, and two **skills assessments**.

## Map of Content

### Methodology & enumeration

| Note | Covers |
|------|--------|
| [Enumeration Script (bash)](Linux-Privilege-Escalation-Enumeration.md) | Dependency-free auto-discovery of every vector, mapped to its note |
| [Enumeration & Analysis Tools](Linux-Privilege-Escalation-Enumeration-and-Analysis-Tools.md) | LinPEAS, LinEnum, linux-smart-enum, pspy, exploit-suggester |
| [System & Kernel Enumeration](Linux-System-&-Kernel-Enumeration-Commands.md) · [User Details](Linux-User-Details.md) · [Applications & Services](Linux-Applications-and-Services-Enumeration.md) · [Network Interfaces](Network-Interfaces-and-Configuration-Enumeration.md) | Situational awareness |
| [Finding Last-Edited Files](Finding-Last-Edited-Files-in-Linux.md) · [pspy Process Snooping](pspy-unprivileged-Linux-process-snooping.md) | Spot changing files and root jobs |

### Sudo

| Note | Covers |
|------|--------|
| [Sudo Privilege Escalation (index)](SUDO-Privilege-Escalation/Sudo-Privilege-Escalation.md) | sudoers misconfig, shell escapes, GTFOBins |
| [Spawning Root via Sudo](SUDO-Privilege-Escalation/Spawning-Root-Access-via-Sudo-Privilege-Escalation.md) · [Custom binaries/scripts](SUDO-Privilege-Escalation/Sudo-Custom-binaries-scripts-Privilege-Escalation.md) | Exploiting allowed commands |
| [LD_PRELOAD via sudo](SUDO-Privilege-Escalation/LD_PRELOAD-Privilege-Escalation-via-Misconfigured-sudo.md) · [Version & Policy Bypasses](SUDO-Privilege-Escalation/Sudo-Version-and-Policy-Bypasses.md) | Env abuse; `sudo -u#-1`, Baron Samedit |

### SUID, permissions & capabilities

| Note | Covers |
|------|--------|
| [Permissions in Linux (index)](Permissions-in-Linux/Permissions-in-Linux.md) | SUID/SGID, ACLs, special permissions |
| [Finding & Reviewing SUID/SGID](Permissions-in-Linux/Finding-and-Reviewing-SUID-SGID.md) · [Special Permissions](Permissions-in-Linux/Finding-Files-and-Directories-with-Special-Permissions.md) · [Critical File Permissions](Permissions-in-Linux/Critical-Linux-System-File-Permissions.md) · [ACLs](Permissions-in-Linux/Access-Control-List-(ACL)-in-Linux.md) | Finding and abusing perms |
| [SUID Privilege Escalation (index)](Permissions-in-Linux/SUID-Privilege-Escalation/SUID-Privilege-Escalation.md) · [Shared-Library Misconfig](Permissions-in-Linux/SUID-Privilege-Escalation/Exploiting-Shared-Library-Misconfigurations.md) · [PATH Hijacking](Permissions-in-Linux/SUID-Privilege-Escalation/Path-Hijacking-Path-Abusing.md) | SUID exploitation |
| [Linux Capabilities](Linux-Capabilities.md) | `getcap`, `cap_setuid`, `cap_dac_*` |

### Cron & systemd timers

| Note | Covers |
|------|--------|
| [Cron Jobs & Systemd Timers (index)](Cron-Jobs-and-Systemd-Timers/Cron-Jobs-and-Systemd-Timers.md) | Scheduled-task escalation |
| [File Overwrite](Cron-Jobs-and-Systemd-Timers/Cron-(File-Overwrite).md) · [PATH](Cron-Jobs-and-Systemd-Timers/Cron-(Path).md) · [Wildcards](Cron-Jobs-and-Systemd-Timers/Cron-(Wildcards).md) · [Cron logs](Cron-Jobs-and-Systemd-Timers/Cron-logs.md) · [Systemd Timers](Cron-Jobs-and-Systemd-Timers/Systemd-and-Systemd-Timers.md) | Cron/timer techniques |

### Kernel exploits

| Note | Covers |
|------|--------|
| [Dirty COW](Kernel-Exploitation-Using-Dirty-COW-Vulnerability.md) · [DirtyPipe (CVE-2022-0847)](DirtyPipe-CVE-2022-0847.md) · [OverlayFS](OverlayFS-Privilege-Escalation.md) · [PwnKit (CVE-2021-4034)](PwnKit-(CVE-2021-4034).md) · [Baron Samedit (CVE-2021-3156)](Baron-Samedit-CVE-2021-3156.md) | Kernel/SUID-helper LPEs |

### Containers, NFS & IPC

| Note | Covers |
|------|--------|
| [Container & Docker Escape](Container-and-Docker-Escape.md) · [LXD/LXC Group](LXD-LXC-Group-Privilege-Escalation.md) · [Namespace & Unshare Escape](Namespace-and-Unshare-Escape.md) | Container/group/namespace escapes |
| [NFS Root Squashing](NFS-Root-Squashing.md) | `no_root_squash` to root |
| [Screen & Tmux Hijacking](Screen-and-Tmux-Session-Hijacking.md) · [D-Bus](D-Bus-Privilege-Escalation.md) | Session and IPC abuse |
| [MySQL UDF Exploitation](MySQL-User-Defined-Function-(UDF)-Exploitation.md) | DB-to-OS root |

### More techniques & recent CVEs

| Note | Covers |
|------|--------|
| [Sudo chroot (CVE-2025-32462/63)](Sudo-chroot-CVE-2025-32462-32463.md) · [udisks/PAM (CVE-2025-6018/19)](Udisks-PAM-Chain-CVE-2025-6018-6019.md) · [Below symlink (CVE-2025-27591)](Below-Symlink-CVE-2025-27591.md) | 2025 local-root CVEs |
| [Writable sudoers](SUDO-Privilege-Escalation/Writable-sudoers-Privilege-Escalation.md) · [SSH Agent Hijacking](SSH-Agent-Hijacking.md) · [Python Library-Path Hijacking](Python-Library-Path-Hijacking.md) | sudoers/agent/interpreter abuse |
| [at & systemd-run Jobs](Cron-Jobs-and-Systemd-Timers/At-and-Systemd-Run-Jobs.md) · [Rsync Wildcard Injection](Rsync-Wildcard-Injection.md) · [Logrotate (Logrotten)](Logrotate-Logrotten.md) · [Snap Dirty Sock](Snap-Dirty-Sock.md) | schedulers, wildcards, log races, snapd |

### Credential mining

| Note | Covers |
|------|--------|
| [Password Mining (index)](Password-Mining/Password-Mining.md) | Config files, history/logs, backups, SSH keys, memory, home dirs |

### Defense & labs

| Note | Covers |
|------|--------|
| [Linux Hardening](Linux-Hardening.md) | Defensive checklist closing every vector |
| [Labs](Labs/README.md) | Lab setup, guided walkthroughs, and skills assessments |
| [Flashcards](Flashcards/README.md) | Spaced-repetition revision decks (Q::A) |

## How to read

- **On GitHub** — every note is fully readable and its cross-references are **relative Markdown links** clickable in the GitHub web UI; tables and callouts render inline. Start here and follow the Map of Content.
- **Also great in [Obsidian](https://obsidian.md/)** — clone the repo and open the folder as a vault; the same relative links resolve, so click-through, backlinks, and graph view all work.

## Conventions

- Commands target a **Linux target** with a **Kali** attacker unless noted; adapt IPs, paths, and usernames.
- Addresses, credentials, and filenames are **lab placeholders** — replace them with your own.
- PoCs that were not run in-place are marked with a `# untested` comment.
- Every technique note pairs **detection** and **defense** guidance — documented to be understood and defended against, not just executed.

## License

Content is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) — you may share and adapt it with attribution. Published standalone at [armourinfosec/Offensive-Linux-Privilege-Escalation](https://github.com/armourinfosec/Offensive-Linux-Privilege-Escalation). All techniques are documented for **authorized testing and education only**; verify every command in an isolated lab before use.
