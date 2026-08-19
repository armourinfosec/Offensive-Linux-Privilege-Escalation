# Flashcards — Linux PrivEsc Enumeration and Foundations

Spaced-repetition deck covering the enumeration and foundation half of the module. Uses the Obsidian spaced-repetition `Question::Answer` format.

## First steps

What is the single most useful first command after landing a Linux shell?::`id` — it shows your uid/gid and, crucially, group memberships like `docker`, `lxd`, `sudo`, or `disk` that can be instant escalations.
Why run `sudo -l` early?::It lists what commands you may run via sudo (even without a password) — a permitted GTFOBins binary or a preserved `LD_PRELOAD` is often the fastest path to root.
Which two commands fingerprint the kernel for exploit selection?::`uname -a` and `cat /proc/version` — feed the version to linux-exploit-suggester to flag DirtyPipe/OverlayFS/DirtyCow.
Where do you check the distro and version?::`cat /etc/os-release` (or `lsb_release -a`).

## Users, groups, and permissions

Why is membership in the `docker` group root-equivalent?::You can launch a container that bind-mounts the host `/` and read/write it as root — no exploit needed.
What does an SUID bit mean and how do you find SUID binaries?::The file runs with its **owner's** privileges (root if root-owned). Find them with `find / -perm -4000 -type f 2>/dev/null`, then check GTFOBins.
What is the difference between SUID and SGID?::SUID (`-perm -4000`) runs as the file owner; SGID (`-perm -2000`) runs with the file's group.
Why is a writable `/etc/passwd` game over?::You can add a second root user (uid 0) with a password hash you control (`openssl passwd`), then `su` to it.
Which command lists file capabilities, and which cap is a direct root?::`getcap -r / 2>/dev/null`; `cap_setuid` lets a process set uid 0 — e.g. a `cap_setuid` python becomes root.

## Scheduled tasks and services

Where do you look for cron jobs?::`/etc/crontab`, `/etc/cron.d/*`, `/etc/cron.{hourly,daily,weekly,monthly}/`, and per-user `crontab -l`.
How do you catch scheduled/short-lived root jobs without log access?::`pspy` — it snoops process and cron activity as an unprivileged user, revealing commands and timing.
What makes a cron job exploitable?::A root-run job that executes a script (or resolves a binary via a writable PATH, or globs a writable directory) you can modify.

## Enumeration tooling

Name three automated Linux privesc enumeration scripts.::LinPEAS, LinEnum, and linux-smart-enumeration (LSE); plus `pspy` for live process monitoring.
What is GTFOBins?::A catalogue of standard Unix binaries and how each can be abused (SUID, sudo, capabilities) to break out to a shell or escalate.
Why keep a dependency-free enumeration option?::On minimal/offline hosts you cannot fetch LinPEAS — a pure-bash script (or manual `sudo -l`/`find`/`getcap`) still finds the vectors.

## Files and credentials

How do you find world-writable files?::`find / -perm -0002 -type f 2>/dev/null` (add `-not -path '/proc/*'` etc. to cut noise).
Where do stored credentials commonly hide?::Config files (`*.conf`/`*.env`/`web.config`), shell history (`~/.bash_history`), backups (`/var/backups`), SSH keys, and process memory/args.
How do you find recently modified files, and why?::`find / -mmin -10 -type f 2>/dev/null` — a file a root job just rewrote, or an admin just touched, is often the escalation target.
