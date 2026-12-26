# PostgreSQL Service and Cluster Management

## Check service status

```bash
sudo systemctl status postgresql
sudo pg_lsclusters
```

## Start, stop, restart, and reload

```bash
sudo systemctl start postgresql
sudo systemctl stop postgresql
sudo systemctl restart postgresql
sudo systemctl reload postgresql
```

**Production caution:** stopping or restarting PostgreSQL disconnects client sessions and can interrupt applications. Reload is generally less disruptive, but only reload after validating the configuration change.

## Manage a specific cluster

On Ubuntu/Debian systems:

```bash
sudo pg_ctlcluster 14 main status
sudo pg_ctlcluster 14 main start
sudo pg_ctlcluster 14 main stop
sudo pg_ctlcluster 14 main restart
```

Replace version and cluster name with values shown by `pg_lsclusters`.

## Check listening port

```bash
sudo ss -lntp | grep 5432
```

## View logs

```bash
sudo journalctl -u postgresql --since "30 minutes ago"
sudo tail -n 100 /var/log/postgresql/postgresql-14-main.log
```

## Enable at boot

```bash
sudo systemctl enable postgresql
```

## If the cluster is down

1. Check `pg_lsclusters`.
2. Review the cluster log.
3. Check disk space and inode availability with `df -h` and `df -i`.
4. Check configuration syntax and recent changes.
5. Do not delete files from the data directory or run initdb against an existing cluster.
