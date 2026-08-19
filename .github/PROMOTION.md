# Share Kit — Offensive Linux Privilege Escalation

**Repo:** https://github.com/armourinfosec/Offensive-Linux-Privilege-Escalation
**License:** CC BY 4.0 · **By:** Armour Infosec

Copy-paste blocks per platform. Facts used: 50+ hands-on notes on escalating from a low-privileged Linux
foothold to root, organized by vector — automated enumeration (LinPEAS/LinEnum/pspy plus an in-repo bash
enum script), sudo misconfiguration and version bypasses (GTFOBins, LD_PRELOAD, Baron Samedit CVE-2021-3156,
`sudo -u#-1` CVE-2019-14287), SUID/SGID and shared-library/PATH hijacking, Linux capabilities (`cap_setuid`
et al.), cron and systemd-timer abuse, kernel LPEs (Dirty COW, DirtyPipe CVE-2022-0847, OverlayFS, PwnKit
CVE-2021-4034), NFS `no_root_squash`, Docker/LXD group and namespace/`unshare` escapes, session/IPC abuse
(screen/tmux hijack, D-Bus), MySQL UDF, and credential mining (configs, history, backups, SSH keys, memory).
Includes a methodology checklist, a hardening consolidation, a lab-setup script, two guided labs, and two
skills assessments. Each note pairs exploitation with detection and defensive guidance. Supports OSCP, PNPT,
CEH, and eJPT preparation. Every technique is documented for authorized testing only — your own lab, a CTF,
or an engagement you have permission to run.

---

## LinkedIn

🐧🔒 Offensive Linux Privilege Escalation — open, hands-on study notes

We've published a free, practical knowledge base for **escalating from a low-privileged Linux foothold to root** — the part of every engagement that starts the moment you land a shell.

50+ notes covering:
• Enumeration & methodology — LinPEAS/LinEnum/pspy plus a dependency-free bash enum script
• Sudo — GTFOBins, LD_PRELOAD, Baron Samedit, `sudo -u#-1`
• SUID/SGID, shared-library & PATH hijacking, and Linux capabilities
• Cron & systemd timers, NFS `no_root_squash`
• Kernel LPEs — Dirty COW, DirtyPipe, OverlayFS, PwnKit
• Container & namespace escapes — Docker/LXD groups, `unshare`, cgroups
• Credential mining — configs, history, backups, SSH keys, memory
• A hardening checklist, a lab-setup script, guided labs, and skills assessments

Every technique pairs exploitation with detection and defensive guidance, and targets a host you own or are authorized to test. Maps to OSCP, PNPT, CEH. Licensed CC BY 4.0 — free to use and share with attribution.

🔗 https://github.com/armourinfosec/Offensive-Linux-Privilege-Escalation

⭐ Star it, share it, and open an issue if you spot something to improve.

By Armour Infosec — offensive security, done responsibly.

#LinuxSecurity #PrivilegeEscalation #PenetrationTesting #RedTeam #OSCP #InfoSec #CyberSecurity #Linux #EthicalHacking

---

## X / Twitter

🐧🔒 Free & open: Offensive Linux Privilege Escalation.

50+ hands-on notes — enumeration, sudo/SUID/capabilities, cron, kernel LPEs (DirtyPipe/OverlayFS/PwnKit), container & namespace escapes, credential mining. Enum script + lab-setup + assessments. CC BY 4.0.

👉 https://github.com/armourinfosec/Offensive-Linux-Privilege-Escalation

⭐ if it's useful.
#LinuxSecurity #PrivEsc #OSCP #RedTeam

### X thread (optional)
1/ We open-sourced our Offensive Linux Privilege Escalation notes — 50+ notes, every vector, free under CC BY 4.0. 🧵
2/ It starts with a methodology: land a shell, run `id`/`sudo -l` + LinPEAS (or our bash enum script), and match findings to vectors.
3/ Sudo is the fast win: GTFOBins shell escapes, LD_PRELOAD, Baron Samedit (no sudo rights needed), `sudo -u#-1`.
4/ SUID/SGID + capabilities: GTFOBins SUID, `cap_setuid`, shared-library and PATH hijacking.
5/ Scheduled jobs: writable cron scripts, PATH and wildcard injection, systemd timers — caught live with pspy.
6/ Kernel LPEs: Dirty COW, DirtyPipe, OverlayFS, PwnKit — reliable roots on unpatched hosts.
7/ Containers: Docker/LXD group escapes, `unshare`/namespace and cgroups `release_agent` — plus credential mining.
8/ Every note has detection + defenses, and there's a lab-setup script + two skills assessments. ⭐ https://github.com/armourinfosec/Offensive-Linux-Privilege-Escalation

---

## Facebook

🐧🔒 New & free: Offensive Linux Privilege Escalation

A hands-on study guide for escalating from a low-privileged Linux foothold to root — 50+ notes spanning enumeration, sudo, SUID, capabilities, cron/timers, kernel exploits, container escapes, and credential mining, each with detection and defensive guidance.

Open to everyone under CC BY 4.0. Clone it, learn from it, contribute to it.

👉 https://github.com/armourinfosec/Offensive-Linux-Privilege-Escalation

— Armour Infosec

---

## Instagram (caption)

🐧🔒 Free & open-source: Offensive Linux Privilege Escalation

50+ hands-on notes on getting from a low-priv Linux shell to root — sudo, SUID, capabilities, cron, kernel LPEs, container escapes, credential mining. Enum script + labs + assessments.

Link in bio 👉 grab it on GitHub (armourinfosec). CC BY 4.0.

