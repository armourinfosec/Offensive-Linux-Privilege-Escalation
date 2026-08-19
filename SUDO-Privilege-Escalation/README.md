# SUDO Privilege Escalation

Sudo privilege escalation occurs when users exploit sudo command misconfigurations or vulnerabilities to execute commands with elevated…

## Notes
- [Sudo Privilege Escalation](Sudo-Privilege-Escalation.md) — folder overview
- [LD_PRELOAD Privilege Escalation via Misconfigured sudo](LD_PRELOAD-Privilege-Escalation-via-Misconfigured-sudo.md) — The LD_PRELOAD environment variable can be abused to escalate privileges on a misconfigured sudo setup, specifically when users are…
- [Spawning Root Access via Sudo Privilege Escalation](Spawning-Root-Access-via-Sudo-Privilege-Escalation.md) — Method 1 - Specially Crafted RPM Package
- [Sudo Custom Binaries / Scripts Privilege Escalation](Sudo-Custom-binaries-scripts-Privilege-Escalation.md) — This guide explains common privilege-escalation scenarios involving custom binaries or scripts allowed to run as root via /etc/sudoers.
- [Sudo Version and Policy Bypasses](Sudo-Version-and-Policy-Bypasses.md) — If a sudoers rule allows running a command as **any user except root** (e.g.
- [Writable sudoers Privilege Escalation](Writable-sudoers-Privilege-Escalation.md) — Also check whether /etc/sudoers #includedirs a directory you can write to.

## Navigation
- [Linux Privilege Escalation (module root)](../README.md)
