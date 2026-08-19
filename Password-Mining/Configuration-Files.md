# Configuration Files

## User & Authentication Files

- `/etc/passwd` → User account information (UIDs, shells, home dirs).

- `/etc/shadow` → Encrypted user passwords (root-only access).

- `~/.ssh/id_rsa` → Private SSH key (critical if exposed).

- `~/.ssh/authorized_keys` → Public keys allowed for login.

- `~/.bashrc`, `~/.bash_profile`, `~/.profile` → Shell configs (sometimes store plaintext creds, aliases, or exports).

## SSH Configuration

- `/etc/ssh/ssh_config` → SSH client settings.

- `/etc/ssh/sshd_config` → SSH server settings.

## Database Config Files

- `/etc/my.cnf` → System-wide MySQL config.

- `~/.my.cnf` → User-specific MySQL credentials.

- `config.inc.php`, `db-config.php`, `dbconnect.php`, `database.php`, `conn.php` → PHP DB configs (often store DB creds).

- `settings.php` → General app settings + DB credentials.

- `wp-config.php` → WordPress DB credentials + secret keys.

- `localsettings.php` → MediaWiki DB and local config.


## Web Server Configs

- `/etc/nginx/nginx.conf`, `/etc/nginx/sites-available/` → Nginx configs.

- `/etc/httpd/conf/httpd.conf`, `/etc/apache2/apache2.conf` → Apache configs.

- `.htaccess` → Directory-level Apache overrides.

- `web.config` → IIS/ASP.NET settings (auth, DB, connection strings).

## Mail Server Configs

- `/etc/postfix/main.cf` → Postfix SMTP configs.

- `/etc/dovecot/dovecot.conf` → Dovecot IMAP/POP configs.

- `/etc/proftpd/proftpd.conf` → ProFTPD FTP configs.


## Mailbox Files

- `/var/mail/armour`, `/var/spool/mail/armour` → Mailbox for user `armour`.

- `/var/mail/root`, `/var/spool/mail/root` → Root’s mailbox (system messages, cron logs, sometimes creds).

## Application Configs & Secrets

- `config.php` → General-purpose config file.

- `env.php`, `.env` → Store environment variables (API keys, DB creds).

- `credentials.json` → API/service credentials.

- `appsettings.json` → .NET app configs (connection strings, API keys).

- `secrets.php` → Explicitly for sensitive values (passwords, keys).


## App Initialization & Logic Files

- `init.php`, `boot.php`, `server.php`, `global.php`, `main.php` → Initialization scripts (often contain settings/paths).

- `secure.php` → Security-related config (keys, encryption).

- `default.php` → Default app configs.

- `user-config.php` → User-specific configs.

- `auth.php` → Authentication logic (may contain secrets).

- `vars.php` → Shared variables (can include keys).

- `setup.php`, `install.php` → Install/setup scripts (DB initialization, admin creds).

- `login.php`, `admin.php` → Authentication/administration entry points.

