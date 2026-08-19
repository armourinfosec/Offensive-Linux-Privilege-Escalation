# Cron logs

Cron logs tell you which scheduled jobs actually run, when, and as whom — turning a guess about a cron-based escalation into a confirmed target. Before spending time on a writable script, confirm root really executes it on a schedule; the logs (or `pspy` when logging is off) give you that proof and the exact timing to plan your window.

## Where cron logging lives

```bash
# Debian/Ubuntu
grep -i cron /var/log/syslog
cat /var/log/cron.log 2>/dev/null

# RHEL/CentOS/Fedora
cat /var/log/cron 2>/dev/null

# systemd journal (works on most modern distros)
journalctl -u cron -u crond --no-pager 2>/dev/null
journalctl _COMM=cron --no-pager 2>/dev/null
```

Each entry shows the user, the command, and the timestamp — e.g. `CRON[1234]: (root) CMD (/opt/backup.sh)`, which tells you `root` runs `/opt/backup.sh`. If that script or its directory is writable, you have an escalation ([Cron (File Overwrite)](Cron-(File-Overwrite).md), [Cron (Path)](Cron-(Path).md)).

## When logs are unavailable

Cron logging is often disabled or unreadable by a low-priv user. Fall back to live process snooping, which needs no privileges and reveals jobs the crontabs do not show (system timers, per-user crons, jobs run by other schedulers):

```bash
./pspy64 -pf -i 1000     # watch commands as they fire, with PID/UID
```

See [pspy unprivileged Linux process snooping](../pspy-unprivileged-Linux-process-snooping.md).

## Correlate with the crontabs

```bash
cat /etc/crontab /etc/cron.d/* 2>/dev/null
ls -la /etc/cron.{d,daily,hourly,weekly,monthly} 2>/dev/null
crontab -l 2>/dev/null
```

Match a log entry to its crontab source, then check whether the target script/PATH is attacker-writable.

## Related
- [Cron Jobs and Systemd Timers](Cron-Jobs-and-Systemd-Timers.md) — folder hub for scheduled-task escalation
- [pspy unprivileged Linux process snooping](../pspy-unprivileged-Linux-process-snooping.md) — see cron jobs without log access
- [Cron (File Overwrite)](Cron-(File-Overwrite).md) · [Cron (Path)](Cron-(Path).md) · [Cron (Wildcards)](Cron-(Wildcards).md) — the exploitation techniques
- [Linux Privilege Escalation](../README.md) — module MOC
