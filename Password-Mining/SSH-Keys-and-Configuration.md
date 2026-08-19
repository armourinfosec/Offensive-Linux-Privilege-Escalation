# SSH Keys and Configuration

Private keys and public keys manage secure SSH authentication, and configuration files within `.ssh` directories determine both user and host access. Locating and examining these files allows for security auditing or troubleshooting of SSH connections.

## Key SSH Files and Their Purposes

- **authorized_keys:** Stores the public keys that are permitted to authenticate via SSH for a given user account.
- **id_rsa, id_dsa:** User-specific private keys for SSH authentication. These must be kept secret and secure.
- **id_rsa.pub, id_dsa.pub:** Corresponding public keys, used to match private keys during authentication.
- **.ssh Directory:** Contains SSH configuration files and all user-specific key material, typically within user home directories.
- **ssh_host_*_key:** Private keys unique to the server, required for host-based SSH authentication and key exchange.


### Common File Discovery and Inspection Commands

- **Locate SSH Files:**

```bash
find / -type f -name "authorized_keys" 2>/dev/null
```

```bash
find / -type f -name "id_rsa.pub" 2>/dev/null
```

```bash
find / -type f -name "id_rsa" 2>/dev/null
```

```bash
find / -type d -name ".ssh" 2>/dev/null
```

These searches locate users' key and configuration files on the filesystem.
- **View SSH Authorization and Key Files:**

```bash
cat ~/.ssh/authorized_keys
```

```bash
cat ~/.ssh/identity.pub
```

```bash
cat ~/.ssh/identity
```

```bash
cat ~/.ssh/id_rsa.pub
```

```bash
cat ~/.ssh/id_rsa
```

```bash
cat ~/.ssh/id_dsa.pub
```

```bash
cat ~/.ssh/id_dsa
```

Viewing these files reveals actual key material or authorized users for each account.
- **Inspect System-wide SSH Configuration:**

```bash
cat /etc/ssh/ssh_config
```

```bash
cat /etc/ssh/sshd_config
```

These configuration files control global SSH client and server operations.
- **Check SSH Host Keys:**

```bash
cat /etc/ssh/ssh_host_dsa_key.pub
```

```bash
cat /etc/ssh/ssh_host_dsa_key
```

```bash
cat /etc/ssh/ssh_host_rsa_key.pub
```

```bash
cat /etc/ssh/ssh_host_rsa_key
```

```bash
cat /etc/ssh/ssh_host_key.pub
```

```bash
cat /etc/ssh/ssh_host_key
```

Host keys are used by the server to establish its identity and enable encrypted sessions with clients.


### Security Note

- Private SSH keys must always be protected. Exposing them can enable unauthorized access. Access to host and user key files requires administrative or local user privileges, as reading them without permission is a security violation.

- Standard SSH and Linux security administration documentation.

## Related
- [Configuration Files](Configuration-Files.md) — sibling config-file creds
- Cracking SSH Private Keys with Hashcat — crack passphrase-protected keys
- SSH Tunneling — reuse keys to pivot
- [User Home Directory Enumeration](User-Home-Directory-Enumeration.md) — find keys in home dirs
- [Identifying Backup Files on Linux](Identifying-Backup-Files-on-Linux.md) — recover backed-up keys