|File|Purpose|Risk Level|Potential Sensitive Data|
|---|---|---|---|
|`/etc/passwd`|Stores user account info (UIDs, shells, home dirs)| Medium|Usernames, system accounts (no passwords here anymore)|
|`/etc/shadow`|Stores encrypted user passwords| Critical|Password hashes (root-only, but if leaked = full compromise)|
|`/etc/ssh/ssh_config`|SSH client configuration| Medium|Key paths, proxy settings|
|`/etc/ssh/sshd_config`|SSH server configuration| High|Authentication methods, allowed users, root login policy|
|`~/.ssh/id_rsa`|Private SSH key| Critical|Full SSH access if stolen|
|`~/.ssh/authorized_keys`|Authorized public keys for login| Medium|Which keys can log in|
|`~/.bashrc`, `~/.bash_profile`, `~/.profile`|User shell initialization scripts| Medium|Exported secrets, tokens, aliases with creds|
|`/etc/my.cnf`|Global MySQL config| High|DB usernames, passwords|
|`~/.my.cnf`|User-specific MySQL config| High|DB credentials (plaintext)|
|`/var/www/html/config.php`|Web app DB config| Critical|DB creds, app settings|
|`/etc/nginx/nginx.conf`|Nginx config| Medium|Site paths, SSL keys (if misconfigured)|
|`/etc/httpd/conf/httpd.conf`, `/etc/apache2/apache2.conf`|Apache config| Medium|Site structure, SSL cert paths|
|`/etc/postfix/main.cf`|Postfix mail config| Medium|SMTP relay creds|
|`/etc/dovecot/dovecot.conf`|Dovecot mail config| Medium|Mailbox paths, possible creds|
|`/etc/proftpd/proftpd.conf`|FTP server config| High|FTP usernames/passwords|
|`/var/mail/root`, `/var/mail/armour`|User mailboxes| High|System alerts, credentials sent by email|
|`/var/spool/mail/root`, `/var/spool/mail/armour`|Alternate mailboxes| High|Same as above|
|`.htaccess`|Apache per-directory config| Medium|Access control, rewrite rules|
|`wp-config.php`|WordPress config| Critical|DB creds, secret keys, salts|
|`config.inc.php`|PHP config file| High|DB creds, API keys|
|`db-config.php`, `dbconnect.php`, `database.php`, `conn.php`|DB connection scripts| Critical|DB usernames/passwords|
|`settings.php`|General app settings| High|DB, API keys, tokens|
|`config.php`|Generic app config| High|Paths, API keys, DB creds|
|`env.php`, `.env`|Environment variables| Critical|DB creds, API keys, secrets|
|`credentials.json`|API/service credentials| Critical|OAuth tokens, service account keys|
|`appsettings.json`|.NET app config| High|DB connection strings, API keys|
|`web.config`|IIS/ASP.NET config| High|Auth settings, DB connections|
|`secrets.php`|Stores sensitive values| Critical|Passwords, API keys, encryption keys|
|`admin.php`|Admin backend| Critical|Admin functions, logic exposure|
|`auth.php`|Authentication logic| Critical|Keys, auth flow|
|`setup.php`, `install.php`|App setup scripts| High|Default creds, DB initialization|
|`login.php`|Login handler| High|User authentication logic|
|`init.php`, `boot.php`, `server.php`, `global.php`, `main.php`, `secure.php`, `default.php`, `user-config.php`, `vars.php`|Initialization / config scripts| Medium →  High|App paths, settings, sometimes secrets|


## Configuration & Find Cheat Sheet

- Find a single filename (example: `httpd.conf`)

```bash
find / -type f -name "httpd.conf" 2>/dev/null
```

- Locate access log files (example: `access_log`)

```bash
find / -type f -name "access_log" 2>/dev/null
```

- Locate error logs (example: `error_log`)


```bash
find / -type f -name "error_log" 2>/dev/null
```

- Find PHP config files (example: `config.inc.php`)

```bash
find / -type f -name "config.inc.php" 2>/dev/null
```

- Locate Apache password files (example: `.htpasswd`)

```bash
find / -type f -name ".htpasswd" 2>/dev/null
```

- Locate users' shell history files (example: `.bash_history`)

```bash
find / -type f -name ".bash_history" 2>/dev/null
```

- Locate MySQL client history (example: `.mysql_history`)

```bash
find / -type f -name ".mysql_history" 2>/dev/null
```

- Find service password files (example: `service.pwd`)

```bash
find / -type f -name "service.pwd" 2>/dev/null
```

- Broad search for any file beginning with `config`

```bash
find / -type f -name "config*" 2>/dev/null
```

- Find all `.log` files (case-insensitive).

```bash
find / -type f -iname "*.log" 2>/dev/null
```

- Fast search for common HTTP, log and config names while pruning noisy pseudo-filesystems and docker paths.

```bash
find / \( -path /proc -o -path /sys -o -path /dev -o -path /run -o -path /var/lib/docker \) -prune -o -type f \( -iname "httpd.conf" -o -iname "access_log" -o -iname "error_log" -o -iname "*.log" -o -iname "config.inc.php" -o -iname ".htpasswd" -o -iname ".bash_history" -o -iname ".mysql_history" -o -iname "service.pwd" -o -iname "config*" \) -print 2>/dev/null
```

- Search for common config filenames (php, env, wp-config, htpasswd)

```bash
find / -type f \( -iname "*.php" -o -iname ".env" -o -iname "wp-config.php" -o -iname ".htpasswd" \) 2>/dev/null
```

- Fast recursive content search for secrets using `rg` (ripgrep). Searches hidden files and ignores nothing.

```bash
rg -S --hidden --no-ignore -g '!/proc/**' -g '!/sys/**' -g '!/dev/**' "(?i)(password|passwd|secret|api[-_]?key|token|aws_access_key_id|aws_secret_access_key|db_pass|DB_PASSWORD)" /
```

- Fallback content search with `grep` if `rg` not available (slower).

