# History and Logs

| File/Command                  | Purpose & Contents                                         |
|-------------------------------|-----------------------------------------------------------|
| history                       | Shows commands from current shell session                 |
| ~/.bash_history               | Bash shell command history                                |
| ~/.mysql_history              | MySQL client command history                              |
| ~/.nano_history               | History of Nano editor file openings/commands             |
| ~/.viminfo                    | Vim editor recent files/search strings history            |
| ~/.atftp_history              | AtFTP client command history                              |
| ~/.php_history                | PHP interactive shell command history                     |
| ~/.profile                    | User shell config run at login (may show login scripts)   |
| ~/.bash_logout                | Commands run during bash session logout                   |
| ~/.zsh_history                | Zsh shell command history                                 |
| /var/mail/root                | Root's mailbox, system mail, alerts, cron logs            |
| /var/spool/mail/root          | Alternate root mailbox location                           |
| /var/log/auth.log             | Authentication logs (logins, sudo usage)                  |
| /var/log/syslog               | General system log (events, errors, warnings)             |
| /var/log/messages             | System-wide messages (kernel/events)                      |
| /var/log/dmesg                | Kernel ring buffer, hardware messages, boot info          |
| /var/log/cron                 | Logs of scheduled (cron) jobs and their output            |
| /var/log/mail.log             | Email-related logs, sent/received/errors                  |
| /var/log/apache2/access.log   | Apache access log: HTTP requests, IPs, URLs               |
| /var/log/apache2/error.log    | Apache error log: misconfigs, server errors               |
| /var/log/mysql/mysql.log      | MySQL general query log                                   |
| /var/log/nginx/access.log     | Nginx access log: requests, IPs, URIs                     |
| /var/log/nginx/error.log      | Nginx error log: server issues, misconfigurations         |
| /var/log/boot.log             | System boot process logs                                  |
| /var/log/ufw.log              | Uncomplicated Firewall (UFW) activity logs                |
| /var/log/lastlog              | Most recent login records for all users                   |
| /var/log/faillog              | Failed login attempts                                     |


## History

- Show current session history (Bash)

```bash
history
```

- Display the Bash shell command history file

```bash
cat ~/.bash_history
```

- Show MySQL client command history

```bash
cat ~/.mysql_history
```

- Show Nano editor history

```bash
cat ~/.nano_history
```

- Show Vim info/history (recent files, searches, etc.)

```bash
cat ~/.viminfo
```

- Show AtFTP client history

```bash
cat ~/.atftp_history
```

- Show PHP interactive shell history

```bash
cat ~/.php_history
```

- View user profile configuration (executed at login)

```bash
cat ~/.profile
```

- View root user’s mail

```bash
cat /var/mail/root
```

- View root user’s mail from spool

```bash
cat /var/spool/mail/root
```

- Show commands executed when logging out (Bash)

```bash
cat ~/.bash_logout
```

- Show Zsh shell history

```bash
cat ~/.zsh_history
```

## System Logs

- Show authentication logs (login, sudo, ssh)

```bash
cat /var/log/auth.log
```

- Show system log (general events, errors, warnings)

```bash
cat /var/log/syslog
```

- Show system-wide messages (kernel + events)

```bash
cat /var/log/messages
```

- Show kernel ring buffer messages

```bash
dmesg
```

- Show cron job logs

```bash
cat /var/log/cron
```

- Show mail logs

```bash
cat /var/log/mail.log
```

- Show Apache access log

```bash
cat /var/log/apache2/access.log
```

- Show Apache error log

```bash
cat /var/log/apache2/error.log
```

- Show MySQL general query log

```bash
cat /var/log/mysql/mysql.log
```

- Show Nginx access log

```bash
cat /var/log/nginx/access.log
```

- Show Nginx error log

```bash
cat /var/log/nginx/error.log
```

- Show boot logs

```bash
cat /var/log/boot.log
```

- Show UFW firewall logs

```bash
cat /var/log/ufw.log
```

- Show last login records for all users

```bash
lastlog
```

- Show failed login attempts

```bash
faillog -a
```

## Related
- [Configuration Files](Configuration-Files.md) — sibling creds in config files
- [SSH Keys and Configuration](SSH-Keys-and-Configuration.md) — sibling SSH key harvesting
- [Password mining in memory](Password-mining-in-memory.md) — sibling creds from memory
- [User Home Directory Enumeration](User-Home-Directory-Enumeration.md) — sibling home-dir mining
- John the Ripper — crack recovered credentials
