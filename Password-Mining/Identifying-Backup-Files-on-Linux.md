# Identifying Backup Files on Linux

You can use a combination of `find` and optional filtering commands to locate common backup file formats across the filesystem while excluding irrelevant system directories.

## Step 1: Find Common Backup Formats

Run `find` to locate files ending with well-known archive extensions:

```bash
find / -type f \( -iname "*.zip" -o -iname "*.tar" -o -iname "*.7z" -o -iname "*.rar" -o -iname "*.bz2" -o -iname "*.gz" -o -iname "*.tbz" -o -iname "*.tgz" \) 2>/dev/null
```

```bash
find / -type f \( \
  -iname "*.zip" -o -iname "*.tar" -o -iname "*.7z" -o -iname "*.rar" \
  -o -iname "*.bz2" -o -iname "*.gz" -o -iname "*.tbz" -o -iname "*.tgz" \
\) 2>/dev/null
```

- `-type f` → match only regular files.

- `-iname` → case-insensitive filename match.

- `2>/dev/null` → suppress permission denied errors.

## Step 2: Save Results to a File

Store all matches for later inspection:

```bash
find / -type f \( -iname "*.zip" -o -iname "*.tar" -o -iname "*.7z" -o -iname "*.rar" -o -iname "*.bz2" -o -iname "*.gz" -o -iname "*.tbz" -o -iname "*.tgz" \) 2>/dev/null > backupfiles.txt
```

```bash
find / -type f \( \
  -iname "*.zip" -o -iname "*.tar" -o -iname "*.7z" -o -iname "*.rar" \
  -o -iname "*.bz2" -o -iname "*.gz" -o -iname "*.tbz" -o -iname "*.tgz" \
\) 2>/dev/null > backupfiles.txt
```

## Step 3: Exclude Irrelevant Directories

You can filter out noisy paths (like system libraries or package data) using `grep -vE`:

```bash
grep -vE '(usr/share/|usr/lib)' backupfiles.txt
```

Add more exclusions if needed:

```bash
grep -vE '(backup/armour|usr/share/|usr/lib)' backupfiles.txt
```

## Alternative: Exclude at Find Time

Instead of filtering afterwards, you can **prune** directories directly in `find`:

```bash
find / \( -path /usr/share -o -path /usr/lib -o -path /proc -o -path /sys -o -path /dev \) -prune -o -type f \( -iname "*.zip" -o -iname "*.tar" -o -iname "*.7z" -o -iname "*.rar" -o -iname "*.bz2" -o -iname "*.gz" -o -iname "*.tbz" -o -iname "*.tgz" \) -print 2>/dev/null
```

```bash
find / \( -path /usr/share -o -path /usr/lib -o -path /proc -o -path /sys -o -path /dev \) -prune -o \
  -type f \( -iname "*.zip" -o -iname "*.tar" -o -iname "*.7z" -o -iname "*.rar" \
  -o -iname "*.bz2" -o -iname "*.gz" -o -iname "*.tbz" -o -iname "*.tgz" \) -print 2>/dev/null
```

This avoids collecting unwanted matches in the first place.

## Related
- [Configuration Files](Configuration-Files.md) — backups often hold config creds
- [SSH Keys and Configuration](SSH-Keys-and-Configuration.md) — backed-up private keys
- [Finding Last Edited Files in Linux](../Finding-Last-Edited-Files-in-Linux.md) — locate recent backups
- [User Home Directory Enumeration](User-Home-Directory-Enumeration.md) — home-dir backup files
- [History and Logs](History-and-Logs.md) — sibling password-mining source
