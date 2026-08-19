# Linux PrivEsc Lab Setup

A single bash script that turns one throwaway Linux VM into a practice range for every technique in this module — a vulnerable SUID binary, a misconfigured sudo rule, a writable cron job, a `cap_setuid` binary, weak `/etc/passwd` permissions, a docker-group user, and a spread of stored credentials. Run it once as root on a disposable VM, log in as the low-privileged `lowpriv` account it creates, and work through the technique notes against a target you fully control.

> [!warning]
> **Isolated lab only — this deliberately weakens the machine.** Every block introduces a real vulnerability. Run only on a snapshotted VM you own, on an isolated network. Take a snapshot first; the teardown reverts most changes but a snapshot is the reliable reset.

## Requirements

- A disposable Debian/Ubuntu or RHEL-family VM you own, **snapshotted**.
- Run the script as **root** (`sudo bash lab-setup.sh`).
- Docker is optional (only objective 6 in [Skills Assessment Part 2](Skills-Assessment-Part-2.md) needs it).

## The script

```bash
#!/usr/bin/env bash
# lab-setup.sh - provision a deliberately-vulnerable Linux privesc lab. Root only.
set -u
LAB=/opt/privesc-lab; mkdir -p "$LAB"

# 0. low-privileged practice user
id lowpriv &>/dev/null || useradd -m -s /bin/bash lowpriv && echo 'lowpriv:Lab_P@ss123' | chpasswd

# 1. Vulnerable SUID shell copy  -> [[SUID-Privilege-Escalation]]
cp /bin/bash "$LAB/bash-suid"; chmod 4755 "$LAB/bash-suid"

# 2. Misconfigured sudo: NOPASSWD on a GTFOBins binary  -> [[Sudo-Privilege-Escalation]]
echo 'lowpriv ALL=(ALL) NOPASSWD: /usr/bin/find, /usr/bin/env' > /etc/sudoers.d/lab
# env_keep LD_PRELOAD for the LD_PRELOAD lab  -> [[LD_PRELOAD-Privilege-Escalation-via-Misconfigured-sudo]]
echo 'Defaults env_keep += LD_PRELOAD' >> /etc/sudoers.d/lab
chmod 440 /etc/sudoers.d/lab

# 3. Writable cron job run as root every minute  -> [[Cron-(File-Overwrite)]]
mkdir -p "$LAB/cron"; cat > "$LAB/cron/backup.sh" <<'S'
#!/bin/bash
# lab backup job
S
chmod 777 "$LAB/cron/backup.sh"
echo "* * * * * root $LAB/cron/backup.sh" > /etc/cron.d/lab-backup

# 4. Binary with cap_setuid  -> [[Linux-Capabilities]]
cp "$(command -v python3)" "$LAB/python3-cap" 2>/dev/null && setcap cap_setuid+ep "$LAB/python3-cap" 2>/dev/null

# 5. Writable /etc/passwd  -> [[Critical-Linux-System-File-Permissions]]
chmod 666 /etc/passwd

# 6. docker group membership (if docker present)  -> [[Container-and-Docker-Escape]]
getent group docker >/dev/null && usermod -aG docker lowpriv

# 7. Stored credentials  -> [[Password-Mining]]
echo 'db_password = Sup3rS3cret!' > "$LAB/app.conf"; chmod 644 "$LAB/app.conf"           # [[Configuration-Files]]
sudo -u lowpriv bash -c 'echo "mysql -u root -pR00tDBpass" >> ~/.bash_history' 2>/dev/null # [[History-and-Logs]]
mkdir -p /var/backups; cp /etc/shadow /var/backups/shadow.bak 2>/dev/null; chmod 644 /var/backups/shadow.bak

echo "[*] Lab provisioned. Log in as lowpriv / Lab_P@ss123 and enumerate."
```

## Verify

As `lowpriv` (after `su lowpriv` or SSH):

```bash
id
sudo -l
find / -perm -4000 2>/dev/null | grep privesc-lab
getcap -r / 2>/dev/null | grep privesc-lab
ls -l /etc/passwd /etc/cron.d/lab-backup
```

Then run [Linux Privilege Escalation Enumeration](../Linux-Privilege-Escalation-Enumeration.md) — it should flag every seeded vector.

## Lab matrix

| Seeded weakness | Practise with |
|-----------------|---------------|
| `bash-suid` (SUID) | [SUID Privilege Escalation](../Permissions-in-Linux/SUID-Privilege-Escalation/SUID-Privilege-Escalation.md) |
| `sudo find/env` NOPASSWD | [Sudo Privilege Escalation](../SUDO-Privilege-Escalation/Sudo-Privilege-Escalation.md) (GTFOBins) |
| `env_keep LD_PRELOAD` | [LD_PRELOAD Privilege Escalation via Misconfigured sudo](../SUDO-Privilege-Escalation/LD_PRELOAD-Privilege-Escalation-via-Misconfigured-sudo.md) |
| writable root cron | [Cron (File Overwrite)](../Cron-Jobs-and-Systemd-Timers/Cron-(File-Overwrite).md) |
| `cap_setuid` python | [Linux Capabilities](../Linux-Capabilities.md) |
| writable `/etc/passwd` | [Critical Linux System File Permissions](../Permissions-in-Linux/Critical-Linux-System-File-Permissions.md) |
| docker group | [Container and Docker Escape](../Container-and-Docker-Escape.md) |
| stored creds | [Password Mining](../Password-Mining/Password-Mining.md) |

## Teardown

Restore the VM snapshot for a guaranteed reset, or run:

```bash
rm -rf /opt/privesc-lab /etc/sudoers.d/lab /etc/cron.d/lab-backup /var/backups/shadow.bak
chmod 644 /etc/passwd
gpasswd -d lowpriv docker 2>/dev/null; userdel -r lowpriv 2>/dev/null
```

## Related
- [Linux Privilege Escalation](../README.md) — module MOC this lab exercises end to end
- [Linux Privilege Escalation Enumeration](../Linux-Privilege-Escalation-Enumeration.md) — auto-discover everything this seeds
- [Skills Assessment Part 1](Skills-Assessment-Part-1.md) · [Skills Assessment Part 2](Skills-Assessment-Part-2.md) — challenges against this box
- [Linux Hardening](../Linux-Hardening.md) — the fix for every weakness above
