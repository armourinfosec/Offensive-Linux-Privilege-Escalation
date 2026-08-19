# Sudo Version and Policy Bypasses

**Beyond misconfigured sudoers rules, specific `sudo` *versions* carry bugs that bypass the policy entirely — so `sudo --version` is itself an enumeration step.** Where the sudoers file is tight, a vulnerable sudo binary can still grant root: an integer-underflow in the Runas user ID (CVE-2019-14287), the Baron Samedit heap overflow that needs no sudo rights at all, and the 2025 chroot flaws. This note collects the version-driven bypasses; misconfiguration abuse is covered in [Sudo Privilege Escalation](Sudo-Privilege-Escalation.md).

## Fingerprint sudo first

```bash
sudo --version | head -1     # compare against the CVEs below
sudo -l                      # what, if anything, you are allowed
```

## CVE-2019-14287 — `sudo -u#-1` Runas bypass

If a sudoers rule allows running a command as **any user except root** (e.g. `user ALL=(ALL, !root) /bin/bash`), sudo < 1.8.28 mishandles the user ID `-1` / `4294967295`, which resolves to **0 (root)**:

```bash
# rule: (ALL, !root) /bin/bash  -> still get root:
sudo -u#-1 /bin/bash
id      # uid=0(root)
```

## CVE-2021-3156 — Baron Samedit (no sudoers rights needed)

A heap buffer overflow in `sudoedit -s` affects sudo 1.8.2–1.8.31p2 and 1.9.0–1.9.5p1 and works for **any local user**, even one not in sudoers. Full walkthrough: [Baron Samedit CVE 2021 3156](../Baron-Samedit-CVE-2021-3156.md). Quick vulnerability check:

```bash
sudoedit -s '\' $(python3 -c 'print("A"*1000)')   # crash = likely vulnerable; clean error = patched
```

## CVE-2025-32462 / CVE-2025-32463 — sudo chroot flaws

Recent flaws in sudo's `--chroot`/environment handling allow root escalation on affected 1.9.x builds (see the module MOC's 2025-vulnerabilities list). Patch to current sudo.

## Policy-file weaknesses (pre-1.9.5 behaviours)

Older sudo defaults were more permissive around `env_keep`, `LD_PRELOAD`, and `secure_path`. If `env_reset` is off or `LD_PRELOAD` is preserved, escalate via [LD_PRELOAD Privilege Escalation via Misconfigured sudo](LD_PRELOAD-Privilege-Escalation-via-Misconfigured-sudo.md).

## Detection and defenses

- **Detection:** `sudo -u#-1`/`-u#4294967295` invocations, `sudoedit -s` crashes, sudo audit logs.
- **Defenses:** **keep sudo updated** (the single most important control), avoid `!root`-style negation rules, enforce `env_reset`, and remove `LD_PRELOAD` from `env_keep`.

## Related
- [Sudo Privilege Escalation](Sudo-Privilege-Escalation.md) — sudoers misconfiguration abuse
- [Baron Samedit CVE 2021 3156](../Baron-Samedit-CVE-2021-3156.md) — the no-rights heap overflow
- [LD_PRELOAD Privilege Escalation via Misconfigured sudo](LD_PRELOAD-Privilege-Escalation-via-Misconfigured-sudo.md) — env-based sudo abuse
- [Linux Privilege Escalation](../README.md) — module MOC
