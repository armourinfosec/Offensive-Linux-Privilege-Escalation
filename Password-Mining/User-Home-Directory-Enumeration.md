# User Home Directory Enumeration

User Home Directory Enumeration is a key step in Linux system auditing or penetration testing, allowing identification of files, configurations, and sensitive data that may reveal user activity or credentials.

## Typical Enumeration Steps

Home directory enumeration begins by listing all user home directories—commonly under `/home/` and `/root/` for administrative users—using recursive `ls` commands to view directory structures and permissions. Targeted examination is then performed by navigating into specific user directories to check for files of interest.

## Main Data Types Discovered

- **Configuration Files:** These include shell configurations like `.bashrc`, `.bash_profile`, `.profile`, as well as settings for applications such as Vim (`.vimrc`), tmux (`.tmux.conf`), and Git (`.gitconfig`).
- **Command History:** Files such as `.bash_history` and `.mysql_history` can reveal previously executed commands, including sensitive operations and credentials.
- **Authentication Keys:** Critical files include SSH private keys (`~/.ssh/id_rsa`), public keys, and GPG/PGP encryption keys, as well as configuration files for VPNs (`~/.openvpn/client.conf`).
- **Application Data:** Profiles for apps like Firefox, Chrome, Thunderbird, FileZilla, and Putty may contain saved passwords, cookies, emails, and other sensitive information. Tools like `firefox_decrypt` and `Dumpzilla` can be used for extracting credentials.
- **Database Credentials:** Files such as `.my.cnf` (MySQL) and `.pgpass` (PostgreSQL) often contain plain-text database credentials.
- **Cloud and API Credentials:** AWS, Azure, and Google Cloud credentials are commonly stored in clearly named files under each user's home directory.
- **Communication Client and Messaging App Data:** Data from applications like Thunderbird, Slack, and Zoom may be accessed from the respective file locations.
- **Development/DevOps Artifacts:** Docker and Kubernetes configurations often contain service credentials; Ansible configuration files may hold automation secrets.
- **Virtualization:** Configuration and image files for VM environments such as VirtualBox, as well as Docker Compose definitions, might include sensitive setup details.
- **Browser Data:** Extensions, cookies, and cache files for Firefox and Chrome can store session information or credentials.
- **Miscellaneous and Backup Files:** Temporary files (`/tmp`), backup files (`*.bak`, `*.old`), custom scripts in user binaries directories (`~/bin`), system logs, and user session logs may contain valuable information.


## Common targets

* Shell & dotfiles: `~/.bashrc`, `~/.profile`, `~/.bash_profile`, `~/.zshrc`
* Command history: `~/.bash_history`, `~/.mysql_history`, `~/.python_history`
* SSH/GPG keys: `~/.ssh/*`, `~/.gnupg/*`
* Cloud & API creds: `~/.aws/credentials`, `~/.azure/*`, `~/.config/gcloud/*`
* App profiles: Firefox, Chrome, Thunderbird, FileZilla, Putty
* DB client files: `~/.my.cnf`, `~/.pgpass`
* Dev/infra files: `.gitconfig`, `~/.docker/config.json`, `~/.kube/config`, `ansible` inventories/playbooks
* VM and container artifacts: VirtualBox, Vagrant, Docker Compose files
* Misc backups & scripts: `*.bak`, `*.old`, `~/bin/*`, `~/scripts/*`
* Temporary files and logs: `/tmp`, `~/.cache/*`

## Commands

Run as root only when authorized. Use `-type f` to limit output to files where appropriate.

- List home directories:

```bash
ls -lah /home /root 2>/dev/null
```

- Find common sensitive filenames under all homes:

```bash
find /home /root -maxdepth 3 -type f \( -name ".bash_history" -o -name ".ssh" -o -name ".ssh/*" -o -name ".aws" -o -name ".gitconfig" -o -name ".my.cnf" -o -name ".pgpass" \) 2>/dev/null
```

- Find files >1MB (possible DB dumps, archives):

```bash
find /home /root -type f -size +1M -exec ls -lh {} \; 2>/dev/null
```

- Search for likely secrets (API keys, tokens) — use carefully and respect privacy:

```bash
grep -RIn --exclude-dir={.cache,.mozilla,.config} \
  -e "aws_access_key_id" -e "AWS_SECRET_ACCESS_KEY" -e "password" -e "api_key" /home /root 2>/dev/null
```

- View SSH private key file safely (do not leak):

```bash
stat -c "%a %U:%G %n" /home/*/.ssh/id_rsa 2>/dev/null
```

- Inspect browser cookie databases (example path):

```bash
ls -alh ~/.mozilla/firefox/*/cookies.sqlite 2>/dev/null
```

## Short reusable enumeration script

Save as `home_enum.sh` and run only with permission.

```bash
vim home_enum.sh
```

```bash
#!/usr/bin/env bash
set -euo pipefail

TARGETS=(/home /root)
echo "Home enumeration started: $(date)"

for t in "${TARGETS[@]}"; do
  echo "== Listing top-level: $t =="
  ls -lah "$t" 2>/dev/null || true

  echo "== Finding dotfiles and common secrets under $t =="
  find "$t" -maxdepth 4 -type f \( -name ".*" -o -iname "*.pem" -o -iname "*.key" -o -iname "*.p12" -o -iname ".aws" -o -iname ".kube" -o -iname ".git*" -o -iname ".my.cnf" -o -iname ".pgpass" \) -print 2>/dev/null
done

echo "== Large files (>5M) =="
find "${TARGETS[@]}" -type f -size +5M -exec ls -lh {} \; 2>/dev/null | awk '{print $5, $9}'

echo "Enumeration finished: $(date)"
```

(Modify `-maxdepth`, `-size`, and search patterns to suit scope.)

## Detection & Audit tips (for defenders)

* Monitor unexpected reads of `~/.ssh/*`, `~/.aws/*`, `~/.kube/config` via file integrity or EDR solutions.
* Alert on discovery tools or unusual `find`/`grep` executions from non-admin accounts.
* Collect and review shell histories centrally with secure retention policies.
* Enforce `chmod 600` on private keys and `600` on credential files; ensure `~/.ssh` is `700`.
* Use OS-level secrets managers or vaults rather than plaintext in dotfiles.
* Harden browser profiles (disable saved passwords) on shared machines.

## Remediation & hardening checklist

* Remove unnecessary backup files (`*.bak`, `*~`, `*.old`) from homes.
* Rotate secrets found in home directories and migrate to a secrets manager (Vault, AWS Secrets Manager).
* Disable password-storing features in browsers or require master/password encryption.
* Set correct permissions:

  * Private keys: `chmod 600 ~/.ssh/id_rsa`
  * `.ssh` dir: `chmod 700 ~/.ssh`
  * AWS credentials: `chmod 600 ~/.aws/credentials`
* Limit sudo/root access; use ephemeral or policy-based credentials.
* Educate users on not storing credentials in plain text.


## Security Implications

Enumerating user home directories is crucial not only for attackers seeking confidential files but also for administrators auditing system hygiene and user data protection. Sensitive files identified through this process should be properly secured, and unnecessary data removed, to minimize risk.

## Related
- [Configuration Files](Configuration-Files.md) — sibling home config creds
- [SSH Keys and Configuration](SSH-Keys-and-Configuration.md) — sibling SSH keys in home
- [History and Logs](History-and-Logs.md) — sibling shell history mining
- [Identifying Backup Files on Linux](Identifying-Backup-Files-on-Linux.md) — home-dir backups
- [Linux User Details](../Linux-User-Details.md) — enumerate users first
