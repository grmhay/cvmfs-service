# Handover

State of the work as of **2026-12-03**. Design: `plans/0001-nix-over-cvmfs.md`; vocabulary: `CONTEXT.md`.
The work left is the spec #23 (phases 2–5, from the canaries to the whole fleet) and its tickets #24–#34.

Phases 0 and 1 are done. The Repository `nix.hayweb.org` is live: the Publisher's reconciler publishes every
Group's Profile to `canary` for both systems, the Cache serves it, and the whitelist re-signs itself weekly
(#19). **Since the evening of 2026-10-30 the three Canary hosts read it too**, on `canary`, with the build
sandbox on. **The Soak (#29) was signed off on 2026-11-08**, and the whitelist alerts (#20) went live on skyline
the same evening; since 2026-11-15 they page PagerDuty. **Rollouts: `base` (#31) and `docker-host` (#32) are done and
closed, and `proxmox-node` (#33) is on all 9 (Saddlehorn reaches the Cache
through a host route since 2026-11-19). New VMs join on first boot (ansible-lab-config#125).** 34 hosts run the Union Store.

The repo side of #23 is merged (#36, then the fixes #39, #41, #52 and #53). The collection is at
**`v0.6.8`** (a0905d2, 2026-12-01), which ansible-lab-config pins (its 5bc36c0a, #206). #26, #28, #30, #35, #37, #41, #42 and #44 are closed. The fleet came back cleanly from the reboots of 2026-11-01. The weekly GC, which had never
finished anywhere, was fixed on 2026-11-03 (#42). Since revision 8 (2026-11-04) the Lower Store is one nested
catalog at `/nix` (#44, ADR 0006), and published paths pass `nix store verify`. Revision 9 (the nixpkgs
bump #49) is the Soak's first counted Publish, and the revision-flip criterion passed on it. GC now finishes on
every union host but logs `BUG:` lines (#50). On 2026-11-05 every manual Soak criterion passed, the last
being one canary to cache Mode and back, with no hand repair, on `v0.6.4`. On 2026-11-06 every host got an
explicit Group and Channel in NetBox (#30), and the inventory groups hosts by Group. See "Since 2026-11-06"
and "Since 2026-10-30" below.

## Since 2026-11-28

This section supersedes everything below where they differ.

| Item | State on 2026-12-03 |
|---|---|
| Cache alert (homelab-opscontrolplane #158) | **Done, closed.** A `cvmfs-cache-probe` stack on skyline (busybox, the whitelist probe's pattern) fetches `.cvmfspublished` through cache1 every minute. On failure it tries nginx's own `/healthz`, and it logs `status=ok revision=<n>` or `status=error reason=cache_down|upstream_failed|bad_manifest`. The Grafana rule `cvmfs-cache-down` ("CVMFS Cache cache1 is not serving the Repository", `service=cvmfs` → PagerDuty) fires on no good line in 10 min, or on no data, held for `for: 2m`. Shipped in homelab-opscontrolplane #160 and #161. Runbook `docs/runbooks/cache-down.md` (#99), organised by `reason=`. **Live test 2026-12-01:** nginx was stopped 22:14:47Z, PagerDuty triggered 22:25:10Z, nginx started 22:25:12Z, and PagerDuty resolved 22:30:10Z. The whitelist rule didn't fire. **The first deploy paged with nothing wrong** (22:07Z, resolved 22:12Z): the rule's first evaluation came 2 s after the probe's first line. Fixed by `for: 2m` (#161), so a real outage now pages at about 12–13 min |
| Late whitelist page (homelab-opscontrolplane #157) | **Closed 2026-12-03: it wasn't late.** Grafana's log shows the first PagerDuty trigger at **2026-11-22 08:57:05Z (01:57 MST)**, one hour after the last good probe reading, as designed, with no notifier errors. It re-sent every ~4 h under one dedup key until the resolve at 11-23 18:07Z. PagerDuty shows the incident opened at 01:57. It was missed because it was titled *CVMFS whitelist probe has no good reading* and said nothing of the Cache. The 10:07 MST page was the third send. #158 answers it: a Cache outage now pages as itself at about 12–13 min. Grafana doesn't log the event body; the issue's closing comment rebuilds it from the contact point and rule |
| Pin `cvmfs_release_deb`: v0.6.8 | **Done 2026-12-01.** `cvmfs_client` and `cvmfs_publisher` default to `cvmfs-release_5.1_all.deb`, not `-latest` (#102). On 2026-11 CERN moved `latest` from 4.9 to 5.1, and every Debian host took it on its next run, unreviewed. 5.1 is byte-identical to `latest` on 2026-12-01; bump it by hand after reading the new file's sources.list and key. The RPM default is still `-latest`. Released as `v0.6.8` (#103, a0905d2) and pinned in ansible-lab-config (#206, 5bc36c0a). **Not run yet:** every Debian host already has 5.1, so the next "cvmfs: clients", "cvmfs: publisher" and "cvmfs: builders" should change nothing. Not checked: the syntax check of `cvmfs-clients.yml` and `tests/test_nix_inventory.sh` (they need the vault, on pi5) |
| pi18 and pi17: UAS quirk | pi18 had **24 hours of clean readings** with `usb-storage.quirks=174c:55aa:u` (5 checks, 2026-11-28 18:54Z to 2026-11-29 18:03Z): no reboot, 0 uas/I/O errors in dmesg and Loki, `usb-storage`. **pi17 got the same quirk on 2026-11-29** (backup `cmdline.txt.bak-2026-11-29`, reboot 51 s, clean under a 256 MiB direct write, `/nix/store` still `fuse.mergerfs`). pi17 is primary DNS, so its 50.x resolvers were out for about a minute. The rest of the Pis with the same ASMedia bridge (pi1–4, pi9, pi12, pijump2) are **ansible-lab-config #201**, which proposes a role (its PR #202 tracks it in that repo's docs). pi17 and pi18 still read `0x50005` under write load (under-voltage, ansible-lab-config #150) |
| pi18's floor | **Still the 4 GiB floor**, waiting for its power supply (needs hands). Then `get_throttled` should stay `0x0` under load, and only then run "cvmfs: clients" with only pi18 |
| Next | (1) pi18's floor after its power fix. (2) The first rolling "Update System" on pvecluster2, Saturday 2026-12-05 06:00 MST. (3) ansible-lab-config #202 (the UAS quirk for the other Pis) is for the owner to review. (4) homelab-opscontrolplane #159 (Loki `/ready`). (5) Cloud stays on hold (#27, #4, #34), then #23 |

## Since 2026-11-23

This section supersedes everything below where they differ.

| Item | State on 2026-11-23, 11:30 MST |
|---|---|
| Cache outage (#89) | **cache1's nginx was down from 2026-11-22 01:00 MST to 2026-11-23 10:59 MST.** cache1 rebooted at 01:00. At boot, nginx's config test could not resolve `minio.hayweb.org` (`host not found in upstream … cvmfs-cache.conf:31`). `networking.service` finished the same second and the lookup timed out after 20s. nginx had `Restart=no`, so it stayed `failed` and `:80` refused connections. The whitelist was never at risk: `cvmfs-resign` succeeded at 03:00 on 11-23, and the whitelist expires 2026-12-23. Clients kept running from their own caches but could fetch nothing new. Restored by hand with `systemctl start nginx`. DNS and `nginx -t` were fine by then |
| Fix: v0.6.7 | `cvmfs_nginx_cache` installs `/etc/systemd/system/nginx.service.d/cvmfs-restart.conf` with `Restart=on-failure` and `RestartSec=10s` (#90), so nginx keeps retrying until the Origin's name resolves. At 10s apart it never reaches the default start limit (5 in 10s). A transient unit with a failing `ExecStartPre` confirmed that `Restart=on-failure` retries it. Tagged `v0.6.7` (#91, a9041f8) and pinned in ansible-lab-config (#190, 834e58b9). **Applied:** "cvmfs: cache" task 290, green, `changed=2`; cache1 reads back `Restart=on-failure`, `RestartUSec=10s`. nginx was not restarted. Task 289 ran before #190 was merged, so it used v0.6.6 and changed nothing. The other templates now use 0.6.7 too, but their roles are unchanged from 0.6.6 |
| Alerting gaps (homelab-opscontrolplane #157, #158) | (1) #157: *CVMFS whitelist probe has no good reading* paged PagerDuty at **10:07 on 11-22**, about 9 hours after the Cache went down, though the rule looks back one hour. Find out why it fired late: the rule's pending period, no data counting as a failure, or the PagerDuty route. (2) #158: nothing alerts on the Cache itself being down. Lead for #157: pi9 and pijump1 also booted at 01:00 MST on 11-22, the same minute as cache1, so that night was a fleet reboot. Check whether skyline (Grafana) and pi2 (Loki) rebooted too. The whitelist probe caught this only because it fetches through cache1 |
| Union floor, small VMs | **Done on 2026-11-21 00:53Z** ("cvmfs: clients" task 287, v0.6.6, green), shortly after the claudecourse run (task 286), which the 11-20 section mentions. Read back via pi5 on 2026-11-25: the floor is `1073741824` on dhcp1, dhcp2, dhcptest, netbox1 and netbox2, with 4.9–8 GB free on `/`, `running`, `/nix/store` on `fuse.mergerfs`. These six (with claudecourse) are every host with `cvmfs_quota_limit_mb` 4000 in NetBox |
| Union floor, the other 28 | **Not yet.** Read on 2026-11-25: every other Union Store host still has `4294967295` (4 GiB). None is close: the smallest are the canaries, with about 10 GB free on `/`. Every `degraded` is `nix-gc.service` (#50), plus labserverw1's existing `zfs-import-scan.service`. The canary group vars keep the sandbox on (`nix_union_sandbox: "true"`, `nix_sandbox_fork: true`), so the "Canary sandbox settings" note below is stale. v0.6.7 adds nothing for clients (only `cvmfs_nginx_cache` changed), so each run below also brings the host to v0.6.7 with nothing else to check. The floor is set live through `/nix/store/.mergerfs`: no remount and no daemon restart. Waves in the next row |
| Floor waves 1–3 | **Done, except pi18** (all on v0.6.7, ansible-lab-config 834e58b9). (1) "cvmfs: clients (canaries)" task 291 (2026-11-26): nixcanary-deb1, nixcanary-rhel1, pi7, green; the sandbox gate and the sandboxed smoke build passed on all three. (2) "cvmfs: clients" task 292 (2026-11-26 19:43Z): pi1, pi3, pi4, pi12, pi17, pijump2, unifi, green. **pi18 dropped out** (next row). (3) task 293 (2026-11-27 23:00Z): pijump1, pi9, librenms, green; docker is still active on pi9 and librenms. Read back after each wave: the floor is `1073741824` and `statfs_ignore` is `ro`, `df /` = `df /nix/store`, `/nix/store` is on `fuse.mergerfs`, the only failed unit is `nix-gc` (#50), and there are no `uas_eh` or I/O errors |
| Floor wave 4 | **Done.** "cvmfs: clients" task 294 (2026-11-28 01:30Z, v0.6.7): pi2 and skyline, green, the same three changes as waves 1–3. Read back: the floor is `1073741824`, `statfs_ignore` is `ro`, `df /` = `df /nix/store`, the only failed unit is `nix-gc`, and pi2's USB disk (`sda2`, like pi18's) logged no `uas_eh`/I/O errors. Docker is active (skyline 14 containers, pi2 3, none unhealthy). Grafana's `/api/health` returns 200. Loki took in `cvmfs-stat` lines from 32 hosts in the next 6 min, and its ring is one ACTIVE ingester. The whitelist probe logged `status=ok days_left=25.4` at 01:32:12Z. Both hosts booted at 01:00–01:01 MST on 11-22 (the #157 lead) and came back within about a minute |
| Loki `/ready` (homelab-opscontrolplane #159) | On 2026-11-28 `http://pi2.hayweb.org:3100/ready` answered `Ingester not ready: waiting for 15s after being ready` on repeated tries. Yet the `Loki` container had been up 5 days with 0 restarts (since 2026-11-22 08:00Z), ingestion and queries worked, and `/ring` showed ACTIVE. It's not from wave 4 (the container wasn't touched). How long it has been like this is unknown. Anything that health-checks Loki on `/ready` will see it as down. **Tracked as homelab-opscontrolplane #159.** The Loki process restarted at 13:02:36Z on 11-28 (during that day's "Update System"), and `/ready` still said the same at 19:10Z, so it survives restarts. Loki 3.5.3 |
| pi18 (USB disk, 11-26) | **Still has the 4 GiB floor** (superseded in part by "pi18 (since 11-28)"). At 19:44:44Z on 11-26, during task 292's `apt` install of `cvmfs-release`, pi18's USB SSD (`uas` driver) stalled mid-write (`uas_zap_pending`, WRITE(10)). The device was reset, and `sda2` then returned EIO (`dx_probe … error -5`). sshd closed every connection before its banner, so ansible reported it unreachable. **It was already failing**: Loki shows the same `uas_eh_device_reset_handler` at 01:22Z that day, ending `FAILED err -19`. pi18 booted again at 12:55 MST (about 10 minutes later). There's no persistent journal, so whether that was a power-cycle or a watchdog is unknown. Read on 11-27: up, `dpkg --audit` clean, no `uas_eh`/I/O errors since boot, `cvmfs-release` 5.1 (the only task that ran). **To do:** check the USB-SATA adapter, cable and power, or apply the `usb-storage.quirks=<vid>:<pid>:u` workaround, or replace the disk. Then re-run "cvmfs: clients" with only pi18. Until then, expect another reset under write load |
| `cvmfs-release` 5.1 | CERN published `cvmfs-release` **5.1** (it was 4.9, installed 2026-10-09) between 11-21 and 11-26. `cvmfs_client` installs `cvmfs_release_deb`, CERN's `cvmfs-release-latest_all.deb`, so every Debian host upgrades on its next run, and `/etc/apt/sources.list.d/cernvm.list` is rewritten. It still points at `deb http://cvmrepo.s3.cern.ch/cvmrepo/apt trixie-prod main`, `apt-get update` on it works, and `cvmfs` itself is unchanged (2.14.1). RHEL stays at `cvmfs-release-7-2`. "latest" lets CERN's upstream changes reach the fleet unpinned. Pinning a version would be a small follow-up, with no issue yet |
| Floor waves 5–7 | **Done. The union floor is on every Union Store host except pi18** (33 of 34). (5) "cvmfs: clients" task 296 (2026-11-28 14:25Z): labserverw1, proxmoxbackup1, labserver5–7. Saddlehorn reached the Cache via `mgmt-host-routes` and stayed quorate with Ceph `HEALTH_OK`. Its 10 VMs were already stopped (none `onboot`, and no stop since 11-01). proxmoxbackup1 is a PBS (no `pveproxy`; `proxmox-backup*` active). (6) task 297 (17:18Z): labservera–d, after the dpkg fix (next row): quorate, `HEALTH_OK`, 10 VMs running. (7) "cvmfs: builders" task 298 (18:07Z): pi5 and pi6, nix-daemon active, Semaphore still answering. Then "cvmfs: publisher" task 299 (18:09Z): floor live, and the reconciler checkout is at master dedc0e1, which was already published (`nothing to do`), so no new revision. Read back after each: the floor is `1073741824` and `statfs_ignore` is `ro`, `df /` = `df /nix/store`, the only failed unit is `nix-gc` (labserverw1 also has its existing `zfs-import-scan`). Every Debian host now has `cvmfs-release` 5.1 |
| Saddlehorn2 dpkg (ansible-lab-config #191, #192) | **Fixed on 2026-11-28, with no reboots and no HA VM downtime.** ansible-lab-config's "Update System" (`hosts: all`, no `serial`) upgraded labservera–d together on 11-21 (task 288). All four were configuring `pve-ha-manager` 5.2.6 (06:04:21–06:05:01 in `dpkg.log`) and self-fenced (HA watchdog) at 06:06:34–06:06:58, leaving about 20 packages half-configured (`pve-manager` `iU`, `qemu-server`, `systemd`, …). Task 295 (11-28) then failed with `dpkg was interrupted`. Fixed one node at a time, d → b → c → a: HA maintenance (live-migrates HA VMs), then `pve-ha-lrm`/`pve-ha-crm` stopped with no `watchdog-mux.sock` client, then `dpkg --force-confdef --force-confold --configure -a` under `systemd-run`, then maintenance off. `dpkg --audit` is empty everywhere. The rest of the 11-21 upgrade is **still pending** (54 packages on a–c, 80 on d). **#192 (merged, 0b5dc41e)** gives `pvecluster1`/`pvecluster2` their own play in `update_system.yml`: `serial: 1`, `any_errors_fatal`, the same steps, plus an async `apt dist-upgrade`, with recovery in ansible-lab-config `docs/proxmox_rolling_update.md`. **Tested** on pvecluster1 (from pi5 with `--limit pvecluster1`, rc 0, every step on all three, no reboots; log `/tmp/ut191-pvecluster1-2026-11-28.log` on pi5). That test had no HA guests to migrate, so **the first run with migrations is the scheduled one: Saturday 2026-12-05 06:00 MST on pvecluster2.** Watch it, or run it by hand first |
| pi18 (since 11-28) | **UAS quirk applied; under-voltage remains.** pi18 is a Pi 4 with a Samsung 860 EVO 1TB behind an ASMedia bridge, `174c:55aa`. ` usb-storage.quirks=174c:55aa:u` was appended to `/boot/firmware/cmdline.txt` (backup `cmdline.txt.bak-2026-11-28`) and pi18 rebooted (up 10:49 MST). The disk now uses `Driver=usb-storage`, and a 512 MiB direct write ran at 185 MB/s with no `uas_eh`/I/O errors. But `vcgencmd get_throttled` read `0x50000` after boot and **`0x50005` during the write** (under-voltage and throttled at that moment). **To do (needs hands):** the official 5.1 V/3 A supply with a short cable, or power the SSD separately; then `get_throttled` should stay `0x0` under load. **Only then** run "cvmfs: clients" with only pi18, because an apt install tipped it over on 11-26 |
| Next | (1) pi18's power, then its floor (row above). (2) Watch the first rolling "Update System" on pvecluster2 (2026-12-05 06:00 MST), or run it by hand. It applies the 54–80 pending packages node by node. A new kernel needs a planned rolling reboot. (3) homelab-opscontrolplane #157, #158 and #159. (4) Optionally pin `cvmfs_release_deb` instead of `latest`. (5) Cloud stays on hold (#27, #4, #34), then #23 |

## Since 2026-11-20 afternoon

This section supersedes everything below where they differ.

| Item | State on the evening of 2026-11-20 |
|---|---|
| #81 (`/nix/store` "Read-only file system") | **Fixed in v0.6.6** (#84), closed. mergerfs's own `minfreespace` is 4 GiB: below it the RW Branch takes no creates, the only branch left is the read-only Lower Store, so every write to `/nix/store` failed with `EROFS` while `/` still had 3.9 GiB free, and Nix's `min-free = 2G` GC never ran first. `mergerfs_options` now carries `minfreespace=1G` (`nix_union_minfreespace`, which the role refuses at or above `nix_min_free`) and `statfs_ignore=ro`, so `df /nix/store`, which Nix's GC reads, is the RW Branch's free space. A mounted union keeps its options until a remount, so `tasks/union_free_space.yml` sets both live through `/nix/store/.mergerfs` (no remount, no daemon restart; check mode reports drift). ADR 0002 records the two options as from the fleet, not S2. Runbook: `docs/runbooks/union-store-read-only.md`. Test: `tests/union-free-space.sh` (real mergerfs in a user+mount namespace, by hand in `nix develop`, 15 checks) |
| Rollout of v0.6.6 | Tagged on fe83ed9 (#85); ansible-lab-config pins it (#189, 4953d632, re-vendored with only `grmhay.cvmfs_service`). **Only claudecourse has it so far**: "cvmfs: clients" task 286, green, `changed=2`; the floor read back `1073741824`, `statfs_ignore` `ro`, `df /` = `df /nix/store`, and `nix develop` worked again with 3.4 GB free on `/`. **Every other Union Store host still has the 4 GiB floor live** until its next "cvmfs: clients", "cvmfs: publisher" or "cvmfs: builders" run; the small VMs (quota 4000 MB in NetBox) are the ones near it. Check a host with `sudo getfattr --only-values -n user.mergerfs.minfreespace /nix/store/.mergerfs` (`4294967295` = not yet) |
| `tests/union-mount-order.sh` | **Fixed** (#82). Its 4 FAILs were the test host's own Union Store leaking into `systemd --test`: the live `/nix/store` mount (systemd saw `nix-store.mount` already active, so no start job) and `/etc/systemd/system` through the default unit path. `boot()` now runs systemd in a private mount namespace over a mountinfo without `/nix` and `/cvmfs*`, and `UNITS` defaults to `/usr/lib/systemd/system`. 47/47; it still catches the #35 cycle when `Before=local-fs.target` is put back. Needs unprivileged user namespaces |
| #50 (GC `BUG:` lines) | Still open. Another session documented it as upstream `local-overlay://` behaviour, the RW Branch is collected: `docs/runbooks/union-gc.md` (#83, #86) |
| Renovate | #73 and #74 (GitHub Actions bumps) are merged; #77 (nix-installer-action v23) waits for a human |
| Next | (1) Roll v0.6.6 to every Union Store host by Group ("cvmfs: clients" with the Group's hosts, then "cvmfs: publisher" and "cvmfs: builders"), small VMs first. (2) Cloud stays **on hold** (#27, #4, #34), then #23 |
| Workstation (claudecourse) | Union Store host since 2026-11-15, so hand-run tests here see a live union (both tests above cope). `/` is 19 GB with ~3.4 GB free: Nix's GC (`max-free = 10G`) will start collecting during builds |

## Since 2026-11-16 evening (to 2026-11-20)

This section supersedes everything below where they differ.

| Item | State on 2026-11-19 |
|---|---|
| Union Store hosts | **34**: 30 counted live (`findmnt -no FSTYPE /nix/store` across the NetBox inventory), then labserver5–7 checked after task 284 and unifi after task 285. Every inventory host except cache1 (by design). pinger is not in the inventory yet (#27) |
| `docker-host` (#32) | **Done, closed.** Wave 2 on pi2 and librenms (Semaphore task 281) was green, with no fallbacks. Both are in `portainer`, so their systemd alloy runs from `/etc/alloy-cvmfs` (ansible-lab-config#180). pi2's Docker alloy, Loki and Portainer were not restarted. librenms kept its 12 containers |
| `proxmox-node` (#33) | **Done, closed 2026-11-19.** labserverw1 and proxmoxbackup1 (task 279, 11-16) and **Saddlehorn2, labservera–d** (task 282, 11-19): green, quorate, every running guest still running, `smartctl` from `stable/proxmox-node`. **Saddlehorn (labserver5–7): done** (task 284, 11-19), after a host route to cache1 (next row). Task 283 had failed like 273, before the route existed. All three: `fuse.mergerfs`, `smartctl` 7.5 from `stable/proxmox-node`, alloy active, quorate 3/3, Ceph `HEALTH_OK`, the PVE services active, 0 failed units. **9 of 9, no fallbacks.** Saddlehorn2 ran before Saddlehorn, not 24 hours after it, so judge "wave 2 at least 24 hours later" from task 282 (11-19 17:57Z). #33 was closed with that gap waived by the operator |
| Saddlehorn's network | labserver5–7's 192.168.20.101–103 on `vmbr1` leave **untagged into the native VLAN 1** (as their Ceph network on `vmbr2` does, ansible-lab-config handoff §3(f)), so `192.168.20.0/24` is on-link to nothing real. **Worked around, not fixed:** ansible-lab-config `configure-proxmox-pvecluster1.yml --tags routes` (#185, #187, master dceaf55b) installs `mgmt-host-routes.service`, which adds `192.168.20.119/32 via 192.168.10.1`. No interface is named because Management is `Management` (VLAN 10 on `vmbr0`) on labserver5/6 but `enp4s0.10` on labserver7. A new VLAN 20 address Saddlehorn must reach goes in `proxmox_mgmt_routes`. Tagging `vmbr1` properly would move Ceph public and corosync, so it needs its own ansible-lab-config issue if wanted |
| `base` (#31) | **Done, closed: all 15 hosts.** unifi joined last (task 285), after ansible-lab-config#176/#184 (closed) moved it to **MongoDB 8.0.38, Debian 13.7 and OpenJDK 21** with `playbooks/upgrade-unifi-mongodb.yml` (#186), then `upgrade-debian-12-to-13.yml`, then `--tags java`. All 12 UniFi devices were online after it. trixie's `sqv` rejected Ubiquiti's old repo key (SHA-1 binding), so their current key (`FCF764DF…`) was installed by hand; any other host with that repo needs the same on trixie. Operator cleanup left on unifi: `rm -rf /var/lib/unifi/db.mongo44 /root/unifi-mongo-migration /root/unifi-repo.gpg.sha1-old`, then `apt autoremove` |
| #64 (60 s boot wait) | **Fixed in v0.6.5** (#68). `branches-mount-timeout` is gone: it waited for the RW Branch, a plain directory, to become a mount, so it cost 60 s on every boot and never guarded anything. ansible-lab-config pins v0.6.5 (#183, ffbb81b8). Canaries re-run (task 280); after a reboot of nixcanary-deb1 the union mounted in 82 ms. Other hosts get the unit on their next "cvmfs: clients" run; tasks 281 and 282 already used v0.6.5 |
| New VMs (ansible-lab-config#125) | **Done, closed.** vm-service is deployed (homelab-opscontrolplane #141, #156) with `SEMAPHORE_CVMFS_TEMPLATE_ID=11`. After Verify Host it runs "cvmfs: clients" for the new VM and records `cvmfs_task_id`/`cvmfs_status` on the job; a failure is recorded, not quarantined. Throwaway Debian and RHEL VMs joined. A cloud-init RHEL VM needed the become password, so `cvmfs-clients.yml` now loads `vault/ansible_credentials.yml` (#182). The VMs are destroyed and their DNS records gone |
| Observability (homelab-opscontrolplane#152) | **Deployed, closed.** `add_cvmfs_alloy` runs on every client through "cvmfs: clients", and on the Cache and the Publisher. Loki has the `cvmfs-stat` lines, cache1's access log and the publish/resign journals. Grafana dashboard uid `cvmfs-nix` on skyline (#154). The role becomes per role, not per play, because sudo's `secure_path` has no `nix` (#172) |
| Semaphore after reboot (ansible-lab-config#167) | **Fixed, closed.** Docker on the Semaphore host waits for autofs (`docker.service.d/10-after-autofs.conf`, #178), because the stack bind-mounts from `/shared`. Reboot-tested 11-16 |
| Access | The agent's key reaches only the canaries, the Publisher and the builders directly. **Every other host is reached by ad-hoc `ansible` on the ansible host, pi5** (`ansible.hayweb.org` is an alias for pi5): `cd /etc/ansible-lab-config && ~/ansible-venv/bin/ansible <hosts> -i nb_inventory.yml --vault-password-file=vault/vault_pass.txt -b …` |
| Renovate (#25) | **Done, closed 2026-11-20.** The Mend Renovate app is installed on cvmfs-service and the four service repos, in Interactive mode with "Require config file" (repos without `renovate.json` get no onboarding PR). Dependency Dashboard: #75. Each Mend job's token reaches only its own repo, so the private service tags are read with the Mend org secret `GH_RO_PAT` (fine-grained, read-only Contents on vm/packer/dhcp/dns-service) through a `hostType: github-tags` rule (#76); the nix manager's commit lookups of those inputs are off. A tag bump edits `flake.nix` only: run `nix flake update <input>` on the PR's branch and push `flake.lock` before merging. Renovate's GitHub Actions bumps (#73, #74, then nix-installer v23) wait for a human |
| Weekly lock update | **`.github/workflows/flake-lock.yml`** (#78), not Renovate: Mondays 05:00 UTC (or Run workflow by hand) it runs `nix flake update` with `VM_SERVICE_TOKEN`, opens `chore(deps): weekly nix flake update` with `FLAKE_LOCK_PR_TOKEN` (fine-grained, cvmfs-service Contents + Pull requests RW, so ci runs on it) and auto-merges on green. Ruleset "master: ci must pass" requires `profiles` and `lint` on master, no bypass, so every merge (yours too) waits for ci. First run: #79 (nixpkgs 2026-11-19, flake-utils), merged 11-20 on green, so **the next Publish rebuilds every Profile**. When `GH_RO_PAT` or `FLAKE_LOCK_PR_TOKEN` expires, the tag lookups or the weekly PR fail quietly |
| Loose ends | `tests/union-mount-order.sh`'s 4 FAILs on master were the workstation's own Union Store leaking into `systemd --test` (its live `/nix/store` mount and `/etc/systemd/system`); fixed, the test hides both. Semaphore still shows stale "running" records for tasks 133, 144, 192 and 208. #50 (GC `BUG:` lines): upstream `local-overlay://` noise, RW Branch is collected; see `docs/runbooks/union-gc.md` |
| Next | (1) Cloud, **on hold by the operator**: pinger to Debian 13 and into NetBox (#27), then Promote `cloud` and run its Rollout (#34). (2) Then #23. Every on-prem Group is done; #25 is closed |

## Rollouts (2026-11-16, evening)

This section supersedes everything below where they differ. Each Rollout ticket has the detail.

| Item | State on the evening of 2026-11-16 |
|---|---|
| `base` (#31) | **Wave 2 green** on 12 hosts (Semaphore task 266): pi1, pi3, pi4, pi17, pi18, pijump1, pijump2, dhcp1, dhcp2, dhcptest, netbox1, netbox2. With wave 1 that is 14 of 15 `base` hosts, all union Mode. **unifi** waits for its Debian 13 upgrade (ansible-lab-config#176, MongoDB 4.4). ansible-lab-config #32 is closed, and `add_nix_gc` was retired in its #179 after a fleet check found it skipping everywhere |
| `docker-host` (#32) | Promoted as **revision 16** (#65). **Wave 1 green** on skyline and pi9 (task 268, after task 267 failed on pi9's alloy; see below). `vm_service --help` runs from `stable/docker-host` on both systems, and their containers were unaffected. **pi2 and librenms are still on Debian 12** (the earlier handover was wrong), so wave 2 waits for ansible-lab-config#181. Both are bare metal: pi2 runs Loki and the NUT server, librenms the LibreNMS stack |
| Portainer hosts' alloy | `add_cvmfs_alloy`'s systemd alloy clashed with the Docker alloy, which bind-mounts `/etc/alloy` and runs its `config.alloy`, and keeps its positions in `/var/lib/alloy` (root 0750, ansible-lab-config#146). Task 267 failed to start it on pi9 (CHDIR) and **overwrote pi9's Docker config**. ansible-lab-config#180 (5a8bafb7): on hosts in `portainer`, `group_vars/portainer.yml` sets `cvmfs_alloy_own_paths`, and the systemd alloy runs from `/etc/alloy-cvmfs` and `/var/lib/alloy-cvmfs` through the drop-in `alloy.service.d/cvmfs-paths.conf`. pi9's Docker config was restored with `configure-portainer-alloy-logging.yml -l pi9` (reload in place). The drop-in copies the package wrapper's command line: re-check it on an alloy upgrade |
| `proxmox-node` (#33) | Promoted as **revision 18** (#66). Wave 1 on Saddlehorn (labserver5–7, task 273) **failed at the Repository mount**: `Failed to initialize root file catalog`. Saddlehorn's `vmbr1` carries 192.168.20.101–103/24 on an **isolated** segment: the nodes reach each other, but not 20.1, NetBox, the Publisher or cache1 (20.119), so every real VLAN 20 address goes out the wrong interface. Saddlehorn2 uses a tagged `vmbr1.20` and reaches cache1. Left behind on Saddlehorn: only the cvmfs packages and `/etc/cvmfs`; no fstab entry and no failed units, and quorum held. **Paused** for the operator's network decision (re-address it, route via Management, or start with Saddlehorn2). All nine nodes run PVE 9; the ticket's "PVE 8" is stale. labserverw1 is `degraded` from an existing `zfs-import-scan.service` failure |
| Proxmox access | These hosts connect as `ansible`, and become root. Under `become`, the shell's PATH has no `/usr/sbin`: export it for `pvecm`, `qm` and `ha-manager` |
| New VMs (ansible-lab-config#125) | vm-service master (2014f53, 4d7cc68) runs "cvmfs: clients" after Verify Host. Not deployed (skyline runs a 2026-10-09 image), and `SEMAPHORE_CVMFS_TEMPLATE_ID` (11) is unset. `base` is on `stable`, so it's unblocked; then test with a throwaway VM |
| Repository | Revisions 15 and 17 published pointer-only commits; the Profiles are unchanged. The `stable` Groups: `builder`, `base` (revision 14), `docker-host` (16) and `proxmox-node` (18) |

## Since 2026-11-09 (to 2026-11-16)

This section supersedes everything below where they differ. Progress on the Rollout is on #31.

| Item | State on 2026-11-16 |
|---|---|
| PagerDuty | **The whitelist alerts page PagerDuty** (homelab-opscontrolplane #155, e94fd19, 2026-11-15). Contact point `pagerduty-cvmfs`, file-provisioned in `environments/prod/grafana/provisioning/alerting/pagerduty.yaml`, with a policy route on `service=cvmfs`; the integration key is `pagerduty_integration_key` in `secrets/prod/grafana.enc.yaml`, rendered into the stack's `.env`. Fire-and-clear on prod: trigger sent 14:52:00, resolve 14:57:00 MST; the operator saw the incident open and resolve. **Every gate before the first Rollout now holds** |
| Template gate | Met since 2026-11-06, not open as the 11-09 handover said: "cvmfs: clients" asks for `cvmfs_clients_hosts` (a comma-separated pattern) at launch, and ran green on pi7 alone (task 255). The wrapper is ansible-lab-config's `buildhost-all/cvmfs-clients.yml`; it also runs `local.monitoring.add_cvmfs_alloy` |
| Soak loop | The `tmux -L soakflip` loop on nixcanary-rhel1 was stopped on 2026-11-09 (`kill-server`). No canary runs one now |
| base Profile | #61 (ed0f5d8) added the homelab services' CLIs: `packer_service` (packer-service v0.2.0), `dhcp-service` (v0.1.0) and `dns-service` (v0.1.0), each with its `-api` and `-mcp` entry points; nothing starts them. They are pinned flake inputs that keep their own nixpkgs, like vm-service, and the check `base-service-clis` runs each one's `--help`. All three repos are private: the Publisher's and CI's token (the fine-grained PAT "cvmfs-service vm-service read") was widened to them. Published to `canary` as revision 13 |
| Promotes of base | Revision 11 (pointers in #60: `kcz522m5…` x86_64, `hilx4zma…` aarch64), then revision 14 at 19:58 on 11-15 with the CLIs (#62: `6wzfh12f…` x86_64, `synapxqn…` aarch64). Run on the Publisher as `publisher`, under `flock ~/.local/state/cvmfs-publish/publish.lock`, without `--commit`; the pointers are recorded by PR from a checkout. Hosts on `stable/base` switched to revision 14 by themselves |
| claudecourse | Distro Nix (`nix-bin` 2.26.3) removed by hand as `nix_union_store` prescribes; `/nix.distro` (22 MB) kept. Its `~/.nix-profile` links for grmhay and root dangle (optional cleanup) |
| Wave 1 (11-15) | pi12 (Semaphore task 263) and claudecourse (task 264, after ansible-lab-config#174 created the missing `/usr/local/libexec` for `add_cvmfs_alloy`). Both green, on `stable/base` |
| Cache quota | The client defaults to 20000 MB under `/var/lib/cvmfs` on `/`, more than the 7–10 GB free on the small VMs. `cvmfs_quota_limit_mb` is **4000** in NetBox on dhcp1, dhcp2, dhcptest, netbox1, netbox2 and claudecourse (journal entries 61–66); claudecourse was re-run to apply it (task 265, 243 MB used). Check free space on `/` before every wave |
| Wave 2 | 12 hosts, all on Debian 13 now: pi1, pi3, pi4, pi17, pi18, pijump1, pijump2, dhcp1, dhcp2, dhcptest, netbox1 and netbox2. Pre-flight on 11-15 20:05 passed (no Nix, no `/nix`, dpkg lock free). Scheduled for 2026-11-16 15:23, after the 24-hour gate; see #31 for the result. **unifi** is still on Debian 12 and joins after its upgrade |
| Resign | Mon 2026-11-16 03:00:01: `whitelist re-signed`, `Result=success`. The Cache serves a whitelist signed 2026-11-16 10:00 UTC, expiring 2026-12-16 10:00 UTC. Next run Mon 2026-11-23 03:00 |

## Since 2026-11-06 (to 2026-11-09)

This section supersedes the tables below where they differ.

| Item | State on 2026-11-09 |
|---|---|
| Soak (#29) | **Signed off and closed 2026-11-08.** The operator counted revisions 7, 8 and 10 as Soak Publishes. Revision 10 (Publisher, 2026-11-05 17:34:17; client role only, 4872415) reached all three canaries by itself, with no remount. The sign-off comment on #29 has the table. The `tmux -L soakflip` loops have all stopped: rhel1's was killed on 2026-11-09 |
| Whitelist alerts (#20) | **Live on skyline since 2026-11-08** (homelab-opscontrolplane #151, shipped in its #153, 57b56e1). The `cvmfs-whitelist-probe` stack fetches `.cvmfswhitelist` from the Cache every 15 minutes and logs `status=ok … days_left=N`, using a copy of `publish/whitelist-expiry.sh` taken at v0.6.4. Two Grafana rules, provisioned from `environments/prod/grafana/provisioning/alerting/cvmfs-whitelist.yaml`: under 10 days left, and no good reading in an hour. Both were fired and cleared live (results on #151). Since 2026-11-15 they page PagerDuty (see "Since 2026-11-09"). Days left is not on a dashboard yet; that belongs with #152 in that repo. The runbook's "Expiry alert" section (`docs/runbooks/resign.md`, #58) documents it all |
| ops deploys | homelab-opscontrolplane's `deploy-stack.sh` now exports `STACK_CONFIG_HASH`, a hash of the stack's tracked files. A service that sets the label `ops.config-hash` is recreated when one of those files changes; `docker compose up -d` alone does not do that for a bind-mounted file |
| Resign | Mon 2026-11-09 03:00:00: `whitelist re-signed`, the service exited successfully. The Cache serves a whitelist signed 2026-11-09 10:00 UTC, expiring 2026-12-09 10:00 UTC. Next run Mon 2026-11-16 03:00 |


## Since 2026-10-30 (to 2026-11-05)

From Semaphore task logs and ad-hoc Ansible runs by the operator on the hosts. Ad-hoc commands run as
`ansible` on pi5 from `/etc/ansible-lab-config`, with `-i nb_inventory.yml --vault-password-file=vault/vault_pass.txt`;
the Publisher login is `pi` (sudo asks for a password). Under `sudo` and Ansible's shell, `nix` is not on
PATH: use `/nix/var/nix/profiles/default/bin/nix`. Where this section and the two below differ, this one is newer; #37's
`vm_service` check passed on revision 6 (both systems).

| Item | State on 2026-11-05 |
|---|---|
| Collection | `v0.6.4` pinned in ansible-lab-config (bc6393aa, its #154). `v0.6.3` (#52): leaving union Mode for cache Mode fetches every missing store path (`files/fill-missing-paths.sh`; `nix-store --verify --repair` does not), returning to union removes cache Mode's puller and `fleet` profile, and the client reloads cvmfs whenever the live quota differs from NetBox's. `v0.6.4` (#53): the puller's timer gets a first pull (`OnActiveSec`). ansible-lab-config's #152 sets `force_handlers` on the clients wrapper. #54 (merged, unreleased) only stops the fill task from always reporting changed |
| Agent access | The agent can SSH as `ansible@` to the canaries, pi5 and pi6 (NOPASSWD sudo), not to the NetBox hosts. It drives Semaphore through its API (`~/.config/semaphore/token`) and NetBox through its API (`~/.config/netbox/token`, with NetBox's self-signed certificate pinned as `~/.config/netbox/netbox.crt`; fingerprint confirmed by the operator on netbox1). It asks before every template launch and every NetBox write, and journals each NetBox change on the object |
| nixbuild key | Rotated (#41; the old private key had been exposed in an agent session). New key `SHA256:VM9tUJC5pdsqyAApLQ0yRgI/Gt1L7Ufk/WTqmS304kY` in `publisher.enc.yaml`; `cvmfs: publisher` task 245, then `cvmfs: builders` task 246 (authorised the new key, revoked the old one on pi5 and pi6). Verified 11-03: on the Publisher, `sudo /nix/var/nix/profiles/default/bin/nix store info --store ssh://nixbuild@pi5` (and `@pi6`) answers with no password prompt. Use the short names: root's `/root/.ssh/config` matches `Host pi5`/`pi6` only, so an FQDN offers the wrong key and falls back to a password |
| Reboots of 2026-11-01 | The Publisher, pi6, pi7, nixcanary-deb1 and nixcanary-rhel1 booted at about 01:00. On each: `/nix/store` on `fuse.mergerfs`, `nix-daemon.socket` active, no ordering cycle in `journalctl -b` (#35 holds unattended). pi5 (up since 10-25) and cache1 (since 10-30 12:52) did not reboot; whether they should have is **unverified**. `systemctl is-system-running` was `degraded` only because of `nix-gc.service` |
| Weekly GC (#42) | Failed on all six union hosts on 11-01: `error: deleting '/nix/store/.links/.cvmfscatalog': Read-only file system`. The dirtab's `/nix/store/*` had put a catalog marker in the Lower Store's `.links`. #43 (0756dde) excludes `.links` and removes the marker in the transaction; a publish run by hand on 11-03 applied it. GC then finished on the Publisher (RW Branch 309M → 146M) and the three canaries (unchanged). The docker-host Profile stayed `VALID` with all 142 paths. On 11-04 the agent started `nix-gc.service` on pi5 and pi6, on revision 8 and again on revision 9: `Result=success` all four times, both back to `running` |
| GC counts | Every GC reports hundreds to thousands of paths "deleted" and an absurd "MiB freed" (up to ~44 PiB). The overlay store's GC drops published paths from the local database and counts their sizes; their files stay. Harmless so far. On pi5 and pi6 every run also logs 80–126 `BUG: error: cannot delete path … because it is in use by …` lines; in the pair checked, both paths are in the Lower Store. **#50** (needs triage): is it upstream, do the canaries log it too, and does it leave RW-Branch paths uncollected? |
| Catalog layout (#44, closed) | The old dirtab's `/nix/store/*` had put a `.cvmfscatalog` in **every** published store path, so `nix store verify --no-trust` failed on all of them. #46 (4cfb80d) roots one catalog at `/nix` (ADR 0006; not `/nix/store`, whose non-path entries GC deletes) and `publish/drop-path-catalogs.sh` removed the old markers. The reconciler published it as **revision 8** at 05:03:34 on 11-04: `cvmfs_server check` no problems, 11 catalogs and none under `/nix/store`. On the Publisher, pi7 and nixcanary-deb1 the docker-host closure (142 paths) verifies, copies to an empty store, and survives a GC. Every new revision now refetches the whole `/nix` catalog (about 65k entries, an estimated 8–10 MB); nothing monitors its size yet |
| Publishes | #43 touches no publish input (`flake.nix`, `flake.lock`, `profiles/`), so the reconciler records it without publishing. The 11-03 publish was run by hand as `publisher`: `git reset --hard origin/master`, then `nix run .#publish` (its revision number is not recorded here). To run one by hand, hold the reconciler's lock, `flock ~/.local/state/cvmfs-publish/publish.lock nix run .#publish` (`publisher_lock_file`), **not** `/tmp/cvmfs-publish.lock`: on 11-04 a run under that wrong lock collided with the reconciler's publish of #46 (revision 8, the `/nix` catalog of ADR 0006); its `cvmfs_server transaction` failed and nothing was harmed. The agent can also SSH to the fleet itself as `ansible@<host>.hayweb.org` (NOPASSWD sudo; `sudo -u publisher` for the repository owner): the Publisher, pi5 and pi6 (key added 11-04), and the three canaries |
| nixpkgs bump (#49) | nixpkgs 2026-10-08 → 2026-11-03 (82cf4e5); base Profile `wjw1yr16…` → `kcz522m5…` on x86_64, `f1sfw46…` → `hilx4zma…` on aarch64. The reconciler published it as **revision 9** at 08:12 on 11-04 in 4 minutes: `cvmfs_server check` no problems, none of the catalogs under `/nix/store`. The aarch64 outputs came from cache.nixos.org, so pi5 and pi6 did no real build (no OOM, and no load either: #26 is still unexercised). The devShell permits `minio-client-2025-08-13T08-35-41Z`, which nixpkgs now marks insecure (abandoned upstream); a bump that changes its version fails `nix develop` again. Replacing `mc` is undecided |
| Soak (#29) | **Every manual criterion passes**; what is left is Publishes and the sign-off. **Publishes: 1 of 3** (revision 9) if only Profile-changing Publishes count, 3 if 7 and 8 count: the operator's call. **Revision flip under load: passes** on all three canaries (~450 `jq` runs, 0 failed, no ESTALE). The `tmux -L soakflip` loops still run on rhel1 and pi7; deb1's was stopped for the round trip (log `~ansible/soak-flip.log.rev9`) and not restarted. **Local build plus GC: passes**: `hello` lands in the RW Branch only, and GC leaves the Lower Store and the base Profile alone. **Cache within quota: passes**: deb1 at 1000 MB read 1600 MB, the cache peaked at 928 MB and ended at 637 MB, NOIOERR 0. **cache Mode round trip: passes** on `v0.6.4`, set in NetBox and run through "cvmfs: clients (canaries)": to cache (task 251, then task 252 after #53), and back to union (task 253) with 0 missing paths, `nix-store --verify` clean and the quota back at 20000 MB. The first trip (tasks 248–250, 0.6.2) needed a hand repair, which #52 removed. Not yet shown: a Profile-changing Publish reaching a cache-Mode host by itself. The flake-registry row and `/srv/lower` are gone from all canaries (11-04). Evidence: comments on #29 |
| Resign | Mon 2026-11-02 03:00:01: `whitelist re-signed`, the service and its cleanup both exit 0, and no master key is left on disk. The Cache serves a `.cvmfswhitelist` signed 2026-11-02 10:00 UTC, expiring 2026-12-02 10:00 UTC. Next run Mon 2026-11-09 03:00 |

## Since the morning (2026-10-30, afternoon)

From the Semaphore task logs and the operator's own checks on the hosts, not from an SSH read like the
table below. These rows supersede that table's Publisher Union Store and Canary rows.

| Item | State on the evening of 2026-10-30 |
|---|---|
| Collection | `v0.6.1` pinned in ansible-lab-config. `cvmfs: publisher` task 241 ran `v0.6.0`; `cvmfs: clients (canaries)` tasks 243 and 244 ran `v0.6.1`, green on all three canaries |
| Publisher: daemon | Tasks 236, 238 and 239 failed with nix-daemon and its socket down (`Unit nix-daemon.socket not found`: the units were links into a `/nix/store` that a boot had left unmounted). The operator ran `systemctl daemon-reload` and started the socket by hand; task 240 (`v0.5.0`) then passed. 74713eb stops a daemon that does not answer from failing the version check |
| Publisher: Union Store | Task 241 replaced the daemon's units with plain files and the mount unit with a network mount. Boots at 14:53:44 and 14:57:18: no "ordering cycle" in `sudo journalctl -b`, `/nix/store` on `fuse.mergerfs`, `nix-daemon.socket` active. **#35 closed** |
| Publisher: Publishes | `successfully published revision 6` at 14:03, the first since task 241 wrote the vm-service token. Whether it built `profile-docker-host` with `vm_service` is **unverified** (#37: check `~publisher/.local/state/cvmfs-publish/published` and `profiles/canary/docker-host/*/bin/vm_service`) |
| vm-service access | Private repo. CI reads it with the `VM_SERVICE_TOKEN` secret; the Publisher with `github_access_token` from `publisher.enc.yaml`, written to `/home/publisher/.config/nix/nix.conf` (0600). The token has an expiry: when it lapses, CI and the publish fail with a 404 |
| Canary hosts | All three on the Repository's Lower Store through the Cache (pi7 from task 242, nixcanary-deb1 and nixcanary-rhel1 from 243), PATH on `profiles/canary/base/<system>`, daemon units as files. nixcanary-deb1's boot had left its union unmounted, which #39 handles. nixcanary-rhel1 boot at 14:50:13 clean. **#28 closed** |
| Canary sandbox | `buildhost-all/group_vars/tag_nix_canary.yml` in ansible-lab-config (#122, closed). Task 244: the gate accepted `2.30.0+chrootfix` on all three and the sandboxed smoke build passed. Tasks 242–243 had rewritten `nix.conf` with the role default (sandbox off) in between |
| nixcanary-rhel1 sudo | `ansible` had lost NOPASSWD: RedHat's `sudoers.d/wheel` from `add_adminuser` overrides it. Fixed by hand; the role fix is ansible-lab-config#126 (open) |
| Soak (#29) | Started after task 244; comment on #29. Earliest sign-off 2026-11-06. Publishes count from the first after task 244 |

## Live state (read over SSH on 2026-10-30, 11:29–11:35 MST)

Read as `ansible` over SSH with `BatchMode` (FQDNs only; short names fail host-key checks). Nothing was
changed on any host. A row marked **unverified** could not be read today; its source is named. The
Publisher Union Store and Canary rows are superseded by "Since the morning" above.

| Item | State on 2026-10-30 |
|---|---|
| Publisher: Union Store | **Down since the 10-30 10:41 reboot.** `systemd` found an ordering cycle (`local-fs.target` → `nix-store.mount` → `cvmfs\x2dclient-nix.hayweb.org.mount` → `network-online.target` → … → `local-fs.target`) and deleted the `nix-store.mount` start job. `/nix/store` is not mounted, so `nix-daemon.service` (a symlink into the profile under `/nix`) "could not be found". The client mount `/cvmfs-client/nix.hayweb.org` is up. #35's boot-order test, `tests/union-mount-order.sh`, runs only by hand under `nix develop` on a Debian 13 workstation (systemd 257): nixpkgs' systemd 262 does not reproduce the cycle, so it is not a flake check |
| Publisher: repository mount | `cvmfs_server list` says `nix.hayweb.org (stratum0 / S3 - gw/mountless)`; `/cvmfs/nix.hayweb.org` is an empty directory after the reboot. Whether the next real Publish remounts it on its own is **unverified** |
| Publisher: size | Configured as 4 vCPU / 12 GB (operator, 2026-10-30). The guest sees 4 vCPUs but `MemTotal` 8 138 012 kB (7.8 GiB) after the 10:41 reboot. Check the VM's memory and balloon settings in Proxmox before reading a recurring OOM as "12 GB is not enough" (#26) |
| Publisher: timers | `cvmfs-publish.timer` every ~5 min; every run since 10-28 02:46 says `already published dd9e3c1c7940; nothing to do`. `cvmfs-resign.timer` next fires Mon 2026-11-02 03:00; it has not run since the reboot |
| Publisher: last Publishes | 2026-10-27 18:34 `successfully published revision 3` (commit 084d1eb, then the first Promote of `builder`, 18:39); 2026-10-27 19:46 re-pointed all five `canary` Groups (dd9e3c1) |
| Publisher: failures | 10-26 20:59 and 10-27 10:17 `exit-code`; **10-27 10:33 `oom-kill`**; **10-28 02:43 `exit-code`, the git fetch from github.com timed out**. In the 10-27 OOM the kernel log names only `(sd-pam)` of uid 1003 and `telegraf` (10:32:08, 10:32:12) as victims; the process killed inside `cvmfs-publish.service` is not in the journal. Diagnosis and the fetch retry are #26 |
| Channels | `canary`: `base`, `builder`, `cloud`, `docker-host`, `proxmox-node`, each for `aarch64-linux` and `x86_64-linux` (all re-pointed 10-27 19:46). `stable`: only `builder`, both systems (10-27 18:39, same store paths as `canary/builder`). There is no `stable/base` |
| Cache (`cache1`) | nginx active; `HEAD /cvmfs/nix.hayweb.org/.cvmfspublished` → 200, `X-Cache-Status: HIT`, `Last-Modified: Wed, 28 Oct 2026 02:46:35 GMT`. Access logs since 10-26: 3008 EXPIRED, **984 HIT**, 76 MISS; HITs include data objects (`/data/28/92550d…C` for both 192.168.50.5 and the Publisher). Cache directory 1.5 MB |
| Cache clients | 192.168.20.118 (Publisher, 1326 requests), 192.168.50.5 (1377), 192.168.50.6 (1356), plus a few from this workstation and 192.168.70.3. .50.5/.50.6 are probably the Builders pi5/pi6 (no PTR; **unverified**, `ansible@pi5`/`pi6` refuses the key). No Canary host's address appears |
| Canary hosts | `pi7` (Debian 13 aarch64), `nixcanary-deb1` (Debian 13 x86_64), `nixcanary-rhel1` (RHEL 10.2 x86_64): all `nix (Nix) 2.30.0+chrootfix`, `/nix/store` is `nixstore fuse.mergerfs`, and the nix-daemon drop-in's `lower-store` is the stand-in `/srv/lower`. `nix config show` on nixcanary-deb1: `sandbox = true`, `sandbox-fallback = true` (pi7 and rhel1 read the same on 10-28; not re-read today) |
| Canary Repository mount | None of the three mounts the Repository. pi7 has the cvmfs packages but no `nix.hayweb.org` config and an empty `/cvmfs`; nixcanary-deb1 and nixcanary-rhel1 have no cvmfs package and no `/cvmfs` |
| Canary PATH | `/etc/profile.d/cvmfs-nix.sh` on all three says `channel=stable group=base` and points at `/cvmfs/nix.hayweb.org/profiles/stable/base/<system>/bin`, which exists on no host. NetBox's seed data (`nix_hosts` in ansible-lab-config's bootstrap-netbox `vars/devices.yml`) gives them `canary`. Why the role wrote `stable` is #28's first question |
| Canary sandbox settings | `nix_union_sandbox`/`nix_sandbox_fork` are still not in ansible-lab-config's group vars for `tag_nix_canary` (ansible-lab-config#122, open), so a `cvmfs: clients (canaries)` run would turn their sandbox off. Read from a 10-28 clone of ansible-lab-config |
| Builders `pi5`, `pi6` | **Unverified**: SSH as `ansible` refuses the key. The Cache's logs suggest they fetch from the Repository |
| Whitelist | Resigned unattended by `cvmfs-resign.service` (#19). The expiry alert (#20, homelab-opscontrolplane half) is not live |
| Renovate | (Superseded: running since 2026-11-20, see the top table.) Not running: `renovate.json` exists, but no Renovate PR, onboarding PR or Dependency Dashboard on any grmhay repo (10-28). #25. Once it runs, a tag bump of a `grmhay/*` service input (the `customManagers` entry, #21) edits `flake.nix` only: run `nix flake update <input>` on the PR's branch and push `flake.lock` to the PR before merging it |
| vm-service curl install | Never existed as automation: the only `curl` is vm-service's README. No `vm_service` binary on the Publisher, the Cache or the canaries (10-28). The service itself runs as a container on skyline |
| First boot of new VMs | packer-service runs no Ansible; vm-service's post-create chain triggers Semaphore "Buildhost All", then "Verify Host". Nothing in that chain installs CVMFS or Nix (10-28) |
| Cloud host `pinger` | **Unverified**: `pinger.hayweb.org` does not resolve from here and `pinger` is in neither ansible-lab-config inventory. Debian 12, x86_64 per #23. #27 |

Finished and closed: S1–S3 (#1–#3, `docs/spikes/`), the four long-lived VMs (#5), the Publisher's first-run
fixes (#15–#17), secrets under Semaphore (#18), the chroot-fix fork on the canaries (#14,
`docs/canary-nix-fork.md`), the unattended resign (#19), the whitelist alert (#20), and from #23: #21, #24, #28, #29, #30, #35, #37, #41, #42, #44. Open by choice: #4 waits for `verify-origin` from
a cloud host (now #27). #6, #9 and #13 wait on a Nix release with the chroot-parent fix.

## Next: spec #23

The order and the gates are in the plan (`plans/0001-nix-over-cvmfs.md`, "Amendments 2026-10-30"). In short:
#28 is done, and the Soak (#29) was signed off on 2026-11-08. #26 is closed. The whitelist alerts (#20)
page PagerDuty, every host's Group is in NetBox (#30), and "cvmfs: clients" takes a host limit, so every
gate holds. See "Rollouts" above: `base` waits only for unifi, `docker-host` for pi2 and librenms (#181),
and `proxmox-node` for a decision on Saddlehorn's network. `cloud` (#34) waits for #27. #125 in
ansible-lab-config (new VMs) is unblocked. #25 (Renovate) is done (top table).

## Group per host (#30, done)

Every host the inventory targets has an explicit `nix_group` and `nix_channel` in NetBox since 2026-11-06
(journal entries 3–60), as drafted here and confirmed by the operator. The inventory's `keyed_groups` puts
each host in one group per Group: `nix_group_base`, `nix_group_docker_host`, `nix_group_proxmox_node`,
`nix_group_cloud`, `nix_group_builder` (ansible-lab-config #155, #156; keyed_groups turns hyphens into
underscores). A Rollout limits a client run with `--limit nix_group_<Group>`. `tests/test_nix_inventory.sh`
on pi5 (lab-config fc467dc9) checks both and passes with 0 failures.

The hosts are every `status: active` device the inventory targets (`nb_inventory.yml` filters out
switches, APs, routers, UPSs and the ATS) and every active VM. "OS/arch" is from an Ansible fact gather of
all 35 hosts on 2026-11-05 (pi5's controller, `~ansible/os-facts.txt`), updated for the operator's Debian 13
upgrades to 2026-11-16 (re-read); **bold** marks Debian 12, which is
not a supported client. NetBox's platform field is stale for most hosts (it still says Bookworm or PVE 8
for hosts on Debian 13). `nix_group` is a select field (base, docker-host, proxmox-node, cloud, builder) on
devices and VMs.

| Host | Kind | OS/arch | Group | Channel | Notes |
|---|---|---|---|---|---|
| `publisher` | VM | Debian 13 x86_64 | `builder` | `canary` | The Publisher. No NetBox platform |
| `pi5` | device | Debian 13 aarch64 | `builder` | `stable` | Builder; also a docker host (`[portainer]`) |
| `pi6` | device | Debian 13 aarch64 | `builder` | `stable` | Builder |
| `cache1` | VM | Debian 13 x86_64 | `base` | `stable` | Not a client: `clients.yml` excludes `nix_cache` |
| `pi7` | device | Debian 13 aarch64 | `base` | `canary` | Canary host |
| `nixcanary-deb1` | VM | Debian 13 x86_64 | `base` | `canary` | Canary host |
| `nixcanary-rhel1` | VM | RHEL 10.2 x86_64 | `base` | `canary` | Canary host |
| `pi1` | device | Debian 13 aarch64 | `base` | `stable` | The Ansible controller |
| `pi3` | device | Debian 13 aarch64 | `base` | `stable` |  |
| `pi4` | device | Debian 13 aarch64 | `base` | `stable` | `pidnsdev` |
| `pi12` | device | Debian 13 aarch64 | `base` | `stable` || On `stable/base` since wave 1 (#31) |
| `pijump1` | device | Debian 13 aarch64 | `base` | `stable` | Jump host |
| `pijump2` | device | Debian 13 aarch64 | `base` | `stable` | Jump host |
| `pi17` | device | Debian 13 aarch64 | `base` | `stable` | `pidns1`, DNS server |
| `pi18` | device | Debian 13 aarch64 | `base` | `stable` | `pidns2`, DNS server |
| `unifi` | device | **Debian 12 x86_64** | `base` | `stable` |  |
| `netbox1` | VM | Debian 13 x86_64 | `base` | `stable` || Quota 4000 MB |
| `netbox2` | VM | Debian 13 x86_64 | `base` | `stable` || Quota 4000 MB |
| `dhcp1` | VM | Debian 13 x86_64 | `base` | `stable` || Quota 4000 MB |
| `dhcp2` | VM | Debian 13 x86_64 | `base` | `stable` || Quota 4000 MB |
| `dhcptest` | VM | Debian 13 x86_64 | `base` | `stable` || Quota 4000 MB |
| `claudecourse` | VM | Debian 13 x86_64 | `base` | `stable` | Distro `nix-bin` removed; on `stable/base` since wave 1 (#31). Quota 4000 MB |
| `skyline` | device | Debian 13 x86_64 | `docker-host` | `stable` | vm-service, Caddy and the ops stacks |
| `librenms` | device | **Debian 12 x86_64** | `docker-host` | `stable` | `[portainer]`; NetBox role `monitoring` |
| `pi2` | device | **Debian 12 aarch64** | `docker-host` | `stable` | `[portainer]`; Loki |
| `pi9` | device | Debian 13 aarch64 | `docker-host` | `stable` | `[portainer]` |
| `labserver5` | device | Debian 13 x86_64 (PVE 9) | `proxmox-node` | `stable` | Saddlehorn; first wave of its Rollout |
| `labserver6` | device | Debian 13 x86_64 (PVE 9) | `proxmox-node` | `stable` | Saddlehorn; first wave |
| `labserver7` | device | Debian 13 x86_64 (PVE 9) | `proxmox-node` | `stable` | Saddlehorn; first wave |
| `labservera` | device | Debian 13 x86_64 (PVE 9) | `proxmox-node` | `stable` | Saddlehorn2 |
| `labserverb` | device | Debian 13 x86_64 (PVE 9) | `proxmox-node` | `stable` | Saddlehorn2 |
| `labserverc` | device | Debian 13 x86_64 (PVE 9) | `proxmox-node` | `stable` | Saddlehorn2 |
| `labserverd` | device | Debian 13 x86_64 (PVE 9) | `proxmox-node` | `stable` | Saddlehorn2 |
| `labserverw1` | device | Debian 13 x86_64 (PVE 9) | `proxmox-node` | `stable` | Standalone node |
| `proxmoxbackup1` | device | Debian 13 x86_64 (PBS) | `proxmox-node` | `stable` | Backup server; NetBox role `storage` |

Not in the inventory, so no Group: `imagebuilder` (RHEL 8, `decommissioning`), the VM `grow-test-rhel2`
(`failed`), and `filer1` (TrueNAS, which hosts the Origin; static `[truenas]` only). labserver3 and labserver4
are **no longer in NetBox at all**. `pinger` is not in NetBox yet and gets `cloud`/`stable` when it is
registered (#27).

Decided with the operator (2026-11-05) for #31–#34:

- **Debian 12: nine hosts** on 11-05 (dhcp1, dhcp2, dhcptest, netbox1, netbox2, pijump1 and unifi in `base`;
  librenms and pi2 in `docker-host`). The supported clients are Debian 13 and RHEL 10: each is upgraded to
  Debian 13 before its Group's Rollout. By 2026-11-15 the operator had upgraded the six in #175 and pijump1; unifi (#176), librenms and pi2 (#181) are still on Debian 12. Every `proxmox-node` and Builder host is on Debian 13.
- **Saddlehorn stays the first `proxmox-node` wave.** labserver5–7 run PVE 9 like every other node, so
  the plan's reason ("the older PVE 8 cluster") no longer holds, but it is still the older cluster.
- **Architecture:** every Pi is aarch64 and everything else is x86_64. The first waves are then:
  `base`: Debian 13 x86_64 (claudecourse) and Debian 13 aarch64 (one Pi); `docker-host`: skyline (x86_64)
  and pi9 (aarch64); `proxmox-node`: x86_64 only.
- pi5 is both a Builder and a docker host; its Group is `builder`.
- NetBox's platform field is stale on most hosts; correcting it would help the Rollouts.

## Triage conventions

- Labels: one category (`enhancement` / `bug`) and one state per issue (`docs/agents/triage-labels.md`).
- **`blocked`** is a flag next to the state label, not a state: the issue waits on something outside this repo,
  named in its body or latest comment. Agents skip `ready-for-agent` issues that carry it. Remove it when the
  blocker clears; no re-triage needed. Today it is on #6 and #13 (both wait on a Nix release with the #9 fix).
- Comments posted during triage start with `> *This was generated by AI during triage.*`

## Template repo (grmhay/pythonproject)

The `blocked` flag is standard in the template: #28 added it, and #29 (merged 2026-10-19) fixed its review
findings. The Sandbox Loop filters `blocked` on GitHub's side, the glossary defines the Blocked flag, and
`create-python-project.sh` offers to create the five triage labels plus `blocked` on a new repo. Existing
projects get the loop and the triage labels doc on `copier update`; their `CLAUDE.md`, `CONTEXT.md` and
`README.md` are project-owned and stay as they are.

## Working notes

- **Ansible collection:** since `v0.1.0` (83734c8), `ansible/` installs as the collection `grmhay.cvmfs_service`
  from the git subdirectory. Its roles are `grmhay.cvmfs_service.<role>`, and its playbooks run as
  `grmhay.cvmfs_service.publisher`, `cache`, `builders` and `clients`. Consumers pin it by tag, so a role change
  they need means a new tag.

- **vm-service:** `--prefix 192.168.20.0/24` lets it pick a clean address from NetBox's reservable range; there
  is no NetBox token in this environment for looking one up. `get-job` does not print config/verify state:
  `GET $VM_SERVICE_URL/jobs/<id>` with the `.env` `API_TOKEN` does. Changes land on vm-service `main` through
  merged PRs, not direct pushes. Until vm-service#209's fix (PR #210, merged 2026-10-19) is deployed, new VMs
  get a short FQDN (`hostname -f` without `hayweb.org`); 103, 109, 111 and 112 keep it until re-created or patched. Its first-boot Ansible run keeps going after
  `create-vm` returns, so wait for it before using apt. A re-created VM keeps its name, so remove the stale
  `known_hosts` entry. Confirm a VMID with `get-vm` before `destroy-vm`.
- **Auto mode** blocked these until the user explicitly asked for them: `vm_service create-vm`, uploads to the
  real bucket, `gh pr create`, `gh pr merge`, and editing an issue comment. Ask, or have the user add permission
  rules.
- **mkfs** needs an empty bucket, and the Cache must not hold copies from an earlier attempt. `-w` is the bucket,
  never the Cache.

## Standing rules

- VMs come from vm-service, created by the agent; throwaway ones are destroyed afterwards.
- MinIO buckets, policies and keys are made **by hand** by the user; scripts only prepare the commands.
- When handing the user commands, put `nix develop` and any `mc` command that prompts for the MinIO admin password
  (`mc alias set …`) in their own block, then the rest after a break. A pasted block loses the rest to the new
  shell or the password prompt. `server/minio/RUNBOOK.md` §2 shows the layout.
- Only `*.enc.yaml` is committed (age recipient shared with homelab-opscontrolplane). Never print secret values.
- Confirm before outward-facing actions (issues, PRs, pushes) unless asked. Auto mode also blocks filing an
  issue the user did not ask for.

## Other loose ends

- grmhay/packer-service#111 (needs-triage): raise the Debian 13 and RHEL 10 templates' default root disk to
  100G (amended from 60G on 2026-10-20), so Nix hosts built from them don't fill `/`. Every VM from those
  templates is then at least 100G; vm-service `--disk` only grows.

- pidns1 and pidns2 report different `hayweb.org` SOA serials: seen 2026-10-16, still different on 2026-10-19
  (1771979346 on 192.168.40.17, 1771807930 on 192.168.50.17). Not investigated.
- homelab-opscontrolplane: optional truenas-cert-pusher change to log the "waiting for certificate" state at INFO
  without backoff (offered, not filed).
