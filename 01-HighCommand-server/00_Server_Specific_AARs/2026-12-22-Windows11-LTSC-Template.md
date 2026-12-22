# 🛠️ After-Action Report: Win11-LTSC-Template – Windows 11 Sysprep Golden Image

**Date:** 2026-12-22  
**VM / Template:** `Win11-LTSC-Template` (VM ID `200`)  
**OS:** Windows 11 Enterprise LTSC 2024 Evaluation  
**Function:** Sysprepped Proxmox Golden Image for Linked Clone Workstations  
**Node / Fleet:** HighCommand  
**Domain:** Workgroup (Pre-Domain Baseline for `ImperialNavy.local`)  
**Template Status:** Converted & Read-Only Locked  

**Fleet SysAdmin:** CBreault808

---

## 🎯 Mission Objective

Build, optimize, and generalize a lightweight **Windows 11 Enterprise LTSC 2024** virtual machine (`VM 200`) on the `HighCommand` Proxmox node and convert it into a read-only Proxmox template (`Win11-LTSC-Template`). Eliminate bloatware, configure VirtIO paravirtualized drivers and QEMU Guest Agent integration, strip unique machine Security Identifiers (SIDs) via Sysprep, and establish a storage-efficient golden image for deploying Linked Clone workstations (`Sovereign` Admin Terminal and `Executrix` Client Workstation).

---

## ✅ Summary of Tasks

### 🖥️ VM Provisioning & Boot Order Configuration
- Provisioned `Win11-LTSC-Template` (`VM 200`) in Proxmox with Windows 11 hardware requirements and thin-provisioning optimizations:
  - **Machine / BIOS:** `q35` with `OVMF (UEFI)`, pre-enrolled EFI disk, and virtual `TPM v2.0` (`local-lvm`)
  - **Storage Controller / Disk:** `VirtIO SCSI single`, `40 GiB` thin-provisioned disk on `local-lvm` with `Discard` (TRIM) and `SSD emulation` enabled
  - **CPU / Memory:** 2 vCPUs (`host` type), `4096 MiB` RAM
  - **Network:** `VirtIO (paravirtualized)` bridged to `vmbr0`
  - **Installation Media:** Attached `Win11_Enterprise_LTSC_2024.iso` (`ide2`) and `virtio-win.iso` (`ide0`)
- Configured UEFI boot priority (`Options > Boot Order`) prior to first power-on (`ide2` first, `scsi0` second, `ide0` and `net0` disabled) to bypass empty-disk and PXE boot loops.

---

### 💿 OS Installation, OOBE & VirtIO Integration
- Installed **Windows 11 Enterprise LTSC Evaluation** (non-`N` edition) onto the `40 GiB` virtual disk after loading the `amd64\w11` **Red Hat VirtIO SCSI pass-through controller** driver during setup.
- Completed the Out-of-Box Experience (OOBE) offline using the **"I don't have internet" -> "Continue with limited setup"** path to create a clean local administrator account without Microsoft Account telemetry or cloud sync dependencies.
- Installed the complete **VirtIO Guest Tools** suite (`virtio-win-guest-tools.exe`) from `virtio-win.iso` to enable paravirtualized networking, SPICE display scaling, memory ballooning, and QEMU Guest Agent telemetry in Proxmox.

---

### 🧹 BitLocker Remediation, Sysprep & Template Conversion
- Disabled automatic Windows 11 24H2 BitLocker device encryption on `C:` and verified full decryption prior to generalization:

```powershell
manage-bde -off C:
manage-bde -status C:
```

- Executed Sysprep to strip unique hardware identifiers and machine SIDs before performing a clean shutdown:

```cmd
C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown
```

- Finalized hardware cleanup and template conversion in the Proxmox Web UI:
  - Set `ide2` to **Do not use any media** and removed the secondary `ide0` optical drive.
  - Updated `Options > Boot Order` to boot directly from `scsi0` at Position 1.
  - Converted `VM 200` to a read-only Proxmox template (`Convert to template`), locking the base disk for space-saving Linked Clones.

---

## 💡 Insights and Breakthroughs

- **Windows 11 24H2 Automatic BitLocker vs. Sysprep (`0x80310039`):**  
  Windows 11 24H2 (the base build for LTSC 2024) automatically enables BitLocker device encryption during OOBE whenever a virtual TPM 2.0 is present. Attempting to run Sysprep while encryption is active fails validation (`ValidateBitLockerState`, error `0x80310039` in `C:\Windows\System32\Sysprep\Panther\setupact.log`). Running `manage-bde -off C:` and confirming `0.0%` encrypted resolved the block cleanly.

- **Driver Isolation (`amd64\w11` vs. `amd64\2k22`):**  
  Confirmed that `virtio-win.iso` separates signed driver packages by OS release; loading `amd64\w11` ensures native Windows 11 driver compatibility rather than reusing the Windows Server 2022 (`2k22`) package.

- **Standard LTSC vs. LTSC `N` Edition:**  
  Selected standard **Windows 11 Enterprise LTSC Evaluation** over the `N` variant to retain built-in media codecs and frameworks, avoiding potential compatibility quirks with RDP audio/video redirection and administrative utilities.

- **Pre-Domain Generalization:**  
  Kept the golden image strictly in a Workgroup state prior to Sysprep so Linked Clones generate unique SIDs upon first boot and join `ImperialNavy.local` without Active Directory trust or duplicate-SID conflicts.

---

## 🛡️ Template Details

- **Template created after Sysprep generalization and graceful shutdown:**
  - **Name / ID:** `Win11-LTSC-Template` (`VM 200`)
  - **Disk Footprint:** `40 GiB` thin-provisioned base image (`Discard` + `SSD emulation` active)
  - **Purpose:** Read-only golden image for rapid, low-storage Linked Clone workstation deployments
  - **Tool:** Proxmox Web UI > `200 (Win11-LTSC-Template)` > Convert to template

---

## 📌 Next Steps

- **Deploy two Linked Clones from `Win11-LTSC-Template` (`VM 200`): `Sovereign` (Admin Terminal) and `Executrix` (Client Workstation)**
- **Point primary DNS on both clones to `Eclipse` (`192.168.0.50`) and join both VMs to `ImperialNavy.local`**
- **Install RSAT Active Directory tools and configure PowerShell ISE on `Sovereign` for centralized domain administration**
- **Build PowerShell automation scripts for OU/user provisioning and Windows Evaluation license expiration monitoring/rearms**

---

*End of Report*
