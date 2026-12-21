# After=Action Report: Proxmox Auto Install - HighCommand

**Date:** 2026-12-19  
**Subject:** Successful headless installation of Proxmox VE using automatic installation assistant 
**Commander:** CBreault808  
**Fleet ID:** High Command (Primary Node)

**Focus:** Repeatable bare-metal provisioning, declarative configuration (`answer.toml`), and cross-VM build workflows.


---

## Objective
Provision Proxmox VE 8.4-1 headlessly on the OptiPlex 7060 Micro (`192.168.0.182`) without requiring a local monitor or keyboard, matching the patch family (`pve-manager 8.4.21`) of the primary Linux node (`192.168.0.181`).

## Build Environment & Tooling
* Provisioned Devastator VM on Proxmox host `DeathSquadron` and configured Proxmox USB Passthrough to expose a clean 32GB flash drive as `/dev/sda`.
* Added the Proxmox Bookworm no-subscription repository and GPG key to install `proxmox-auto-install-assistant` and `xorriso` (resolving an initial `unattended-upgrade` `dpkg` lock by monitoring background PIDs via `ps aux`).
* Verified the downloaded `proxmox-ve_8.4-1.iso` image integrity via `sha256sum -c`.

## Declarative Configuration & ISO Compilation
* Authored a declarative `answer.toml` file specifying `ext4` on `nvme0n1` and static networking.
* Validated syntax with `proxmox-auto-install-assistant validate-answer`, resolving a schema requirement by adding `filter.ID_NET_NAME = "en*"` to explicitly bind the static IP configuration to the physical NIC.
* Injected the validated answer file directly into the ISO (`--fetch-from iso`) and flashed the resulting `proxmox-auto-7060.iso` to `/dev/sda` using `dd` with `bs=4M conv=fdatasync`.

## Validation & Outcome
Confirmed end-to-end automated execution: the target node booted from USB, acquired network connectivity on `eno1`, parsed `answer.toml` cleanly, and isolated the storage capacity check prior to touching disk partitions—leaving a verified, reusable `answer.toml.example` template in Git for future node builds.

---

## Sample `answer.toml` file

*NOTE:* This file serves as a custom-made template for future deployments. All private information has been scrubbed

```
[global]
keyboard = "en-us"
country = "us"
fqdn = "node-name.homelab.local"
mailto = "admin@example.com"
timezone = "America/New_York"
root_password = "CHANGE_ME_STRONG_PASSWORD"

#Optional: Add your public SSH key for immediate passwordless access
root_ssh_keys = [
    "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... user@workstation"
]

#using source = "DHCP" will allow Gateway to assign IP address. Proxmox typically only accepts Static IPs that are manually configured

[network]  
source = "from-answer"
cidr = "xxx.xxx.x.xxx/24"
dns = "xxx.xxx.x.x"  #DNS Server will typically be the same IP as Gateway
gateway = "xxx.xxx.x.x"
filter.ID_NET_NAME = "en*"

[disk-setup]
filesystem = "ext4"
disk_list = ["nvme0n1"]
```
---
*End of Report*