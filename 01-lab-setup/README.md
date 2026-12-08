# 01 · Lab setup

Goal: build an isolated Ubuntu virtual machine where I can practice Linux and security exercises without any risk to my main system.

## 1. Requirements

- **VirtualBox** for Windows ([virtualbox.org](https://www.virtualbox.org/))
- **Ubuntu Desktop 24.04 LTS** ISO image ([releases.ubuntu.com/noble](https://releases.ubuntu.com/noble/))
- Hardware virtualization enabled on the host (Task Manager → Performance → CPU → *Virtualization: Enabled*)

> I chose the **LTS** (Long-Term Support) release because it is the most stable and the best supported by VirtualBox. My first attempt with a newer release failed. See [02-troubleshooting](../02-troubleshooting/).

## 2. Creating the virtual machine

| Setting | Value | Why |
| :-- | :-- | :-- |
| Base memory | 4096 MB | Enough for Ubuntu Desktop while leaving most of the host's 16 GB free |
| CPUs | 2 | A good balance between VM performance and host performance |
| Disk | 35 GB, dynamically allocated | Room for updates and tools; the file only grows as it is used |
| Network | NAT | Internet access for the VM without exposing it to the local network |

## 3. Post-install steps

```bash
# Update the package lists and upgrade the system
sudo apt update && sudo apt upgrade -y

# Tools required to build VirtualBox Guest Additions
sudo apt install bzip2 tar -y
sudo apt install build-essential dkms linux-headers-$(uname -r) -y
```

Then, from the VirtualBox menu:

1. **Devices → Insert Guest Additions CD image** → *Run Software* → reboot
2. **Devices → Shared Clipboard → Bidirectional** (copy and paste between host and VM)
3. **Machine → Take Snapshot** → a snapshot of the clean, updated install

## 4. Why snapshots matter

A snapshot saves the full state of the VM. If an exercise breaks the system, I can restore the clean state in seconds instead of reinstalling. This is standard practice in security labs, where tools and tests can damage the system on purpose.
