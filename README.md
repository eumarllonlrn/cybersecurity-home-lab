# 🛡️ Cybersecurity Home Lab

Hands-on lab where I practice **Linux** and **Blue Team (SOC)** fundamentals in an isolated virtual machine. This repository documents how I built the lab, the problems I solved along the way, and the exercises I complete as I follow my cybersecurity learning path.

## 🖥️ Lab environment

| Component | Details |
| :-- | :-- |
| Host | Windows 11 · Lenovo IdeaPad Slim 3 (Ryzen 7 7735HS, 16 GB RAM) |
| Hypervisor | Oracle VirtualBox 7.2 |
| Guest OS | Ubuntu Desktop 24.04 LTS |
| VM resources | 4 GB RAM · 2 vCPUs · 35 GB dynamically allocated disk |
| Network | NAT |
| Recovery | Snapshot of the clean, updated install |

## 📂 Contents

| # | Section | What it covers |
| :-- | :-- | :-- |
| 01 | [Lab setup](01-lab-setup/) | Creating the VM, installing Ubuntu, updates, Guest Additions, and snapshots |
| 02 | [Troubleshooting](02-troubleshooting/) | Real problems I hit during the setup and how I fixed them |
| 03 | [Linux basics](03-linux-basics/) | Navigation, files, and file permissions (`chmod`, least privilege) |
| 04 | [Log investigation](04-log-investigation/) | Reading `auth.log` and investigating a simulated brute-force attempt |

## 🧠 Skills practiced

- Virtualization with VirtualBox (VM resources, snapshots, Guest Additions)
- Linux command line: `pwd`, `ls`, `cd`, `mkdir`, `touch`, `echo`, `cat`, `grep`, `tail`, `wc`
- File permissions, symbolic (`rwx`) and numeric (`600`, `775`) notation, and the principle of least privilege
- Log analysis with `grep`, `tail`, and pipes (`|`)
- A basic investigation workflow: organize the case, collect evidence, count events, protect evidence
- Troubleshooting Windows virtualization conflicts and missing Linux packages

## 🗺️ Roadmap

- [x] **Home lab v1:** Ubuntu VM, Linux basics, and a first log investigation
- [ ] Users, groups, and `sudo` privileges
- [ ] Kali Linux VM
- [ ] **Home lab v2:** pfSense/OPNsense firewall between VMs
- [ ] **SOC lab:** Wazuh SIEM with Sysmon on a Windows VM

## 👤 Author

**Marllon Lorran** · Cybersecurity student · [LinkedIn](https://www.linkedin.com/in/eumarllonlrn/) · [GitHub](https://github.com/eumarllonlrn)
