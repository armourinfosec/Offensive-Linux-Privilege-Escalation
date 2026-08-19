# Skills Assessment Part 1

A self-check on the **SUID, sudo, cron, and capabilities** half of this module, run against the box built by [Linux PrivEsc Lab Setup](Linux-PrivEsc-Lab-Setup.md). Provision the VM, log in as `lowpriv`, and work the objectives below without opening the technique notes first — reach for them only as hints. The goal is to internalise the enumerate → identify → exploit loop.

> [!warning]
> Run only against the disposable lab VM you provisioned and control. Snapshot first.

## Setup

Provision with [Linux PrivEsc Lab Setup](Linux-PrivEsc-Lab-Setup.md) and log in as `lowpriv` (`Lab_P@ss123`).

## Objectives

Reach `uid=0(root)` **four different ways**:

1. **Enumerate first.** Run [Linux Privilege Escalation Enumeration](../Linux-Privilege-Escalation-Enumeration.md) (or by hand). How many vectors does it flag? List them.
2. **SUID.** Find the SUID shell under `/opt/privesc-lab` and get root from it. What single flag makes a SUID `bash` keep its privileges? → hint: [SUID Privilege Escalation](../Permissions-in-Linux/SUID-Privilege-Escalation/SUID-Privilege-Escalation.md).
3. **Sudo + GTFOBins.** `sudo -l` shows two NOPASSWD binaries. Escalate with each (`find` and `env`). What is the GTFOBins one-liner for each? → hint: [Sudo Privilege Escalation](../SUDO-Privilege-Escalation/Sudo-Privilege-Escalation.md).
4. **LD_PRELOAD.** The sudoers file keeps `LD_PRELOAD`. Build a malicious shared object and get root via a sudo command. → hint: [LD_PRELOAD Privilege Escalation via Misconfigured sudo](../SUDO-Privilege-Escalation/LD_PRELOAD-Privilege-Escalation-via-Misconfigured-sudo.md).
5. **Writable cron.** Identify the root cron job and its writable script; append a payload and catch root on the next minute. → hint: [Cron (File Overwrite)](../Cron-Jobs-and-Systemd-Timers/Cron-(File-Overwrite).md).
6. **Capabilities.** Find the binary with `cap_setuid` and use it to become root. → hint: [Linux Capabilities](../Linux-Capabilities.md).

## Verify

```bash
id      # uid=0(root)
```

You pass Part 1 when you have reached root via **at least four** of objectives 2–6 and can explain, for each, the one misconfiguration that made it possible and the one-line fix (cross-check [Linux Hardening](../Linux-Hardening.md)).

## Related
- [Linux PrivEsc Lab Setup](Linux-PrivEsc-Lab-Setup.md) — provisions the target
- [Skills Assessment Part 2](Skills-Assessment-Part-2.md) — the kernel/credential/container half
- [Linux Privilege Escalation](../README.md) — the methodology being tested
- [SUID Privilege Escalation](../Permissions-in-Linux/SUID-Privilege-Escalation/SUID-Privilege-Escalation.md) · [Sudo Privilege Escalation](../SUDO-Privilege-Escalation/Sudo-Privilege-Escalation.md) · [Cron Jobs and Systemd Timers](../Cron-Jobs-and-Systemd-Timers/Cron-Jobs-and-Systemd-Timers.md) — vector families
