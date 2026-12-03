
# Lab Environment Setup

## 1. Virtualization Environment

The lab is hosted on a Proxmox Virtual Environment (PVE) server running on a Dell OptiPlex 7070 SFF.

### Host Specifications

| Component | Specification |
|---|---|
| CPU | Intel Core i5-9500 |
| Memory | 16 GB RAM |
| Storage | 512 GB SSD |
| Hypervisor | Proxmox VE |
| Network Emulator | Cisco Modeling Labs (CML) |

## 2. Cisco Modeling Labs Installation

Cisco Modeling Labs was selected to emulate enterprise networking infrastructure in a virtual environment.

### Installation Process

1. Obtain the Cisco Modeling Labs OVA and reference platform ISO.
2. Transfer the installation files to the Proxmox server.
3. Import the OVA into Proxmox.
4. Attach the imported virtual hard disk to the VM.
5. Mount the reference platform ISO to the virtual CD/DVD drive.
6. Configure the virtual machine hardware and boot settings.

## 3. Virtual Machine Configuration

| Setting | Configuration |
|---|---|
| VM ID | 903 |
| BIOS | UEFI |
| SCSI Controller | VMware PVSCSI |
| Virtual Disk | 32 GB QCOW2 |
| Disk Interface | SCSI (scsi0) |
| Network Adapter | VMware VMXNET3 |
| Network Bridge | vmbr0 |
| Reference Platform | refplat-20260409-free.iso |

### Boot Order

1. SCSI hard disk (scsi0)
2. CD/DVD drive (disabled for boot)
3. Network adapter (disabled for boot)

## 4. Installation Troubleshooting

### Issue 1: VM Stuck During Boot

After importing the CML OVA, the virtual machine became stuck at:

```
Booting from Hard Disk...
```

The VM successfully initialized its BIOS but failed to visibly load the operating system.

### Issue 2: UEFI Boot Failure

The BIOS was changed from SeaBIOS to OVMF (UEFI) to investigate potential firmware compatibility issues.

However, the VM returned the following error:

```
BdsDxe: No bootable option or device was found.
```

The boot order and attached virtual disk were subsequently inspected.

### Resolution

The following configuration changes were made:

- Changed the SCSI controller from LSI 53C895A to VMware PVSCSI.
- Left BIOS as UEFI.
- Configured the imported SCSI hard disk as the primary boot device.
- Disabled CD/DVD and network boot.
- Chaged the CPU type from QEMU to host

Following these changes, the virtual machine successfully booted.

### Suspected Root Cause

The Cisco CML OVA was originally designed for a VMware virtualization environment.

A compatibility issue involving the virtual storage controller was suspected. After futher investigation, I made a change involving the CPU type as stated above, and the issue was resolved.

## 5. Planned Network Topology

The virtual lab will simulate a hierarchical enterprise network (with only 5 devices due to limits) consisting of:

- One core switches
- Two access switches
- One firewall
- One endpoint devices

## 6. Lab Objectives

The environment will be used to implement and validate enterprise networking technologies, including:

- VLANs and 802.1Q trunking
- Spanning Tree Protocol (STP)
- EtherChannel
- Inter-VLAN routing
- First Hop Redundancy Protocols (FHRP)
- OSPF
- Access Control Lists (ACLs)
- DHCP
- Network segmentation
- Firewall policies
- Network redundancy and failover
- Network troubleshooting

## 7. Lessons Learned

- Verify virtual hardware compatibility when migrating appliances between hypervisors.
- Confirm boot order and disk attachment before modifying firmware settings.
- Understand the distinction between operating system disks and reference platform images.
- Change one variable at a time when troubleshooting to isolate the root cause.
- Document configuration changes and troubleshooting outcomes for future reference.
