# Linux Applications & Services Enumeration

This document is an expanded, plain Markdown cheat sheet for enumerating applications, packages, processes, and services on Linux systems. It is intended for system administration, troubleshooting, auditing, and penetration-testing reconnaissance. Replace or adapt commands according to the target distribution and privileges.

## Executables and Common Paths

- List files in standard directories where executables and scripts are typically stored. These give a high-level view of installed applications and custom binaries.

```bash
ls -alh /usr/bin/
```

```bash
ls -alh /bin/
```

```bash
ls -alh /usr/sbin/
```

```bash
ls -alh /sbin/
```

```bash
ls -alh /usr/local/bin/
```

```bash
ls -alh /usr/local/sbin/
```

```bash
ls -alh /opt/
```

- if snap is installed

```bash
ls -alh /snap/bin/
```

- Search for suid/sgid files (useful in audits):

```bash
find / -perm /6000 -type f -exec ls -ldb {} + 2>/dev/null
```

- Get files modified recently (last 7 days):

```bash
find / -type f -mtime -7 -maxdepth 4 2>/dev/null
```


## Package Management

### Debian / Ubuntu (APT / dpkg)

 - List installed packages (high level)

```bash
dpkg -l
```

- List installed packages (APT)

```bash
apt list --installed
```

- Version info and repo

```bash
apt-cache policy <package>
```

- Cached .deb files

```bash
ls -lha /var/cache/apt/archives/
```

- Inspect a specific package:

```bash
dpkg -s <package-name>
```
- List package files

```bash
dpkg -L <package-name>
```

### RHEL / CentOS / Fedora (RPM / DNF / YUM)

- List installed rpm packages

```bash
rpm -qa
```

- Show package details

```bash
rpm -qi <package>
```

- List package files

```bash
rpm -ql <package>
```

- YUM cache (varies by distro/version)

```bash
ls -alh /var/cache/yum/*
```

- With DNF

```bash
dnf list installed
```

### Arch Linux (pacman)

 - List installed packages

```bash
pacman -Q
```
- Show package info

```bash
pacman -Qi <package>
```

### Search for specific packages or services

```bash
rpm -qa | grep -i mysql
```

```bash
dpkg -l | grep -i mysql
```


## Process Enumeration

### Basic process lists:

- BSD-style output; includes CPU/MEM

```bash
ps aux
```

- Full-format listing

```bash
ps -ef
```

### Filter by user:

- Processes started by root (column order dependent)

```bash
ps aux | grep ^root
```

```bash
ps -ef | awk '$1=="root" {print}'
```

- not run by root

```bash
ps aux | grep -v root
```

### Tree view and parents:

- Process tree with pids

```bash
pstree -p
```

- Tree-like view using ps

```bash
ps faux --forest
```

### Real-time monitoring:

- built-in

```bash
top
```

- Improved, interactive (install if needed)

```bash
htop
```

### Investigate a PID:

```bash
ls -l /proc/<PID>
```

```bash
cat /proc/<PID>/cmdline
```

```bash
cat /proc/<PID>/environ
```

```bash
readlink -f /proc/<PID>/exe
```

 - Open files for process

```bash
lsof -p <PID>
```

### Look for suspicious or unusual processes (examples):

```bash
ps aux | egrep -i "wget|curl|nc|bash -i|/tmp/|/var/tmp/"
```


## Service Management

### systemd (modern systems)

- List units and services:

```bash
systemctl list-units --type=service --all
```

```bash
systemctl list-units --type=service --state=running
```

- Enabled / Disabled

```bash
systemctl list-unit-files --type=service
```

- Check a specific service:

```bash
systemctl status apache2.service
```

```bash
systemctl start|stop|restart apache2.service
```

```bash
systemctl enable|disable apache2.service
```

- View unit files and drop-ins:

```bash
ls -alh /usr/lib/systemd/system/
```

```bash
ls -alh /etc/systemd/system/
```

 - Show Combined unit + drop-ins

```bash
systemctl cat <unit>.service
```

- Filter running services:

```bash
systemctl | grep running
```

### SysVinit (/etc/init.d)

- Older systems use init scripts located in `/etc/init.d/`:

```bash
ls -alh /etc/init.d/
```

```bash
/etc/init.d/apache2 status
```

```bash
/etc/init.d/apache2 start|stop|restart
```

- Check runlevel symlinks:

```bash
ls -alh /etc/rc*.d/
```

### chkconfig

- View runlevel configuration and toggle services:

```bash
chkconfig --list
```

```bash
chkconfig httpd on
```

```bash
chkconfig --level 35 httpd on
```

### Upstart (some older Ubuntu versions)

```bash
initctl list
```

```bash
initctl status <service>
```


## Networking and open ports

- List listening sockets and associated processes:

```bash
ss -tulnp
```

```bash
netstat -tulnp
```

```bash
lsof -i -P -n | grep LISTEN
```

- Display routing and interfaces:

```bash
ip addr show
```

```bash
ip route show
```

```bash
ifconfig -a
```

