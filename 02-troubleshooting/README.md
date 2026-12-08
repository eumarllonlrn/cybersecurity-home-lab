# 02 · Troubleshooting

The setup did not work on the first try. These are the real problems I hit and how I solved them.

---

## Problem 1: boot stuck at "Loading essential drivers"

**Symptom:** the first VM (a newer, non-LTS Ubuntu release with VirtualBox *unattended installation*) froze on this line during boot:

```
Begin: Loading essential drivers ...
```

**Clue:** a **green turtle icon** in the VirtualBox status bar. It means VirtualBox is running on top of the Windows hypervisor (Hyper-V) instead of using hardware virtualization directly. This mode is very slow.

**Fix (Windows 11 Home host):**

1. *Turn Windows features on or off* → uncheck **Virtual Machine Platform** and **Windows Hypervisor Platform** (Hyper-V itself is not available on the Home edition)
2. *Windows Security → Device security → Core isolation* → turn off **Memory integrity**
3. Stop the hypervisor from starting at boot (Command Prompt as administrator):
   ```
   bcdedit /set hypervisorlaunchtype off
   ```
4. Restart the host
5. Recreate the VM with **Ubuntu 24.04 LTS**, a release VirtualBox supports well

> ⚠️ Trade-off: turning off Memory integrity reduces one Windows protection. It is a common choice on a personal lab machine, but it is worth knowing what is being disabled.

---

## Problem 2: Guest Additions failed: `bzip2 not found`

**Symptom:**

```
Verifying archive integrity...  100%   MD5 checksums are OK. All good.
Uncompressing VirtualBox 7.2.22 Guest Additions for Linux  100%
bzip2 not found.  Please install: bzip2 tar; and try again.
```

**Fix:**

```bash
sudo apt install bzip2 tar -y
```

---

## Problem 3: Guest Additions failed: missing build tools

**Symptom:** the installer asked for the `gcc`, `make`, and `perl` packages to build its kernel modules.

**Fix:**

```bash
sudo apt install build-essential dkms linux-headers-$(uname -r) -y
```

After installing them, the installer printed `Building the main module` and finished. After a reboot, the shared clipboard and automatic screen resizing worked.

---

## Lessons learned

- Read error messages carefully: they usually say exactly what is missing.
- Windows virtualization features can conflict with VirtualBox; the status bar icon is a quick diagnostic.
- Prefer **LTS** releases for labs: better compatibility and fewer surprises.
- Typos happen (`ls-la` instead of `ls -la`, `bzip2tar` instead of `bzip2 tar`), and the system logs record them too (see [04-log-investigation](../04-log-investigation/)).
