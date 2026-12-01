# Runbook: the Cache is not serving the Repository

Alert: **CVMFS Cache cache1 is not serving the Repository** (Grafana folder `cvmfs`, PagerDuty). The
`cvmfs-cache-probe` container on skyline (homelab-opscontrolplane #158) fetches
`http://cache1.hayweb.org/cvmfs/nix.hayweb.org/.cvmfspublished` every minute. The alert fires when it
has had no good reading for 10 minutes on two evaluations in a row (`for: 2m`), so about 12–13 minutes
into an outage. The manifest is never served stale, so the alert means clients
fetch nothing new right now. They keep running whatever is already in their own CVMFS caches.

Its `reason=` says which part failed. On skyline: `docker logs --tail 5 cvmfs-cache-probe`.

| `reason=` | What answers | Go to |
|---|---|---|
| `cache_down` | Neither the manifest nor `/healthz` | 1, nginx or cache1 |
| `upstream_failed` | nginx (`/healthz` is 200), not the manifest | 2, the Origin |
| `bad_manifest` | A 200 that isn't the `nix.hayweb.org` manifest | 3 |
| no lines at all | | 4, the probe or Loki |

From the LAN, `curl -sI http://cache1.hayweb.org/healthz` and
`curl -sI http://cache1.hayweb.org/cvmfs/nix.hayweb.org/.cvmfspublished` show the same thing by hand.
cache1 is reached by ad-hoc `ansible` from pi5, not by direct ssh: run the commands below as root on it
(`ansible cache1.hayweb.org -i nb_inventory.yml -b -m shell -a '…'` from `/etc/ansible-lab-config`).

## 1. nginx or cache1 (`cache_down`)

1. Is the host up? `ping cache1.hayweb.org`. If not, start with Proxmox: the VM, then its console.
2. `systemctl status nginx` and `journalctl -u nginx -b --no-pager | tail -30`.
3. `nginx -t`. A config error names the file and line. The role writes
   `/etc/nginx/sites-available/cvmfs-cache.conf` (Debian) and `/etc/nginx/cvmfs-upstream.inc`.
4. **Can cache1 resolve `minio.hayweb.org`?** `getent hosts minio.hayweb.org`. nginx resolves the
   Origin's name when it loads its config, so it won't start while DNS is out. That is how the outage of
   2026-11-22 began (#89): `host not found in upstream … cvmfs-cache.conf:31` at boot.
5. Since v0.6.7 nginx has `Restart=on-failure` with `RestartSec=10s` (drop-in
   `nginx.service.d/cvmfs-restart.conf`), so a failed start retries by itself until DNS comes back.
   A clean `systemctl stop` is not a failure, so nothing restarts it. If nginx is stopped and `nginx -t`
   passes, `systemctl start nginx`.
6. A full disk can also stop it: `df -h / /var/cache/nginx/cvmfs`.

## 2. The Origin (`upstream_failed`)

nginx is up, but its fetch of the manifest from `https://minio.hayweb.org:9000/cvmfs/…` fails.

1. The response status: `curl -sI http://cache1.hayweb.org/cvmfs/nix.hayweb.org/.cvmfspublished`.
   A **502 or 504** means nginx can't reach MinIO. A **404** means MinIO answered but has no manifest:
   check the bucket, and don't publish until you know why.
2. On cache1: `tail /var/log/nginx/error.log` (upstream errors, TLS verify failures), and
   `getent hosts minio.hayweb.org`.
3. From the LAN: `nix run .#verify-origin`, which checks the Origin's TLS and that anonymous GET works and
   listing is refused (the bucket policy, judged from those answers).
4. MinIO itself is on filer1 (TrueNAS). Its certificate and name: `docs/runbooks/minio-cert-cutover.md`.
   The bucket and policy: `server/minio/RUNBOOK.md`.

## 3. Not the manifest (`bad_manifest`)

Something answered 200 with a body that has no `Nnix.hayweb.org` line or no revision. Look at it:
`curl -s http://cache1.hayweb.org/cvmfs/nix.hayweb.org/.cvmfspublished | head`. An HTML page means
something else answered for cache1 (a default nginx site, or the wrong host behind the name). Check
`getent hosts cache1.hayweb.org` from skyline and `ls /etc/nginx/sites-enabled/` on cache1.

## 4. No probe lines

The rule fires on no data too. On skyline: `docker ps --filter name=cvmfs-cache-probe` and
`docker logs cvmfs-cache-probe`. If the probe is running and logging, check Loki on pi2
(homelab-opscontrolplane #159 tracks its `/ready` never saying ready). If Loki is down, the whitelist
alert "has no good reading" fires as well.

## Clearing it

The rule clears at its next evaluation (every minute) after a good line, and Grafana closes the
PagerDuty incident. Then look at `{job="cvmfs-cache-access"}` in Loki, or the `cvmfs-nix` dashboard,
for clients fetching again.
