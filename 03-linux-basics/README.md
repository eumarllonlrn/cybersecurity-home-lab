# 03 · Linux basics

## Navigation and files

| Command | What it does |
| :-- | :-- |
| `whoami` | Shows the logged-in user |
| `pwd` | Prints the current directory (*print working directory*) |
| `ls` / `ls -la` | Lists files; `-l` = long format, `-a` = include hidden files |
| `cd <dir>` / `cd ..` / `cd ~` | Enters a directory / goes up one level / goes to the home directory |
| `mkdir <dir>` | Creates a directory |
| `touch <file>` | Creates an empty file |
| `echo "text" > <file>` | Writes text to a file, **overwriting** it |
| `echo "text" >> <file>` | **Appends** text to the end of a file |
| `cat <file>` | Prints a file's contents |

Practice session:

```bash
mkdir lab && cd lab
touch notas.txt
echo "Estudando Linux" > notas.txt
cat notas.txt
ls -la
```

## Reading file permissions

```
-rw-rw-r--  1 marllon-lorran marllon-lorran  16 Dec  8 20:04 notas.txt
```

| Part | Meaning |
| :-- | :-- |
| `-` | Type: `-` = file, `d` = directory |
| `rw-` | **Owner**: read, write |
| `rw-` | **Group**: read, write |
| `r--` | **Others**: read only |
| `marllon-lorran marllon-lorran` | Owner and group |
| `16` | Size in bytes |

`r` = read (4) · `w` = write (2) · `x` = execute, or enter a directory (1)

## Changing permissions with `chmod`

| Command | Result | Typical use |
| :-- | :-- | :-- |
| `chmod 600 notas.txt` | `-rw-------` | Private files: keys, evidence, notes |
| `chmod 775 lab` | `drwxrwxr-x` | Shared directory: others can read and enter, but not modify |

Example: `600` = owner `6` (4 + 2 = read + write) · group `0` · others `0`

## Security takeaways

- Files that start with `.` are **hidden** (`.bashrc`, `.ssh`). `ls -a` reveals them.
- `~/.ssh` is `drwx------` (700): only the owner can access it, because it stores private keys.
- `~/.bash_history` is `-rw-------` (600): the command history is private.
- **Others** are the other user accounts on the same machine. If an attacker gains access through a different account, files with open permissions can be read, or even changed.
- **Principle of least privilege:** give only the minimum permissions needed. Looking for files with weak permissions is a common step for attackers, so defenders must know how to read and fix them.

## Fedora lab: users, groups, and file permissions

After migrating my lab to Fedora, I practiced identifying my user and
groups and changing permissions on a test file.

### Identifying my user and groups

```bash
whoami
id
```

`whoami` returned `eumarllonlrn`. The `id` output showed that both my user
ID and primary group ID were `1000`. It also showed `wheel` as a
supplementary group.

### Testing file permissions

```bash
mkdir -p ~/lab-linux
cd ~/lab-linux
touch permissoes-teste.txt

ls -l permissoes-teste.txt

chmod 600 permissoes-teste.txt
ls -l permissoes-teste.txt

chmod 700 permissoes-teste.txt
ls -l permissoes-teste.txt
```

| Step | Mode | Permission bits | Owner | Group | Others |
| --- | --- | --- | --- | --- | --- |
| Initial state | `644` | `-rw-r--r--` | Read, write | Read | Read |
| After `chmod 600` | `600` | `-rw-------` | Read, write | None | None |
| After `chmod 700` | `700` | `-rwx------` | Read, write, execute | None | None |

### What I learned

- Each digit applies to a different role: owner, group, and others.
- Read is `4`, write is `2`, and execute is `1`. That makes `6` read
  plus write, and `7` read plus write plus execute.
- Changing from `644` to `600` removed read access for the group and
  others while preserving the owner's read and write permissions.
- Changing from `600` to `700` added execute permission for the owner
  only. The file was still empty.
- I used `ls -l` to verify each change.
