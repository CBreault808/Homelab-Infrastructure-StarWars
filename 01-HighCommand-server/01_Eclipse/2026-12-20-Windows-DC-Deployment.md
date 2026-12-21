# 🛠️ After-Action Report: Eclipse – Windows Active Directory Deployment

**Date:** 2026-12-20  
**VM:** Eclipse  
**OS:** Windows Server 2022 Standard Evaluation (Server Core)  
**Function:** Primary Active Directory Domain Controller & DNS Server  
**Node / Fleet:** HighCommand  
**Domain:** ImperialNavy.local  
**Snapshot Created:** `Clean-DC-Baseline`

**Fleet SysAdmin:** CBreault808

---

## 🎯 Mission Objective

Deploy and configure the `Eclipse` VM on the `HighCommand` Proxmox node as a lightweight, CLI-only Windows Server 2022 Core Domain Controller. Establish the root Active Directory forest (`ImperialNavy.local`), configure internal and external DNS forwarding, optimize virtualized hardware and storage footprint, and create a clean rollback baseline prior to deploying Windows 11 Enterprise LTSC client and admin workstations.

---

## ✅ Summary of Tasks

### 💿 ISO Staging & Storage Verification
- Staged required installation and driver media directly onto Proxmox `local` storage:
  - `virtio-win.iso` (877.37 MB — Fedora VirtIO Windows drivers & QEMU Guest Agent)
  - `WinServer2022_Eval.iso` (5.04 GB — Windows Server 2022 Standard Evaluation)
  - `Win11_Enterprise_LTSC_2024.iso` (5.11 GB — Lightweight client/admin image for upcoming phase)
- Verified thin-provisioned storage headroom via `lsblk` on `HighCommand` (`141.2G` available in `pve-data` / `local-lvm`).

---

### 🖥️ VM Provisioning & OS Installation
- Provisioned `Eclipse` in Proxmox using resource-efficient virtual hardware:
  - **Machine / BIOS:** `q35` with `OVMF (UEFI)` + EFI disk
  - **Storage Controller / Disk:** `VirtIO SCSI single`, 32 GiB thin-provisioned disk with `Discard` (TRIM) enabled
  - **CPU / Memory:** 2 vCPUs (`host` type), 2048 MiB RAM with ballooning enabled
  - **Network:** `VirtIO (paravirtualized)` bridged to `vmbr0`
- Installed **Windows Server 2022 Standard Evaluation (Server Core)** without Desktop Experience to minimize RAM and disk overhead.
- Loaded VirtIO SCSI storage driver (`amd64\2k22`) during setup, followed by silent installation of VirtIO Guest Tools and QEMU Guest Agent from drive `D:`:

```powershell
Start-Process msiexec.exe -ArgumentList "/i D:\virtio-win-gt-x64.msi /qn /norestart" -Wait
Start-Process msiexec.exe -ArgumentList "/i D:\guest-agent\qemu-ga-x86_64.msi /qn /norestart" -Wait
```

---

### 🌐 Network & Host Configuration
- Configured host identity and static IPv4 addressing via `sconfig`:
  - **Hostname:** `Eclipse`
  - **Static IPv4:** `192.168.0.50` / `255.255.255.0` (`/24`)
  - **Default Gateway:** `192.168.0.1`
- Verified IP address availability prior to assignment to prevent DHCP lease collisions on the local subnet.

---

### 🧩 Active Directory & DNS Promotion
- Installed the Active Directory Domain Services (AD DS) role and management tools:

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

- Promoted `Eclipse` to the primary Domain Controller for a new forest:

```powershell
Install-ADDSForest -DomainName "ImperialNavy.local" -InstallDns -Force
```

- Key domain settings:
  - **Hostname:** `Eclipse`
  - **FQDN:** `Eclipse.ImperialNavy.local`
  - **NetBIOS Name:** `IMPERIALNAVY`
  - **DNS Forwarders:** Configured Cloudflare (`1.1.1.1`) and Google (`8.8.8.8`) via `Add-DnsServerForwarder` for external resolution.
- Disabled `sconfig` auto-launch (`Set-SConfig -AutoLaunch $false`) so future console logins drop directly into a clean PowerShell/CLI session.

---

### 🔍 Health & Service Verification
- Verified core AD and DNS services (`NTDS`, `DNS`, `Netlogon`, `W32Time`) are `Running` with `Automatic` startup.
- Confirmed `NETLOGON` and `SYSVOL` shares initialized properly via `net share`.
- Executed `dcdiag /q` to validate Domain Controller diagnostics.

---

## 💡 Insights and Breakthroughs

- **Proxmox Host DNS Resolution:**  
  Encountered `Temporary failure in name resolution` when attempting to pull `virtio-win.iso` via Proxmox's *Download from URL* feature. Resolved by updating Proxmox's host DNS (`System > DNS`) from the local router (`192.168.0.1`) to `1.1.1.1` / `8.8.8.8`.

- **UEFI Boot Order Priority with Multiple ISOs:**  
  Attaching `virtio-win.iso` as a second CD/DVD drive caused UEFI (`OVMF`) to prioritize the non-bootable driver ISO ahead of `WinServer2022_Eval.iso`, falling back to PXE boot. Resolved by explicitly ordering `ide2` first, `scsi0` second, and disabling boot on `ide0` under `Options > Boot Order`.

- **Server Core Resource Footprint vs. GUI:**  
  Running Server Core eliminates unnecessary desktop overhead on the DC while preserving full PowerShell and remote RSAT manageability.

- **Static IP Visibility on Consumer Routers:**  
  Confirmed that consumer routers omit IPv4 tooltips for devices configured with static IPs outside DHCP leases; verified active connectivity via Proxmox's QEMU Guest Agent summary and ICMP tests instead.

- **Post-Promotion `DFSREvent` Behavior:**  
  `dcdiag /q` reported an initial `DFSREvent` warning immediately after first boot while `SYSVOL` finished initializing; verified via `net share` that both `SYSVOL` and `NETLOGON` were actively shared and healthy.

---

## 🛡️ Snapshot Details

- **Snapshot created after ejecting installation ISOs and performing a graceful shutdown (`Stop-Computer`):**
  - **Name:** `Clean-DC-Baseline`
  - **State:** Clean shutdown (RAM excluded)
  - **Purpose:** Verified rollback point prior to client workstation deployment, OU/user provisioning, and Group Policy testing
  - **Tool:** Proxmox Web UI > `Eclipse` > Snapshots > Take Snapshot

---

## 📌 Next Steps

- **Deploy a base Windows 11 Enterprise LTSC 2024 VM and convert it into a Sysprepped Proxmox template for Linked Clones**
- **Spin up two Linked Clone workstations: an Admin Terminal (with RSAT tools and PowerShell ISE) and a standard Client Workstation**
- **Join both Windows 11 VMs to `ImperialNavy.local` and verify DNS resolution and domain authentication**
- **Develop PowerShell automation scripts for OU/user provisioning, AD documentation, and Windows Evaluation license expiration monitoring**

---

*End of Report*