# Finding Last Edited Files in Linux

Recently modified files are a fast route to what matters on a host during privilege escalation: a config an admin just touched, a script a cron job rewrites, a credential file dropped by an installer, or a world-writable file a root process consumes. Sorting the filesystem by modification time turns "where do I even look?" into a short, ranked list — pair it with [pspy unprivileged Linux process snooping](pspy-unprivileged-Linux-process-snooping.md) to catch files that change *while you watch*.

## Find recently modified files

```bash
# files modified in the last 10 minutes, anywhere readable
find / -type f -mmin -10 2>/dev/null

# modified in the last day, excluding noisy pseudo-filesystems
find / -type f -mtime -1 2>/dev/null | grep -vE '^/(proc|sys|run)/'

# newest files under a directory, sorted
ls -lat /etc /var/www /opt /home 2>/dev/null | head
```

`-mmin`/`-mtime` filter by content-modification time; `-cmin`/`-ctime` catch permission/ownership changes (metadata), which reveal files an attacker or script recently `chmod`/`chown`ed.

## Watch for files changing in real time

A cron job or root service that rewrites a file every minute is a classic escalation target. Catch it by repeatedly diffing the newest files, or use `pspy` to see the process that writes them:

```bash
# poll: what changed in the last minute, every few seconds
watch -n 5 'find /etc /opt /var -type f -mmin -1 2>/dev/null'

# inotify (if available) to watch a specific dir live
inotifywait -m -r /opt 2>/dev/null
```

## Why it matters

- A **writable** file that a **root** process reads or executes on a timer is a direct escalation — cross-check hits against [Cron Jobs and Systemd Timers](Cron-Jobs-and-Systemd-Timers/Cron-Jobs-and-Systemd-Timers.md) and [Finding Files and Directories with Special Permissions](Permissions-in-Linux/Finding-Files-and-Directories-with-Special-Permissions.md).
- Freshly written config or backup files often contain credentials — feed them to [Configuration Files](Password-Mining/Configuration-Files.md) and [History and Logs](Password-Mining/History-and-Logs.md).

## Related
- [Linux Privilege Escalation](README.md) — module MOC
- [pspy unprivileged Linux process snooping](pspy-unprivileged-Linux-process-snooping.md) — see the process behind a changing file
- [Cron Jobs and Systemd Timers](Cron-Jobs-and-Systemd-Timers/Cron-Jobs-and-Systemd-Timers.md) — scheduled writers are prime targets
- [Finding Files and Directories with Special Permissions](Permissions-in-Linux/Finding-Files-and-Directories-with-Special-Permissions.md) — combine mtime with permission hunting
- [Configuration Files](Password-Mining/Configuration-Files.md) — mine freshly modified configs for secrets
