# Password Mining

> **Purpose:** explain risks, legal/ethical boundaries, and provide a defensive, authorized-audit checklist and remediation steps. **This document does not contain instructions to locate or extract credentials.** Use only with written authorization.

**Password mining** (the act of searching systems for stored credentials or keys) is a high-risk activity. Only perform it with explicit written authorization and a defined scope. Defenders should understand common storage locations, detection strategies, and hardening steps to reduce exposure.

## High-Risk Artifact Locations (monitor & protect)

- Browser profiles and stores (e.g., `logins.json`, `key4.db`, `cert9.db`).

- SSH private keys and `authorized_keys`.

- OS keyrings and credential managers (GNOME Keyring, KWallet, macOS Keychain, Windows Credential Manager).

- Password managers files (KeePass, etc.) and their configuration.

- Configuration files for cloud SDKs (AWS, Azure), database clients, FTP clients (FileZilla), and developer tools.

- Environment variables, shell history, crontabs, backup archives, and shared filesystems.

## Detection & Logging

- Enable process creation and command-line logging (capture parent/child relationships).

- Audit file-access events for sensitive directories and specific artifact filenames.

- Alert on unusual reads/copies of credential-like files by unexpected users/processes.

- Instrument applications to log secret-access events to centralized, tamper-resistant logging.

- Use EDR to detect and contain suspicious behavior (unusual process chains, sudden archive creation).

## Hardening & Remediation

- Enforce MFA for all interactive/privileged accounts.

- Move secrets to a central vault; eliminate plaintext secrets in code/configs.

- Use short-lived credentials and role-based access where possible.

- Enforce strict filesystem permissions and remove world-readable secrets.

- Ensure SSH private keys are passphrase-protected and restrict key usage.

- Harden browsers: require master password or OS-integrated keystore, disable unnecessary saved passwords via policy/MDM.

- Encrypt backups and control export/import rights.

- Rotate credentials after any suspected exposure.

## Password Mining — Commands, Explanation, and Defensive Guidance

> **Note:** the commands below are powerful filesystem- and content-search utilities. They are useful for legitimate audits and forensic investigations **only with explicit authorization**. They can also be abused by attackers to locate credentials — treat them as high-risk indicators to detect and defend against. Never use them to access other people’s secrets without permission.

### Commands

#### 1. Recursive grep for the word `PASSWORD`

```bash
grep --color=auto -rnw '/' -ie "PASSWORD" --color=always 2>/dev/null
```

- Recursively searches from `/` for lines containing the word `PASSWORD` (case-insensitive).

- Prints file path, line number and matching content (with color highlighting).

- Redirects permission/error output to `/dev/null` to hide noisy permission errors.

- Defensive note: large recursive searches over `/` generate many file opens — monitor for unusual high-volume recursive reads.


#### 2. `find` + `grep` over regular files

```bash
find . -type f -exec grep -i -I "PASSWORD" {} /dev/null \;
```

- `find` enumerates regular files from the current directory.

- `grep -i` performs a case-insensitive match; `-I` skips binary files.

- The pattern is executed per file; useful in targeted directories.

- Defensive note: look for processes executing `find` with `grep` and referencing credential-like strings as a detection signal.


#### 3. Find files named `password`

```bash
find / -type f -iname "password" 2>/dev/null
```

- Searches for files with the exact name `password` anywhere under `/`.

- Useful to locate files that are explicitly named in a way that suggests they contain secrets.

- Defensive note: audits should ensure such files aren’t world-readable and are tracked by configuration management.


#### 4. Find files named `passwd`

```bash
find / -type f -iname "passwd" 2>/dev/null
```

- Finds files named `passwd` (e.g., `/etc/passwd`).

- `/etc/passwd` is a standard system file (not a secret itself), but similar-named files in other locations may indicate sensitive data.

- Defensive note: monitor access to `/etc/passwd` and unusual reads of non-standard `passwd` files.


#### 5. `locate` usage

```bash
locate passwd
```

- Uses the system’s filename index (updatedb) to quickly find files matching `passwd`.

- Much faster than `find` but may return stale results if the locate database is outdated.

- Defensive note: ensure the locate database (e.g., `/var/lib/mlocate/mlocate.db`) is secured; restrict who can read it.


#### 6. Paginate `locate` output

```bash
locate passwd | more
```

- Pipes `locate` results through `more` for page-by-page viewing.

- Helpful for long result sets.

## Defensive Detection Ideas (high level)

- Enable process creation and command-line logging (Sysmon / auditd / EDR).

- Alert on command lines that mention credential artifact names (e.g., `logins.json`, `key4.db`, `id_rsa`, `passwd`, `password`).

- Detect high-volume file open/read events from a singular process across many paths in a short time window.

- Watch for sudden creation of archives or copies of `/home` or `/etc`.

- Harden the locate DB (`/var/lib/mlocate/mlocate.db`) permissions and control who can run `updatedb`.

## LaZagne

LaZagne is a free, open-source password recovery tool designed to extract credentials stored locally by a wide variety of applications on Windows, Linux, and macOS systems.[The LaZagne Project](https://github.com/AlessandroZ/LaZagne)

### Key Features

- **Cross-platform Support**: Works on Windows, Linux, and macOS, supporting credential extraction from numerous applications, including browsers (Chrome, Firefox, Opera), email clients (Thunderbird), database tools, Wi-Fi configurations, and password managers.

- **Modular Architecture**: Uses modules for each supported software or operating system, allowing targeted searches (e.g., only browsers, databases, etc.) and easy updates for new applications.

- **Extraction Techniques**: Retrieves stored passwords using methods like plaintext parsing, keychain extraction, brute-force, and dictionary attacks, depending on where and how credentials are stored by the applications.

- **Output Formats**: Supports saving results in plain text, JSON, or combined formats for easy reporting and analysis.

### Usage and Application

- LaZagne is commonly used for post-exploitation, penetration testing, or forensic recovery of forgotten passwords.

- Supports both standalone execution and can run as a module within larger penetration testing frameworks.

- Can target all supported modules at once (`laZagne.exe all`) or focus on a specific one like browsers (`laZagne.exe browsers`).


### Security Considerations

- LaZagne is often flagged by antivirus tools as a hacking utility, since it can be misused to steal credentials if run by malicious actors.

- The tool is legitimate when used in authorized contexts, such as red teaming, security assessments, or account recovery.

- LaZagne provides a powerful and flexible way to audit or reclaim credentials from many popular desktop applications and services, but it must be used responsibly and only with proper authorization.

## Related
- [Linux Privilege Escalation](../README.md) — parent hub
- [Configuration Files](Configuration-Files.md) — credentials in config files
- [History and Logs](History-and-Logs.md) — secrets in shell history and logs
- [SSH Keys and Configuration](SSH-Keys-and-Configuration.md) — reusable SSH private keys
- Password Cracking — crack harvested hashes
