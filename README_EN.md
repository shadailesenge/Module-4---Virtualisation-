# Module 4 — Heterogeneous Virtualization Lab

French documentation is the primary version: see [`README.md`](README.md).

This project documents a training lab involving VMware ESXi, Hyper-V, VMware Workstation, Oracle VirtualBox, nested Proxmox VE, iSCSI storage and learner access. It preserves two distinct source views:

1. The LinkedIn post and supplied infographic describe a demonstration with a dedicated ESXi server, central iSCSI storage, a 4G/Wi-Fi network, and a host running Hyper-V, Workstation and VirtualBox with nested Proxmox.
2. The technical report describes a separate reference routing plan using `10.10.10.0/24`, `10.10.20.0/24`, `10.10.30.0/24` and Windows Server 2025 `HOTE-LAB`.

The sources do not establish that these are the same deployed topology. The LinkedIn post reports successful concurrent access and SMB; this repository contains no raw execution evidence to independently verify those claims. No screenshots or test results have been fabricated.

The repository includes architecture notes, operations and security guidance, a validation plan, configuration templates, and read-only inventory collectors. Exact versions, asset inventory and test outcomes remain to be confirmed on the actual lab. No reuse license is granted by default.
