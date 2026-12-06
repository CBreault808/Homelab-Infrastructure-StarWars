# After-Action Report: Repository Reconfiguration & Automated Maintenance - DeathSquadron

**Date:** 2026-11-20

**Subject:** Migration to PVE No-Subscription Repository and Automated Patch Scheduling

**Commander:** CBreault808

**Ship ID:** DeathSquadron (Primary Node)

---

## 📌 Summary
Following earlier repository access limitations on DeathSquadron, APT package sources were reconfigured to utilize the official Proxmox VE 8 (bookworm) No-Subscription Repository. A full system and kernel upgrade was executed, followed by the deployment of a custom Bash maintenance script `auto_update.sh` scheduled via anacron to accommodate intermittent fleet power-down cycles.

---

## 🔧 Actions Taken

- Inspected `/etc/apt/sources.list.d/` and identified legacy buster codename entries and unauthorized enterprise repository configurations (pve-enterprise.list and ceph.list)
- Commented out active enterprise lines in `pve-enterprise.list` and `ceph.list` to eliminate 401 Unauthorized errors
- Corrected the pve-no-subscription repository entry to target Debian bookworm and verified active sources via `grep -rn "^deb"`
- Executed `apt update && apt dist-upgrade -y`, upgrading pve-manager to 8.4.21 and installing Linux kernel 6.8.12-43-pve
- Rebooted DeathSquadron and confirmed the new kernel loaded cleanly via pveversion
- Created `/root/scripts/auto_update.sh` using non-interactive apt-get commands (update, dist-upgrade, autoremove), timestamped logging to `/var/log/proxmox_auto_update.log`, and `/var/run/reboot-required` detection with wall terminal broadcasts
- Installed anacron and configured `/etc/anacrontab` to execute `auto_update.sh` every 7 days with a 5-minute boot delay
- Validated syntax `anacron -T` and executed a forced test run `anacron -f -n`, confirming spool timestamp generation (20261120) and clean log output

---

## ✅ Outcome

- Repository Status: Active and verified on bookworm pve-no-subscription with zero enterprise repo conflicts
- System & Kernel Version: Upgraded from kernel 6.8.4-2-pve to 6.8.12-43-pve (pve-manager 8.4.21)
- Automation Status: `auto_update.sh` tested and operational under anacron job proxmox-auto-update
- Power-Cycle Resilience: Missed update windows during cold-ship power-downs now automatically execute 5 minutes after next startup

---

## 📡 Tactical Note

Because DeathSquadron is powered down between active lab engagements, standard cron jobs would routinely miss overnight maintenance windows. Utilizing anacron ensures patch compliance catches up automatically after boot without requiring 24/7 uptime. Automatic reboots were intentionally excluded from `auto_update.sh` to prevent unannounced VM shutdowns during active operations; instead, `/var/run/reboot-required` triggers a log warning and live terminal broadcast.

---

## 📍 Next Steps

- [ ] Upload auto_update.sh to the central Bash scripts repository on GitHub
- [ ] Review `/var/log/proxmox_auto_update.log` after the next 7-day cycle to confirm unattended execution
- [ ] Configure log rotation (logrotate) for `/var/log/proxmox_auto_update.log` to manage long-term disk usage
- [ ] Update resume and LinkedIn profile with Linux systems administration, Bash scripting, and task scheduling (anacron) experience

---

**End of Report**

*Filed to Naval High Command archives*