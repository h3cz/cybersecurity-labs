# Linux Survival Cheat Sheet

Commands I reach for most when getting around a box, inspecting it, and triaging.
Use only on systems you own or are authorized to test.

## Where am I / who am I

```bash
whoami              # current user
id                  # uid, gid, groups
hostname            # machine name
pwd                 # current directory
uname -a            # kernel + arch
cat /etc/os-release # distro + version
```

## Moving around & finding things

```bash
ls -lah             # long list, human sizes, hidden files
cd -                # jump back to previous directory
find / -name "*.conf" 2>/dev/null      # find files, hide permission errors
grep -rin "password" . 2>/dev/null     # recursive, case-insensitive, line numbers
which python3        # path of a binary on $PATH
```

## Processes & services

```bash
ps aux              # all processes
top                 # live process view (q to quit)
systemctl status sshd        # service state
systemctl list-units --type=service --state=running
journalctl -u sshd --since "1 hour ago"   # service logs
```

## Network basics (read-only inspection)

```bash
ip a                # interfaces + IPs
ss -tulpn           # listening TCP/UDP ports + owning process
cat /etc/hosts      # static name resolution
curl -I https://example.com   # headers only
```

## Users, permissions, ownership

```bash
cat /etc/passwd     # local accounts (no passwords here)
sudo -l             # what can this user run with sudo?
chmod 600 file      # owner read/write only
chown user:group f  # change ownership
stat file           # detailed permissions + timestamps
```

## Logs worth knowing (defensive)

```bash
/var/log/auth.log   # auth + sudo (Debian/Ubuntu)
/var/log/secure     # auth (RHEL/CentOS)
/var/log/syslog     # general system messages
last                # recent logins
lastb               # failed logins (needs sudo)
```

## Quick triage one-liners

```bash
# top 10 processes by memory
ps aux --sort=-%mem | head

# failed SSH logins, counted by source IP
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn

# files modified in the last day
find /etc -mtime -1 -type f 2>/dev/null
```

## Notes to self

- `2>/dev/null` hides permission-denied noise — fine for browsing, but don't hide errors when you're debugging.
- `man <command>` and `<command> --help` before guessing flags.
- Read before you run. Especially anything with `sudo`, `rm`, or a pipe into a shell.
