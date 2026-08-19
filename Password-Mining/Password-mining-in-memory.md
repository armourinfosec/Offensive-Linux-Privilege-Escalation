# Password Mining in Memory

Credentials that never touch disk still pass through memory — a process's command line, its environment, and its heap can all hold plaintext passwords, tokens, and keys. When config-file and history mining come up empty, the running process table and process memory are the next place to look, and much of it is readable without root for your own processes and, in some cases, others'.

## Command lines and environment

Passwords passed as arguments are visible to every user in `/proc`:

```bash
# full command lines - catches `mysql -pSecret`, `curl -u user:pass`, etc.
ps auxww | grep -iE 'pass|pwd|token|key|-p ' | grep -v grep

# a process's environment (readable for your own; root's needs privilege)
cat /proc/<pid>/environ | tr '\0' '\n' | grep -iE 'pass|token|secret|key'
```

`pspy` catches short-lived processes (a cron job running `mysqldump -p...`) that `ps` misses — see [pspy unprivileged Linux process snooping](../pspy-unprivileged-Linux-process-snooping.md).

## Reading process memory

If you can read a process's memory (your own, or any with `SYS_PTRACE`/root), dump and grep it:

```bash
# dump readable regions of a process and search for strings
pid=<pid>
grep -aoE '.{0,20}(pass|secret|token).{0,20}' /proc/$pid/mem 2>/dev/null
# or with gdb: gcore <pid>  then  strings core.<pid> | grep -i pass
```

Browser, VPN, and agent processes frequently hold session tokens and passphrases in memory.

## Swap and core dumps

```bash
sudo strings /dev/sda2 2>/dev/null | grep -i password   # swap partition (needs read access)
ls -la /var/crash /var/lib/systemd/coredump 2>/dev/null  # core dumps may contain secrets
```

## Related
- [Password Mining](Password-Mining.md) — folder hub for credential discovery
- [pspy unprivileged Linux process snooping](../pspy-unprivileged-Linux-process-snooping.md) — catch secrets in transient process args
- [History and Logs](History-and-Logs.md) — the on-disk counterpart
- [Configuration Files](Configuration-Files.md) — where these same secrets often also live at rest
- [Linux Privilege Escalation](../README.md) — module MOC