- Check established connections and statistics:

```bash
ss -s
```

```bash
ss -antp | head -n 50
```

- Scan local ports with nmap (from a trusted admin machine):

```bash
nmap -sT -sV -p- 127.0.0.1
```

## Startup and persistence locations

### Common places attackers or administrators place persistent binaries or scripts:

- `/etc/rc.local`

- `/etc/init.d/`

- `/etc/systemd/system/*.service` and `/etc/systemd/system/*.timer`

- `/etc/cron.*` and user crontabs

- `~/.bashrc`, `~/.profile`, `~/.bash_profile`

- `/usr/local/bin/`, `/opt/`

- `/etc/ld.so.preload` (dangerous, requires root to set)

### Search for suspicious unit files and scripts:

```bash
grep -R "ExecStart" /etc/systemd/system /usr/lib/systemd/system 2>/dev/null
```

```bash
grep -R "/tmp/" /etc/systemd -n 2>/dev/null
```


## Scheduled tasks (cron, at, systemd timers)

- System level cron jobs:

```bash
ls -alh /etc/cron.d/
```

```bash
ls -alh /etc/cron.daily /etc/cron.hourly /etc/cron.weekly /etc/cron.monthly
```

- For current user

```bash
crontab -l
```

- For specific user (requires privileges)

```bash
crontab -u <user> -l
```

- At jobs:

```bash
atq
```

```bash
at -l
```

- Systemd timers:

```bash
systemctl list-timers --all
```

```bash
systemctl status <timer>.timer
```


## Files, caches, and logs

- Look at common log locations to find service activity and errors:

```bash
ls -alh /var/log/
```

- Systemd journal

```bash
journalctl -xe
```

```bash
journalctl -u apache2.service
```

- Package caches (helpful to find package source files):

```bash
ls -alh /var/cache/apt/archives/
```

```bash
ls -alh /var/cache/yum/
```

- Search for credentials or configuration files:

```bash
grep -RIl "password" /etc 2>/dev/null | head -n 50
```

```bash
grep -R --line-number "password" /home /etc 2>/dev/null | head -n 100
```

```bash
find / -type f -name "*.conf" -maxdepth 5 -exec grep -IHn "password\|secret\|key" {} + 2>/dev/null | head -n 100
```

- Be careful running wide greps on production systems; they may be expensive.



## Useful tools and quick commands

- `ss`, `netstat` — list sockets

- `lsof` — list open files (including network sockets)

- `strace` — trace system calls (useful for debugging)

- `ltrace` — trace library calls

- `nmcli`, `ip`, `ifconfig` — network configuration

- `nmap` — port and service scanning (run from admin machine)

- `pspy` — unprivileged process snooping ([https://github.com/DominicBreuker/pspy](https://github.com/DominicBreuker/pspy))

- `chkconfig`, `update-rc.d` — SysV startup config utilities

- `journalctl` — systemd journal viewer


Quick file ownership and permissions audit:

```bash
find / -xdev \( -perm -4000 -o -perm -2000 \) -type f -ls 2>/dev/null
```

List world-writable files (dangerous to expose):

```bash
find / -xdev -type f -perm -0002 -ls 2>/dev/null
```

## Example command sets

### Quick reconnaissance (non-destructive)

- Executables

```bash
ls -alh /usr/bin /usr/local/bin /opt
```

- Packages

```bash
if command -v dpkg >/dev/null; then dpkg -l | head; fi
```

```bash
if command -v rpm >/dev/null; then rpm -qa | head; fi
```

- Processes

```bash
ps aux --sort=-%cpu | head -n 20
```

- Listening ports

```bash
ss -tulnp
```

- Systemd Services

```bash
systemctl list-units --type=service --state=running
```

- Recent logs (systemd)

```bash
journalctl -n 200 --no-pager
```

### Deeper inspection (requires privileges)

- Find suid files

```bash
find / -perm /6000 -type f -exec ls -ldb {} + 2>/dev/null
```

- Search for credentials

```bash
grep -RIl "password" /etc /home 2>/dev/null | head -n 50
```

- List installed packages and caches

```bash
dpkg -l; ls -alh /var/cache/apt/archives/
```

## Related
- [Linux Privilege Escalation](README.md) — parent MOC; this enumeration note feeds the full Linux privesc checklist
- [Linux Capabilities](Linux-Capabilities.md) — capabilities on binaries (`getcap -r /`) discovered during the binary enumeration covered here
- [Linux Privilege Escalation Enumeration and Analysis Tools](Linux-Privilege-Escalation-Enumeration-and-Analysis-Tools.md) — automated tools (LinPEAS, etc.) that automate many of these manual steps
- [Cron Jobs and Systemd Timers](Cron-Jobs-and-Systemd-Timers/Cron-Jobs-and-Systemd-Timers.md) — the scheduled-tasks section leads directly into cron-based escalation
- [pspy unprivileged Linux process snooping](pspy-unprivileged-Linux-process-snooping.md) — listed as a useful tool for watching processes without root
