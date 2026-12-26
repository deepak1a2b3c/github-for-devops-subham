# Linux Commands for DBAs

## Host and OS information

```bash
hostnamectl
cat /etc/os-release
uname -a
uptime
```

## CPU and memory

```bash
lscpu
free -h
vmstat 1 5
top
ps aux --sort=-%mem | head
ps aux --sort=-%cpu | head
```

## Disk and filesystem

```bash
df -h
df -i
lsblk
du -sh /var/lib/postgresql
sudo du -xhd1 /var/lib/postgresql
```

Check the PostgreSQL data directory path from the cluster configuration before using disk commands.

## Network and listening ports

```bash
ip addr
ip route
ss -lntp
ss -ntp
```

## Processes and services

```bash
ps -ef | grep '[p]ostgres'
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
```

## Logs

```bash
sudo journalctl -u postgresql --since "1 hour ago"
sudo tail -f /var/log/postgresql/postgresql-14-main.log
```

## Safe operating habits

- Use `sudo` only when needed.
- Avoid deleting database files manually.
- Check disk and inode usage before maintenance.
- Be careful with `kill`, `rm -rf`, recursive permission changes, and service restarts.
- Capture command output and timestamps in incident notes, but redact sensitive values.
