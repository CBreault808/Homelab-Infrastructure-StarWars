# After-Action Report: Hardware Upgrade - High Command

**Date:** 2026-12-01  
**Subject:** Successful upgrade of server's memory and storage modules  
**Commander:** CBreault808  
**Ship ID:** High Command (Primary Node)

---

## 📌 Summary

A new 16GB SODIMM DDR4 RAM module was successfully installed in the HighCommand server. This addition, along with the stock 16 GB module, brings the total memory of the server to 32 GB (verified via command line). A 1 TB NVmE M.2 SSD was also successfully installed, replacing the stock 256 GB NVmE. These upgrades are aimed to improve resource availability to support planned Active Directory ecosystem.

---

## Hardware initialization and Troubleshooting

During the boot process, it was found that the aftermarket Samsung 9100 Pro 1 TB NVmE SSD enumerated as 1G instead of 1 TB, verified by `lsblk` command. Initial diagnostics involved re-seating the module to rule out physical pin contact issues then inspecting kernel ring buffer logs using `dmesg | grep -i nvme`. The drive reported `model: SAMSUNG_NVMe_ROM` and `firmware_rev: APRROM07` alongside `missing or invalid SUBNQN field`.


Root cause analysis revealed that the Samsung drive is a high-wattage PCIe Gen 5 x4 SSD. When paired with the 2018-era PCIe Gen 3 Q370 slot on the Optiplex 7060, PCIe link training/power negotiation failed, dropping the SSD controller into a 1GB recovery ROM fallback state. 


Reverted temporarily to the OEM SK hynix BC711 256GB SSD (M.2 2230 PCIe Gen 3) drive (which enumerated cleanly as `/dev/nvme0n1`) to unblock hypervisor deployment, and documented PCIe generation/power envelope compatibility checks as a mandatory pre-purchase step for legacy enterprise micro-desktops.


---

**End of Report**