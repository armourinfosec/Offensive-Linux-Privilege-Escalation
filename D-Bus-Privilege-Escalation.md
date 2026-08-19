# D-Bus Privilege Escalation

**D-Bus is the message bus that lets desktop and system services talk to one another; a privileged D-Bus service that exposes an unsafe method to unprivileged callers is a privilege-escalation channel.** The system bus runs services as root (or other privileged users) and enforces access through polkit policy files. When a service method is callable by any user and performs a sensitive action — writing a file, changing a password, running a helper — it can be driven to escalate. The most famous case is PwnKit's neighbour, but D-Bus abuse is broader than any single CVE.

## Enumerate the system bus

```bash
# list services on the system bus
dbus-send --system --print-reply --dest=org.freedesktop.DBus \
  /org/freedesktop/DBus org.freedesktop.DBus.ListNames

# introspect a service's objects and methods
busctl --system list
busctl --system introspect <service.name> /path/to/object
gdbus introspect --system --dest <service.name> --object-path /path
```

Review polkit policies for actions with `allow_active`/`allow_any` set to `yes` — those are callable without extra authentication:

```bash
grep -rL 'auth_admin' /usr/share/polkit-1/actions/ 2>/dev/null
ls /usr/share/polkit-1/actions/
```

## Exploitation pattern

Call a permissive privileged method to perform an action as the service's user. Example shape (the exact interface depends on the service):

```bash
# untested - illustrative: invoke a privileged method exposed to any caller
dbus-send --system --print-reply --dest=<service.name> \
  /object/path <interface>.<Method> string:'<arg>'
```

Real-world instances include `accounts-daemon`/`useradd`-style helpers, `systemd`'s `org.freedesktop.systemd1` `StartTransientUnit` (run a unit as root), and vendor management daemons that expose a "run command" method. If you can start a transient systemd unit over D-Bus, you can execute a command as root directly.

## Detection and defenses

- **Detection:** unusual `dbus-send`/`busctl` calls from unprivileged users; systemd transient-unit creation; polkit auth events.
- **Defenses:** require `auth_admin` on sensitive polkit actions; minimise methods exposed to `allow_any`/`allow_active`; keep polkit/D-Bus services patched; audit third-party system-bus services.

## Related
- [Linux Privilege Escalation](README.md) — module MOC
- [PwnKit (CVE 2021 4034)](PwnKit-(CVE-2021-4034).md) — polkit's `pkexec`, a related privileged helper
- [Systemd and Systemd Timers](Cron-Jobs-and-Systemd-Timers/Systemd-and-Systemd-Timers.md) — StartTransientUnit runs units as root
- [Linux Applications and Services Enumeration](Linux-Applications-and-Services-Enumeration.md) — enumerate running services
