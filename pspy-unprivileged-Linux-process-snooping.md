# pspy - unprivileged Linux process snooping

`pspy` is a small, unprivileged command-line tool that monitors processes, short-lived commands and cron jobs on Linux by scanning `/proc` and using inotify on common system directories. It’s useful for post-exploit enumeration, CTFs, and local forensics — and defenders can look for its characteristic `/proc` scans and inotify activity.

`pspy` lets a non-root user observe runtime process activity on a Linux host in real time. It combines `/proc` inspection with inotify watchers to increase the chance of catching short-lived processes that would be missed by simple polling.

- GitHub: [DominicBreuker/pspy](https://github.com/DominicBreuker/pspy) — written in Go, GPL-3.0. Prebuilt binaries: `pspy64` (large static), `pspy64s` (smaller, libc-dependent), plus 32-bit `pspy32`/`pspy32s`.

## Key features

- Real-time printing of running process info (PID, UID, command line).

- Detects short-lived processes by triggering `/proc` scans on filesystem events (inotify) in directories such as `/usr`, `/tmp`, `/etc`, `/home`, `/var`, `/opt`.

- Runs entirely without root privileges — uses only information available to regular users via `/proc` and inotify.

- Lightweight and intended for quick local enumeration (post-exploit or forensic scenarios).

## Typical usage

Run as a normal user (example for 64-bit binary shipped as `pspy64`):

```bash
wget http://192.168.1.7/pspy64
```

```bash
chmod +x pspy64
```

- Basic run (default behavior); Starts with default recursive watchers and prints discovered processes/commands.

```bash
./pspy64
```

- Print processes and filesystem events, scan every 1 second (1000 ms); Good for catching cron jobs and short-lived processes.


```bash
./pspy64 -pf -i 1000
```

- Watch custom directories (two recursive, one non-recursive); Focus on an application tree + logs while avoiding noisy recursion on `/tmp`.

```bash
./pspy64 -r /opt/myapp -r /var/log -d /tmp
```

- Disable command printing; only show filesystem events; See what files processes touch without flooding output with full cmdlines.

```bash
./pspy64 -p=false -f
```

- Colorize output and show debug info; Interactive troubleshooting (inotify/permission errors, etc.).

```bash
./pspy64 -c --debug
```

### Then analyze the log:

- Run headless and capture to a file for later analysis

```bash
./pspy64 -pf -i 2000 > /tmp/pspy.log 2>&1 &
```

- Find root commands

```bash
grep 'UID=0' /tmp/pspy.log
```

- Find cron-related lines

```bash
grep -i cron /tmp/pspy.log
```

- View command lines

```bash
grep CMD /tmp/pspy.log | less
```

- Run the smaller binary on constrained targets; `*s` builds are smaller (useful for tight upload bandwidth).

```bash
chmod +x pspy64s && ./pspy64s -pf -i 1000
```

- Watch only a specific directory tree (replace defaults); Limit watchers when you only care about a single service/user.

```bash
./pspy64 -r /home/svcuser
```

### Filter live output (examples)

- show only root (UID 0) commands

```bash
./pspy64 -pf -i 1000 | grep 'UID=0'
```

- Show cron-related lines

```bash
./pspy64 -pf | grep -i cron
```

- Custom awk to extract PID and CMD (adjust separators for your output)

```bash
./pspy64 -pf | awk -F'\\|' '{print $1 " | " $3}'
```

## Flags reference

- `-p` : Print commands to stdout (enabled by default).
- `-f` : Print filesystem events to stdout (disabled by default).
- `-r` : Directories to watch recursively with inotify.
- `-d` : Directories to watch non-recursively with inotify.
- `-i` : Interval in milliseconds between procfs scans.
- `-c` : Color commands based on process UID.
- `--debug` : Print verbose error messages.

## How it detects short-lived processes

1. Sets inotify watchers on a set of directories that commonly see activity when processes start (`/usr`, `/tmp`, `/var`, `/home`, etc.).

2. When a filesystem event is observed, `pspy` triggers an immediate scan of `/proc` for new or changed processes.

3. This linkage of inotify events → targeted `/proc` scans increases the chance of logging short-lived processes that only exist for milliseconds.

Note: this technique greatly improves detection odds compared to blind timed polling, but cannot guarantee catching _every_ very-fast process.

## Use cases

- Post-exploitation enumeration and discovery of privileged cron jobs or helper scripts.

- Capture-The-Flag (CTF) challenges and workshops.

- Local forensic investigations to detect transient activity or secrets passed via command line.

## Security, detection & defensive guidance

`pspy` is detectable. Defensive teams can look for its characteristic behaviors:

- Repeated `/proc` directory scans from a non-root process. Excessive reading of `/proc/[0-9]*/cmdline`, `/proc/[0-9]*/environ`, etc., by a regular user is suspicious.

- Unusually broad inotify watches created by user processes (monitoring `/tmp`, `/var`, `/usr`, `/home`, etc.).

- Patterns of short-interval polling tied to filesystem events.


Mitigations and monitoring:

- Audit and alert on unusual `/proc` access patterns by non-root users.

- Monitor inotify watcher creation (tools/OS auditing can log this) and flag processes that watch many system directories.

- Limit sensitive data exposure: avoid placing secrets on command lines; use files with tight perms, environment variables with restricted access, or secure agents that don’t leak to `/proc`.

- Harden cron and privileged automation: restrict who can write cron jobs, and log cron job outputs centrally.


## Limitations & caveats

- Cannot guarantee capture of _every_ extremely fast process; some micro-lifetime processes may still slip through.

- Detection methods (above) will often find `pspy` activity — it’s not stealthy against attentive defenders.

- Legal/ethical: running `pspy` on systems you do not own/authorize may be illegal. Use only with permission.

## Example detection heuristic (conceptual)

- Alert if a non-root process reads more than X unique `/proc/*/cmdline` entries per minute.

- Alert on processes creating inotify watches on more than N sensitive directories (e.g., `/tmp`, `/var`, `/usr`, `/home`) within a short window.

## Related
- [Cron (File Overwrite)](Cron-Jobs-and-Systemd-Timers/Cron-(File-Overwrite).md) — exploit cron jobs pspy reveals
- [Cron (Wildcards)](Cron-Jobs-and-Systemd-Timers/Cron-(Wildcards).md) — exploit wildcard cron pspy reveals
- [Cron logs](Cron-Jobs-and-Systemd-Timers/Cron-logs.md) — alternative cron discovery
- [Systemd and Systemd Timers](Cron-Jobs-and-Systemd-Timers/Systemd-and-Systemd-Timers.md) — detect timer-driven processes
- Process Management in Linux — Linux process fundamentals