.
.
#linux #privesc #pentesting #redteam #oscp #cybersecurity #infosec #kalilinux #ctf #armourinfosec

---

## YouTube (community post / video description)

🐧🔒 Offensive Linux Privilege Escalation — free, open study notes

We've published our full 50+ note reference on escalating from a low-privileged Linux foothold to root: enumeration and methodology, sudo misconfig and version bypasses, SUID/SGID and PATH/shared-library hijacking, Linux capabilities, cron and systemd timers, kernel LPEs (Dirty COW, DirtyPipe, OverlayFS, PwnKit), NFS root-squashing, Docker/LXD group and namespace escapes, session/IPC abuse, and credential mining — plus a hardening checklist, a lab-setup script, two guided labs, and two skills assessments.

Every technique pairs exploitation with detection and defenses. Licensed CC BY 4.0, free to use and share. For authorized testing only.

🔗 GitHub: https://github.com/armourinfosec/Offensive-Linux-Privilege-Escalation
🌐 Website: https://www.armourinfosec.com

---

## Discord / Telegram / Slack

📢 **Offensive Linux Privilege Escalation** — free & open

50+ hands-on notes covering every Linux privesc vector: enumeration (LinPEAS/pspy + a bash enum script), sudo (GTFOBins/LD_PRELOAD/Baron Samedit), SUID/capabilities, cron & timers, kernel LPEs (DirtyPipe/OverlayFS/PwnKit), NFS, Docker/LXD & namespace escapes, and credential mining. Lab-setup + 2 assessments, each with detection & defenses. CC BY 4.0.

🔗 https://github.com/armourinfosec/Offensive-Linux-Privilege-Escalation

Contributions & feedback welcome — open an issue or PR. ⭐ the repo if it helps!

---

## Reddit (e.g. r/oscp, r/netsec, r/linux, r/AskNetsec, r/cybersecurity)

**Title:** Free, open study notes: Offensive Linux Privilege Escalation (50+ notes, every vector, CC BY 4.0)

**Body:**
Sharing an open knowledge base we put together for Linux privilege escalation — the part of every engagement that starts the moment you land a low-priv shell.

It's 50+ hands-on notes, organized by vector: enumeration and a methodology checklist (LinPEAS/LinEnum/pspy plus a dependency-free bash enum script), sudo misconfiguration and version bypasses (GTFOBins, LD_PRELOAD, Baron Samedit, `sudo -u#-1`), SUID/SGID and shared-library/PATH hijacking, Linux capabilities, cron and systemd-timer abuse, kernel LPEs (Dirty COW, DirtyPipe, OverlayFS, PwnKit), NFS `no_root_squash`, Docker/LXD group and namespace/`unshare` escapes, session/IPC abuse (screen/tmux, D-Bus), MySQL UDF, and credential mining.

Every note pairs exploitation with detection and defensive guidance, there's a methodology checklist and a hardening consolidation, and the Labs include a lab-setup script, two guided walkthroughs, and two skills assessments. Useful for OSCP/PNPT/CEH prep. Licensed CC BY 4.0, free to use, adapt, and share. Documented for authorized testing only.

Repo: https://github.com/armourinfosec/Offensive-Linux-Privilege-Escalation

Feedback, issues, and PRs welcome.

---

## WhatsApp / SMS

🐧 Free open-source repo: *Offensive Linux Privilege Escalation* — 50+ hands-on notes on going from a low-priv Linux shell to root (sudo, SUID, capabilities, cron, kernel LPEs, container escapes, credential mining). Lab-setup + assessments. CC BY 4.0.
👉 https://github.com/armourinfosec/Offensive-Linux-Privilege-Escalation

---

## Email / Newsletter

**Subject:** Free & open: Offensive Linux Privilege Escalation (50+ hands-on notes)

Hi there,

We've just published a free, open-source knowledge base: **Offensive Linux Privilege Escalation**.

It's a hands-on reference for escalating from a low-privileged Linux foothold to root — the problem that surfaces the moment you land a shell. It spans enumeration and methodology, sudo misconfiguration and version bypasses, SUID/SGID and PATH/shared-library hijacking, Linux capabilities, cron and systemd timers, kernel LPEs (Dirty COW, DirtyPipe, OverlayFS, PwnKit), NFS root-squashing, Docker/LXD group and namespace escapes, session/IPC abuse, and credential mining — plus a hardening checklist, a lab-setup script, two guided labs, and two skills assessments.

Every technique pairs exploitation with detection and defenses, maps well to OSCP/PNPT/CEH preparation, and the whole thing is licensed CC BY 4.0 — free to use, adapt, and share with attribution. It is documented for authorized testing only.

Explore it here: https://github.com/armourinfosec/Offensive-Linux-Privilege-Escalation

If it's useful, a ⭐ on GitHub helps others find it. Feedback, issues, and pull requests are always welcome.

— The Armour Infosec Team
https://www.armourinfosec.com

---

## One-liner (chat / DM)

Sharing a free, open study repo on Linux privilege escalation — 50+ hands-on notes from low-priv shell to root (sudo, SUID, capabilities, cron, kernel LPEs, container escapes, credential mining), CC BY 4.0: https://github.com/armourinfosec/Offensive-Linux-Privilege-Escalation

---

## Official links (for reference)

- Repo: https://github.com/armourinfosec/Offensive-Linux-Privilege-Escalation
- Website: https://www.armourinfosec.com
- LinkedIn: https://www.linkedin.com/company/armourinfosec
- X: https://x.com/ArmourInfosec
- YouTube: https://www.youtube.com/c/TheHackersWorld
- Facebook: https://www.facebook.com/armourinfosec
- Email: info@armourinfosec.com
