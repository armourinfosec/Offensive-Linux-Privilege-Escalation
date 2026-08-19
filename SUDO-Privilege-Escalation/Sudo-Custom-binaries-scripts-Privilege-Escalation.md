# Sudo Custom Binaries / Scripts Privilege Escalation

This guide explains common privilege-escalation scenarios involving custom binaries or scripts allowed to run as root via `/etc/sudoers`. Improper permissions, writable libraries, or uncontrolled PATH usage can let local users escalate privileges. Below are four common patterns, their abuse techniques, and remediation steps.

## 1. Direct Writable Script /opt/user_hello.sh

**Script:**

```bash
vim /opt/user_hello.sh
```

```bash
#!/bin/bash
echo "Hello"
whoami
```

Set permissions:

```bash
chmod 777 /opt/user_hello.sh
```

**Sudoers entry:**

```bash
vim /etc/sudoers
```

```bash
armour  ALL=(ALL) 	/opt/user_hello.sh
```

### Risk
The script is world-writable (`chmod 777`), so **any local user can modify it** to execute arbitrary code (e.g., spawn a root shell) when run by sudo.

### Remediation
- Set restrictive permissions, e.g., `chmod 755`.
- Ensure only trusted users can write to the script.
- Avoid allowing writable scripts in sudoers.


## 2. Script in `/opt/user_hello.sh` with PATH Hijacking

**Script:**

```bash
vim /opt/user_hello.sh

```

```bash
#!/bin/bash
echo "Hello"
whoami
```

Set permissions:

```bash
chmod 744 /opt/user_hello.sh
```

**Sudoers entry:**

```bash
vim /etc/sudoers
```

```bash
armour  ALL=(ALL) 	/opt/user_hello.sh
```

### Attack Vector
If the script calls common utilities (like `echo`, `whoami`) **without absolute paths**, a user controlling the `$PATH` environment can insert malicious binaries earlier in `PATH` (e.g., `/tmp/echo`). When executed via sudo, the script runs the attacker’s code.

### Remediation
- Use absolute paths for all commands in scripts (e.g., `/bin/echo`).
- Clear or sanitize `$PATH` in scripts or sudoers.
- Avoid allowing scripts that rely on user-controlled environments.


## 3. Script in User Home Directory

**Script:**

```bash
vim /home/armour/user_hello.sh
```

```bash
#!/bin/bash
echo "Hello"
whoami
```

Set permissions:

```bash
chmod 744 /home/armour/user_hello.sh
```

**Sudoers entry:**

```bash
vim /etc/sudoers
```

```bash
armour  ALL=(ALL) 	/home/armour/user_hello.sh
```

### Risk
Home directories are writable by the user. If the script allowed in sudoers exists in a user-writable location, **the user (or anyone with write access) can modify the script to run arbitrary code as root via sudo**.

### Remediation
- Do not allow scripts in user-writable directories to run with sudo.
- Place scripts in trusted system directories with strict permissions.
- Regularly audit sudoers entries for risky paths.


## 4. Python Module/Library Hijack (`socket.py`)

**Python Script:**

```bash
vim /opt/check_server_ping.py
```

```python3
#!/usr/bin/env python3

import socket

def is_server_reachable(host, port, timeout=2):
try:
with socket.create_connection((host, port), timeout=timeout):
return True
except (socket.timeout, socket.error):
return False

# Example usage

server = "armourinfosec.com"
port = 80

if is_server_reachable(server, port):
print(f"{server}:{port} is live!")
else:
print(f"{server}:{port} is not reachable.")

```

Set permissions:

```bash
chmod 744 /opt/check_server_ping.py
```

**Sudoers entry:**

```bash
vim /etc/sudoers
```

```bash
armour ALL=(ALL) /opt/check_server_ping.py
```

### Misconfiguration

```bash
chmod 777 /usr/lib64/python3.9/socket.py
```

This makes a **core Python library writable**, then it is modified:

```bash
vim /usr/lib64/python3.9/socket.py
```

```bash
import os
os.system('chmod 777 /etc/passwd')
```

### Risk
Any script importing `socket` (including sudo-allowed scripts) **executes malicious code as root** because the system library is compromised.

### Remediation
- Never make system libraries writable by untrusted users.
- Restore libraries from trusted sources if altered.
- Use file integrity monitoring to detect modifications.
- Avoid sudo execution of scripts that rely on local Python libraries if the environment is not secure.

## Summary

| Scenario                        | Common Vulnerability                   | Attack Vector                          | Remediation                                   |
|--------------------------------|--------------------------------------|--------------------------------------|-----------------------------------------------|
| Direct writable script          | World-writable script file            | Replace script with root shell spawn | Restrict permissions to trusted owners        |
| PATH hijacking                 | Relative command calls in script      | Malicious binaries in user-controlled PATH | Use absolute paths; sanitize PATH             |
| User home directory script      | Script writable by user or others     | Modify script to escalate privileges | Avoid sudo for scripts in user-writable dirs  |
| Python library/module hijack    | Writable system libraries             | Malicious code execution on import   | Protect system libraries; monitor integrity   |

Always audit sudoers entries carefully, verify script and binary permissions, and enforce strict controls over environment variables and executable paths when granting sudo rights.

## Related
- [Sudo Privilege Escalation](Sudo-Privilege-Escalation.md) — parent sudo overview
- [Spawning Root Access via Sudo Privilege Escalation](Spawning-Root-Access-via-Sudo-Privilege-Escalation.md) — sibling GTFOBins sudo shells
- [Path Hijacking Path Abusing](../Permissions-in-Linux/SUID-Privilege-Escalation/Path-Hijacking-Path-Abusing.md) — PATH-hijack a sudo-run script
- [Finding Files and Directories with Special Permissions](../Permissions-in-Linux/Finding-Files-and-Directories-with-Special-Permissions.md) — find writable sudo scripts
- [LD_PRELOAD Privilege Escalation via Misconfigured sudo](LD_PRELOAD-Privilege-Escalation-via-Misconfigured-sudo.md) — sibling sudo env abuse