```bash
grep -RIn --binary-files=without-match -E "(?i)(password|passwd|secret|api[-_]?key|token|aws_access_key_id|aws_secret_access_key|db_pass|DB_PASSWORD)" / 2>/dev/null
```

- Print the first 120 lines of a file (useful to inspect config headers quickly).

```bash
sed -n '1,120p' /var/www/html/wp-config.php
```

- Show matches with a few lines of context (ripgrep version — clean and readable).

```bash
rg -n -C5 "(?i)(password|secret|token|api[-_]?key|DB_PASSWORD)" / --hidden --no-ignore 2>/dev/null
```

- Search binaries / executables for ASCII secrets using `strings` + `rg`.

```bash
find / -type f \( -perm -u=x -o -name "*.so" -o -name "*.bin" \) -print0 2>/dev/null | xargs -0 strings 2>/dev/null | rg -i "(password|passwd|token|secret|aws|AKIA)"
```

- One-line aggressive scan: find a broad set of file types and immediately scan them for secrets (uses `rg`).

```bash
find / \( -path /proc -o -path /sys -o -path /dev -o -path /run -o -path /var/lib/docker \) -prune -o -type f \( -iname "*.conf" -o -iname "*.php" -o -iname "*.env" -o -iname "wp-config.php" -o -iname ".htpasswd" -o -iname "*.my.cnf" -o -iname "*.ini" -o -iname "*.json" -o -iname "*.yml" -o -iname "*.yaml" -o -iname "*.log" \) -print 2>/dev/null | xargs -d '\n' -r rg -n --no-ignore -S "(?i)(password|passwd|secret|api[-_]?key|token|aws_access_key_id|aws_secret_access_key|DB_PASSWORD)" --hidden 2>/dev/null
```

- Fast name-indexed searches (if `locate` DB is available) — update DB first if needed.

```bash
updatedb && locate httpd.conf access_log wp-config.php .env | sed -e 's/$/  /'
```

## find_sensitive_files.sh

A bash script to search for common **sensitive files & configs** across a filesystem.  
Supports pruning noisy directories, case-insensitive searches, optional content scanning for secrets,  
and structured logging of results.

### Features
- Searches for known sensitive files (config, credentials, keys, etc.)
- Skips noisy/pseudo filesystems (`/proc`, `/sys`, `/dev`, `/run`, Docker dirs, etc.)
- Case-insensitive matching (`-iname`)
- Add extra patterns with `-p`
- Prints metadata (owner, perms, size, timestamp) for each match
- Optional **content scanning** (requires [`ripgrep`](https://github.com/BurntSushi/ripgrep))  
- Write results to file with `-o`

### Usage

```bash
./find_sensitive_files.sh [-b BASE_DIR] [-o OUTFILE] [-c] [-p PATTERN] [-h]
````

### Options

- `-b BASE_DIR` : Base directory to start search (default `/`)

- `-o OUTFILE` : Append results to OUTFILE (includes metadata)

- `-c` : Scan file contents for secret patterns (requires `rg`)

- `-p PATTERN` : Add extra file name/pattern (can be used multiple times)

- `-h` : Show help message

```bash
vim find_sensitive_files.sh
```

```bash
#!/usr/bin/env bash
set -o pipefail
shopt -s nullglob

# find_sensitive_files.sh
# Sensitive file discovery with optional secret content scan

BASE_DIR="/"
OUTFILE=""
CONTENT_SCAN=0
declare -a EXTRA_PATTERNS=()

PATTERNS=(
  ".htaccess" "config.inc.php" "wp-config.php" "db-config.php" "dbconnect.php"
  "settings.php" "database.php" "conn.php" "config.php" "env.php" "appsettings.json"
  ".env" "credentials.json" "web.config" "secrets.php" "admin.php" "init.php" "boot.php"
  "localsettings.php" "server.php" "global.php" "main.php" "secure.php" "default.php"
  "user-config.php" "auth.php" "vars.php" "setup.php" "login.php" "install.php"
  "passwd" "shadow" "ssh_config" "sshd_config" "id_rsa" "authorized_keys"
  ".bashrc" ".bash_profile" ".profile" "my.cnf"
  "nginx.conf" "httpd.conf" "apache2.conf" "main.cf" "dovecot.conf" "proftpd.conf"
  "docker-compose.yml" "kubeconfig"
)

PRUNE_DIRS=("/proc" "/sys" "/dev" "/run" "/var/lib/docker" "/var/run" "/tmp")

SECRETS_REGEX='(?i)(password|passwd|secret|api[-_]?key|token|aws_access_key_id|aws_secret_access_key|DB_PASSWORD|AKIA[0-9A-Z]{16})'

usage() {
  echo "Usage: $0 [-b BASE_DIR] [-o OUTFILE] [-c] [-p PATTERN] [-h]"
  exit 0
}

while getopts ":b:o:cp:h" opt; do
  case ${opt} in
    b) BASE_DIR="${OPTARG}";;
    o) OUTFILE="${OPTARG}";;
    c) CONTENT_SCAN=1;;
    p) EXTRA_PATTERNS+=("${OPTARG}");;
    h) usage;;
    \?) echo "Invalid option: -$OPTARG"; usage;;
    :) echo "Option -$OPTARG requires an argument."; usage;;
  esac
