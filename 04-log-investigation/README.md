# 04 · Log investigation: simulated brute-force attempt

**Goal:** practice a basic SOC workflow by generating failed `sudo` authentications on purpose and investigating them in the system logs.

## Background: `/var/log/auth.log`

On Ubuntu, `auth.log` records authentication events: logins, `sudo` usage, and failed password attempts. It is one of the first places an analyst checks when investigating suspicious access.

```bash
# Last 20 events (the file is protected, so sudo is required)
sudo cat /var/log/auth.log | tail -20

# Only the lines that mention sudo
sudo grep "sudo" /var/log/auth.log
```

- `|` (**pipe**) sends the output of one command to the next one
- `tail -20` shows only the last 20 lines (the most recent events)
- `grep` filters lines that contain a pattern

## Reading a log entry

```
2026-12-08T20:09:03 marllon-lorran-VirtualBox sudo: marllon-lorran : TTY=pts/1 ; PWD=/home/marllon-lorran ; USER=root ; COMMAND=/usr/bin/apt install bzip2 tar -y
```

| Field | Meaning |
| :-- | :-- |
| `2026-12-08T20:09:03` | **When** (timestamp) |
| `marllon-lorran-VirtualBox` | **Where** (hostname) |
| `sudo:` | **Which program** wrote the entry |
| `marllon-lorran` | **Who** ran the command |
| `TTY=pts/1` | **From which terminal** |
| `PWD=...` | Working directory at the time |
| `USER=root` | The command ran **as root** |
| `COMMAND=...` | **What** was executed |

**Observations from my own logs:**

- Every `sudo` command I ran during the setup is recorded, creating a complete **audit trail**.
- Even a typo was logged (`apt install bzip2tar`), followed seconds later by the corrected command. Logs show the real sequence of actions, including mistakes.
- Recurring `CRON ... session opened for user root` entries are **normal** scheduled system tasks, not an attack.
- Part of the analyst's job is separating **normal noise** from **suspicious activity**.

## The exercise

### 1. Simulate the "attack"

```bash
sudo -k      # clear cached sudo credentials
sudo ls      # enter a WRONG password on purpose, 3 times
```

### 2. Organize the case

```bash
cd ~/lab
mkdir investigacao && cd investigacao
pwd          # /home/marllon-lorran/lab/investigacao
```

### 3. Collect the evidence

```bash
sudo grep "authentication failure" /var/log/auth.log > falhas.txt
```

- `>` redirects the output into a file (and **overwrites** it if it already exists)
- `>>` would **append** instead. Using `>` on the wrong file can destroy evidence.

### 4. Count the events

```bash
wc -l falhas.txt    # 4 lines → 4 failure entries
```

### 5. Protect the evidence

```bash
chmod 600 falhas.txt
ls -la              # -rw-------: only the owner can read or modify it
```

## Findings

| Question | Answer |
| :-- | :-- |
| **What** happened? | Failed `sudo` authentication attempts |
| **When?** | 2026-12-08, around 20:24 |
| **Who?** | User `marllon-lorran` (UID 1000) |
| **From where?** | Local terminal; no remote host in the entries |
| **How many** entries? | 4 |

**Conclusion:** a few failures from a known local user (in this case, intentional). In a real environment, **dozens of failures within seconds**, especially from a remote IP address, would indicate a **brute-force attack** and should be escalated.

## Next steps

- Search for other patterns: `grep "Failed password"` (SSH), `grep "Accepted"`
- Automate the counting with a Python script that groups failures by user and IP address
- Forward logs to a SIEM (Wazuh) and create an alert for repeated failures
