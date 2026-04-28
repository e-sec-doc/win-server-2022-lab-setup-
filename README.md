# Windows Server 2022 Lab Setup (VirtualBox)

## 1) Goal
Build two Windows Server 2022 VMs:
- (A) Desktop Experience (GUI)
- (B) Server Core

## 2) Host + virtualization
- Host OS: Windows 11 Home
- CPU: Intel Core i7-14700HX
- RAM: 32 GB
- Hypervisor: Oracle VirtualBox 7.1.8

## 3) ISOs
- Windows Server 2022 Standard Evaluation (ISO): https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022

## 4) VM inventory (planned)
### VM 1: WS2022-GUI-01 (Desktop Experience)
- RAM: 6 GB
- vCPU: 2
- Disk: 80 GB (VDI, Dynamically allocated)
- Firmware: EFI (UEFI) enabled
- Display: 128 MB video memory
- Storage: SATA controller (attach ISO as Optical)
- Network: NAT

### VM 2: WS2022-CORE-01 (Server Core)
- RAM: 4 GB
- vCPU: 2
- Disk: 60 GB (VDI, Dynamically allocated)
- Firmware: EFI (UEFI) enabled
- Storage: SATA controller (attach ISO as Optical)
- Network: NAT

## 5) Build checklist
- [ ] Create `WS2022-GUI-01`
- [ ] Create `WS2022-CORE-01`
- [ ] Attach Windows Server 2022 ISO (Settings → Storage → Optical Drive)
- [ ] Confirm boot order (Optical first) (Settings → System → Boot Order)
- [ ] Install Desktop Experience on `WS2022-GUI-01`
- [ ] Install Server Core on `WS2022-CORE-01`
- [ ] Set the built-in `Administrator` password on first boot
- [ ] Take snapshots:
  - [ ] `clean-install-gui`
  - [ ] `clean-install-core`

## 6) Notes / gotchas (VirtualBox)
- If 64-bit options are missing, enable Intel VT-x in BIOS/UEFI.
- Networking: NAT is simplest for internet; use Bridged only if you need the VM reachable on your LAN.
- If performance is slow, consider increasing the GUI VM to 8 GB RAM and/or 4 vCPU.

- ## 7) Optional: Hyper-V parity (for Microsoft IAM environments)
This same lab can be reproduced in Hyper-V.
- VM type: Generation 2
- Memory/vCPU/disk: same targets as above
- Network: Default Switch (or an External vSwitch if needed)
- Attach ISO + set boot order, then install GUI vs Core as above
