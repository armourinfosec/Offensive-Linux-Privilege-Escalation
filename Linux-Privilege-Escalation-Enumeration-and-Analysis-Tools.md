# Linux Privilege Escalation Enumeration and Analysis Tools

## LinPEAS

- LinPEAS (Linux Privilege Escalation Awesome Script) is a comprehensive shell script created by Carlos Polop that automates the discovery of privilege escalation opportunities across Linux, Unix, and macOS systems. It scans for misconfigured sudo rules, writable paths, SUID/SGID binaries, kernel vulnerabilities, and service weaknesses.

[LinPEAS - Linux Privilege Escalation Awesome Script](https://github.com/peass-ng/PEASS-ng/tree/master/linPEAS)

```bash
wget https://github.com/peass-ng/PEASS-ng/releases/latest/download/linpeas.sh
```

- 64 bit

```bash
wget https://github.com/peass-ng/PEASS-ng/releases/latest/download/linpeas_linux_amd64 -O linpeas_linux_amd64
```

```bash
wget http://192.168.1.7/linpeas_linux_amd64 -O /tmp/linpeas_linux_amd64
```

- 32 bit

```bash
wget https://github.com/peass-ng/PEASS-ng/releases/latest/download/linpeas_linux_386 -O linpeas_linux_386
```


```bash
wget http://192.168.1.7/linpeas_linux_386 -O /tmp/linpeas_linux_386
```

```bash
chmod +x /tmp/linpeas_linux_amd64
```

```bash
/tmp/linpeas_linux_amd64
```

## LinEnum

- LinEnum automates local Linux enumeration to help identify privilege escalation vectors. It checks filesystem permissions, kernel exploits, cron jobs, PATH issues, and sensitive configurations. It is maintained on GitHub by rebootuser.

**Installation and usage:**

```bash
wget https://raw.githubusercontent.com/rebootuser/LinEnum/refs/heads/master/LinEnum.sh -O /tmp/LinEnum.sh
```

```bash
chmod +x /tmp/LinEnum.sh
```

```bash
/tmp/LinEnum.sh
```

## Linux Exploit Suggester (LES)

- LES inspects system kernel details and package versions to suggest local privilege escalation exploits that match known vulnerabilities. It is developed by The Z-Labs and is ideal for quick exploit checks on compromised Linux hosts.

**Installation and usage:**

```bash
wget https://raw.githubusercontent.com/mzet-/linux-exploit-suggester/master/linux-exploit-suggester.sh -O /tmp/linux-exploit-suggester.sh
```

```bash
chmod +x /tmp/les.sh
```

```bash
/tmp/les.sh
```

## Linuxprivchecker.py

- This Python script, originally by Mike Czumak (SecuritySift) and maintained by Michael Contino (@Sleventyeleven), collects detailed system information to highlight potential privilege escalation paths such as clear-text passwords, misconfigured services, and writable executables.

**Installation and usage:**

```bash
wget https://raw.githubusercontent.com/sleventyeleven/linuxprivchecker/master/linuxprivchecker.py -O /tmp/linuxprivchecker.py
```

```bash
python /tmp/linuxprivchecker.py
```

## Learning and Reference Resources

| Resource | Description |
| :-- | :-- |
| [HackTricks Privilege Escalation Checklist](https://book.hacktricks.xyz/linux-unix/linux-privilege-escalation-checklist) | Comprehensive guide explaining privilege escalation tactics and evidence to look for across Linux environments. |
| [GTFOBins](https://gtfobins.github.io) | Curated repository of Unix binaries that can be exploited for privilege escalation, file uploads, command execution, or persistence. |
| [g0tmi1k Blog – Linux Privilege Escalation Basics](https://blog.g0tmi1k.com/2011/08/basic-linux-privilege-escalation/) | Classic guide summarizing manual Linux privilege escalation steps and techniques. |
| [TryHackMe – Linux Privilege Escalation Lab](https://tryhackme.com/room/linprivesc) | Hands-on lab walkthrough for practicing privilege escalation and understanding Linux capabilities. |

> These tools and resources are essential for security professionals, penetration testers, and learners practicing ethical privilege escalation assessment safely within lab environments.

## Related
- [Linux System & Kernel Enumeration Commands](Linux-System-&-Kernel-Enumeration-Commands.md) — manual kernel enumeration
- [Linux Applications and Services Enumeration](Linux-Applications-and-Services-Enumeration.md) — manual service enumeration
- [Finding and Reviewing SUID SGID](Permissions-in-Linux/Finding-and-Reviewing-SUID-SGID.md) — manual SUID hunting
- [Kernel Exploitation Using Dirty COW Vulnerability](Kernel-Exploitation-Using-Dirty-COW-Vulnerability.md) — exploit a kernel finding
- [Linux Privilege Escalation](README.md) — parent privesc overview