done
shift $((OPTIND -1))

PATTERNS+=("${EXTRA_PATTERNS[@]}")

timestamp() { date --iso-8601=seconds; }

log_and_print() {
  local msg="$*"
  echo -e "$msg"
  [[ -n "$OUTFILE" ]] && printf '%s %s\n' "$(timestamp)" "$msg" >> "$OUTFILE"
}

# Build prune expression
PRUNE_EXPR=()
for d in "${PRUNE_DIRS[@]}"; do PRUNE_EXPR+=( -path "$d" -o ); done
unset 'PRUNE_EXPR[${#PRUNE_EXPR[@]}-1]'

TMP_FOUND="$(mktemp)"
trap 'rm -f "$TMP_FOUND"' EXIT

log_and_print "Starting sensitive file search in: ${BASE_DIR}"
log_and_print "Pruned paths: ${PRUNE_DIRS[*]}"

if (( CONTENT_SCAN )); then
  if ! command -v rg >/dev/null 2>&1; then
    log_and_print "ripgrep not found, disabling content scan."
    CONTENT_SCAN=0
  else
    log_and_print "Content scanning enabled."
  fi
fi

for pat in "${PATTERNS[@]}"; do
  log_and_print "\nSearching for pattern: ${pat}"

  if [[ "$pat" == /* ]]; then
    find_cmd=( find "$BASE_DIR" \( "${PRUNE_EXPR[@]}" \) -prune -o -path "$pat" -print )
  else
    find_cmd=( find "$BASE_DIR" \( "${PRUNE_EXPR[@]}" \) -prune -o -type f -iname "$pat" -print )
  fi

  # Run the find command with stderr suppressed
  "${find_cmd[@]}" 2>/dev/null | while IFS= read -r f; do
    [[ -f "$f" ]] || continue
    meta="$(stat -c '%A %U:%G %s bytes %y' -- "$f" 2>/dev/null || echo 'stat-unavailable')"
    printf '%s\t%s\n' "$f" "$meta" >> "$TMP_FOUND"
    log_and_print "[FOUND] $f -- $meta"

    if (( CONTENT_SCAN )); then
      if rg --no-messages -n -H -S --hidden -e "$SECRETS_REGEX" -- "$f" >/dev/null 2>&1; then
        log_and_print "  -> content matches in $f:"
        rg -n -H -S --hidden -e "$SECRETS_REGEX" -- "$f" | sed -n '1,20p' | sed 's/^/     /'
        [[ -n "$OUTFILE" ]] && rg -n -H -S --hidden -e "$SECRETS_REGEX" -- "$f" >> "$OUTFILE"
      fi
    fi
  done
done

if [[ -s "$TMP_FOUND" ]]; then
  log_and_print "\nSummary of discovered files:"
  sort -u "$TMP_FOUND" | awk -F'\t' '{printf "%-100s %s\n", $1, $2}'
else
  log_and_print "\nNo matching files found."
fi
```

- Search root FS, write results to report.txt, scan inside files for secrets

```bash
./find_sensitive_files.sh -b / -o report.txt -c
```

## Related
- [SSH Keys and Configuration](SSH-Keys-and-Configuration.md) — sibling SSH key harvesting
- [History and Logs](History-and-Logs.md) — sibling creds in history/logs
- [User Home Directory Enumeration](User-Home-Directory-Enumeration.md) — sibling home-dir secrets
- [MySQL User Defined Function (UDF) Exploitation](../MySQL-User-Defined-Function-(UDF)-Exploitation.md) — use mined DB creds
- Linux Password Hashes in shadow — crack /etc/shadow hashes
