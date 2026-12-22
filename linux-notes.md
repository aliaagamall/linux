# Linux Notes

These notes are based on this video: <https://youtu.be/gojeTqXdBH0>

## Contents

1. [Introduction](#1-introduction)
2. [Architecture and boot](#2-architecture-and-boot)
3. [Basic commands](#3-basic-commands)
4. [Files and the filesystem](#4-files-and-the-filesystem)
5. [Text editors](#5-text-editors)
6. [Shell features](#6-shell-features)
7. [Redirection, pipes and filters](#7-redirection-pipes-and-filters)
8. [Users and groups](#8-users-and-groups)
9. [Permissions and ownership](#9-permissions-and-ownership)
10. [Processes and services](#10-processes-and-services)
11. [Disks and memory](#11-disks-and-memory)
12. [Networking and SSH](#12-networking-and-ssh)
13. [Package management](#13-package-management)
14. [Archiving and compression](#14-archiving-and-compression)
15. [Bash scripting](#15-bash-scripting)
16. [Scheduling and logs](#16-scheduling-and-logs)
17. [Quick troubleshooting](#17-quick-troubleshooting)

---

## 1. Introduction

**Linux** is a free, open-source operating system kernel created by Linus Torvalds in 1991. It runs servers, Android phones, supercomputers and many home devices.

```mermaid
flowchart LR
    A["Multics<br>1960s"] --> B["Unix<br>1969"]
    B --> C["GNU project<br>1983"]
    B --> D["MINIX<br>1987"]
    C --> E["Linux<br>1991"]
    D -. inspired .-> E
```

**Distribution = kernel + tools + package manager + default settings.**

| Family | Examples | Packages |
|---|---|---|
| Debian | Debian, Ubuntu, Mint | `.deb` with `apt` |
| Red Hat | RHEL, Fedora, Rocky | `.rpm` with `dnf` |
| SUSE | openSUSE, SLES | `.rpm` with `zypper` |
| Arch | Arch, Manjaro | `pacman` |

### Unix philosophy

- Each program does one thing well.
- Programs work together by passing plain text.
- Configuration is stored in text files.
- Automate with scripts and reuse existing tools.

## 2. Architecture and boot

```mermaid
flowchart TD
    U[User] --> T[Terminal]
    T --> S["Shell (bash, zsh)"]
    S --> K[Kernel]
    A[Applications] --> K
    K --> H["Hardware: CPU, RAM, disk, network"]
```

```mermaid
flowchart LR
    F["UEFI / BIOS"] --> G["Bootloader (GRUB)"]
    G --> K[Kernel]
    K --> S["systemd (PID 1)"]
    S --> V[Services]
    S --> L[Login prompt]
```

```console
aliaa@server:~$ uname -sr
Linux 6.8.0-45-generic
aliaa@server:~$ cat /etc/os-release | head -n 2
PRETTY_NAME="Ubuntu 24.04 LTS"
NAME="Ubuntu"
```

## 3. Basic commands

The prompt `aliaa@server:~$` means user, host, current directory (`~` is home) and normal user (`#` means root). Linux is **case-sensitive**.

```console
aliaa@server:~$ whoami
aliaa
aliaa@server:~$ pwd
/home/aliaa
aliaa@server:~$ mkdir -p project/docs
aliaa@server:~$ cd project
aliaa@server:~/project$ touch notes.txt .secret
aliaa@server:~/project$ ls
docs  notes.txt
aliaa@server:~/project$ ls -A
.secret  docs  notes.txt
aliaa@server:~/project$ echo "Hello Linux" > notes.txt
aliaa@server:~/project$ cat notes.txt
Hello Linux
aliaa@server:~/project$ cp notes.txt docs/
aliaa@server:~/project$ mv notes.txt readme.txt
aliaa@server:~/project$ ls . docs
.:
docs  readme.txt

docs:
notes.txt
aliaa@server:~/project$ rm -r docs
aliaa@server:~/project$ ls
readme.txt
```

> `rm` has no recycle bin. Check the path before using `rm -r`.

### Getting help

```console
aliaa@server:~$ type cd
cd is a shell builtin
aliaa@server:~$ which ls
/usr/bin/ls
```

Use `man ls` or `ls --help` for details (`q` quits `man`). `history` lists earlier commands, `Ctrl+R` searches them, `Tab` completes names and `Ctrl+L` clears the screen.

## 4. Files and the filesystem

Everything starts at one root directory, `/`.

```mermaid
flowchart TD
    R["/"] --> etc["/etc<br>configuration"]
    R --> home["/home<br>user files"]
    R --> usr["/usr<br>programs, libraries"]
    R --> var["/var<br>logs, changing data"]
    R --> tmp["/tmp<br>temporary"]
    R --> dev["/dev<br>devices"]
    R --> proc["/proc<br>live system info"]
    home --> a["/home/aliaa"]
    home --> s["/home/sami"]
```

Also: `/root` (root’s home), `/boot` (kernel), `/bin` and `/sbin` (essential programs), `/opt` (add-on software), `/mnt` and `/media` (mounts), `/srv` (served data).

### File types and details

```console
aliaa@server:~$ echo "Hello" > a.txt
aliaa@server:~$ file a.txt
a.txt: ASCII text
aliaa@server:~$ ls -l a.txt
-rw-rw-r-- 1 aliaa aliaa 6 Dec 22 10:00 a.txt
```

The extension doesn’t decide a file’s type. The first character of `ls -l` shows it: `-` file, `d` directory, `l` link.

### Inodes and links

A file name points to an **inode**, which holds the metadata and points to the data.

```mermaid
flowchart LR
    N1[a.txt] --> I["inode"]
    N2[hard.txt] --> I
    I --> D[data]
    N3[soft.txt] -. path .-> N1
```

```console
aliaa@server:~$ ln a.txt hard.txt
aliaa@server:~$ ln -s a.txt soft.txt
aliaa@server:~$ ls -i a.txt hard.txt soft.txt
1201 a.txt  1201 hard.txt  1202 soft.txt
aliaa@server:~$ rm a.txt
aliaa@server:~$ cat hard.txt
Hello
aliaa@server:~$ cat soft.txt
cat: soft.txt: No such file or directory
```

### Finding files

```console
aliaa@server:~$ mkdir logs && touch logs/app.log logs/db.log logs/readme.md
aliaa@server:~$ find logs -type f -name "*.log" | sort
logs/app.log
logs/db.log
```

`find` can also filter by size (`-size +10M`), age (`-mtime -1`) and owner (`-user sami`). `locate` is faster because it searches an index.

## 5. Text editors

**nano** is the easiest: `Ctrl+O` save, `Ctrl+X` exit, `Ctrl+W` search, `Ctrl+K` cut line, `Ctrl+U` paste.

**vim** has modes:

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Insert: i or o
    Insert --> Normal: Esc
    Normal --> CommandLine: colon
    CommandLine --> Normal: Enter or Esc
```

| Key | Action |
|---|---|
| `h j k l` | Left, down, up, right |
| `dd`, `yy`, `p` | Delete line, copy line, paste |
| `u` | Undo |
| `/word` | Search |
| `:wq`, `:q!` | Save and quit, quit without saving |

## 6. Shell features

### Wildcards and expansion

```console
aliaa@server:~/demo$ touch file{1..3} file10
aliaa@server:~/demo$ ls file?
file1  file2  file3
aliaa@server:~/demo$ ls file*
file1  file10  file2  file3
aliaa@server:~/demo$ ls file[1-2]
file1  file2
aliaa@server:~/demo$ echo $((7 / 2))
3
aliaa@server:~/demo$ echo "scale=2; 7/2" | bc
3.50
```

### Variables and quoting

```console
aliaa@server:~$ name=sami
aliaa@server:~$ echo "Hi $name"
Hi sami
aliaa@server:~$ echo 'Hi $name'
Hi $name
aliaa@server:~$ echo "${city:-unknown}"
unknown
aliaa@server:~$ bash -c 'echo "[$name]"'
[]
aliaa@server:~$ export name
aliaa@server:~$ bash -c 'echo "[$name]"'
[sami]
```

- `$(command)` captures output, for example `today=$(date +%F)`.
- `PATH` lists the directories searched for commands.
- To keep a setting, add it to `~/.bashrc`, then run `source ~/.bashrc`.
- `alias ll='ls -alF'` creates a shortcut.

### Exit codes

`0` means success. Anything else means failure.

```console
aliaa@server:~$ true; echo $?
0
aliaa@server:~$ false; echo $?
1
aliaa@server:~$ nocommand; echo $?
nocommand: command not found
127
aliaa@server:~$ true && echo yes || echo no
yes
```

## 7. Redirection, pipes and filters

```mermaid
flowchart LR
    IN["stdin (0)"] --> C[command]
    C --> OUT["stdout (1)"]
    C --> ERR["stderr (2)"]
```

| Syntax | Meaning |
|---|---|
| `>`, `>>` | Write output to a file, append to it |
| `2>` | Redirect errors |
| `> all.txt 2>&1` | Output and errors together |
| `<` | Read input from a file |
| `a \| b` | Send the output of `a` to `b` |
| `tee file` | Show output and save it |

### Filters

```console
aliaa@server:~$ printf "sami,dev,30\naliaa,ops,28\nsami,dev,30\n" > team.csv
aliaa@server:~$ cat team.csv
sami,dev,30
aliaa,ops,28
sami,dev,30
aliaa@server:~$ grep -n ops team.csv
2:aliaa,ops,28
aliaa@server:~$ grep -c sami team.csv
2
aliaa@server:~$ cut -d, -f1 team.csv | sort | uniq -c
      1 aliaa
      2 sami
aliaa@server:~$ head -n 1 team.csv | tr 'a-z' 'A-Z'
SAMI,DEV,30
aliaa@server:~$ wc -l team.csv
3 team.csv
aliaa@server:~$ sed 's/dev/developer/' team.csv | head -n 1
sami,developer,30
aliaa@server:~$ awk -F, '{sum += $3} END {print sum}' team.csv
88
```

`grep` options: `-i` ignore case, `-v` invert, `-r` search directories. Use `less` to scroll long output and `tail -f` to follow a log.

## 8. Users and groups

| Account | UID |
|---|---|
| root | 0 |
| System and service users | usually 1–999 |
| Normal users | usually 1000 and up |

```console
aliaa@server:~$ id
uid=1000(aliaa) gid=1000(aliaa) groups=1000(aliaa),27(sudo)
aliaa@server:~$ sudo useradd -m -s /bin/bash sami
aliaa@server:~$ sudo passwd sami
New password:
Retype new password:
passwd: password updated successfully
aliaa@server:~$ grep '^sami:' /etc/passwd
sami:x:1001:1001::/home/sami:/bin/bash
aliaa@server:~$ sudo groupadd devs
aliaa@server:~$ sudo usermod -aG devs sami
aliaa@server:~$ id sami
uid=1001(sami) gid=1001(sami) groups=1001(sami),1002(devs)
```

| File | Holds |
|---|---|
| `/etc/passwd` | `name:x:UID:GID:comment:home:shell` |
| `/etc/shadow` | Password hashes and expiry rules |
| `/etc/group` | Groups and their members |
| `/etc/sudoers` | sudo rules (edit with `sudo visudo`) |

- `sudo command` runs one command as root. `su - sami` switches user.
- Keep `-a` with `usermod -aG`, or the other secondary groups are removed.
- Log in again for new group membership to apply.
- `sudo userdel -r sami` deletes a user and their home directory.

## 9. Permissions and ownership

```mermaid
flowchart LR
    P["-rwxr-x---"] --> T["- : type"]
    P --> U["rwx : user = 7"]
    P --> G["r-x : group = 5"]
    P --> O["--- : others = 0"]
```

| Permission | Value | File | Directory |
|---|---|---|---|
| r | 4 | Read | List names |
| w | 2 | Modify | Create, delete, rename (with x) |
| x | 1 | Run | Enter and access contents |

```console
aliaa@server:~$ touch run.sh
aliaa@server:~$ chmod 640 run.sh
aliaa@server:~$ ls -l run.sh
-rw-r----- 1 aliaa aliaa 0 Dec 22 10:00 run.sh
aliaa@server:~$ chmod u+x run.sh
aliaa@server:~$ ls -l run.sh
-rwxr----- 1 aliaa aliaa 0 Dec 22 10:00 run.sh
aliaa@server:~$ sudo chown sami:devs run.sh
aliaa@server:~$ ls -l run.sh
-rwxr----- 1 sami devs 0 Dec 22 10:00 run.sh
```

- `umask` sets which permissions new files don’t get.
- ACLs give access to one extra user: `setfacl -m u:sami:r file`, view with `getfacl file`.

## 10. Processes and services

A process is a running program with an ID (**PID**).

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Sleeping: waits
    Sleeping --> Running: wakes
    Running --> Stopped: Ctrl+Z
    Stopped --> Running: fg or bg
    Running --> Zombie: exits
    Zombie --> [*]: parent collects status
```

```console
aliaa@server:~$ sleep 300 &
[1] 4321
aliaa@server:~$ jobs
[1]+  Running                 sleep 300 &
aliaa@server:~$ ps -o pid,stat,cmd -p 4321
    PID STAT CMD
   4321 S    sleep 300
aliaa@server:~$ kill 4321
aliaa@server:~$ jobs
[1]+  Terminated              sleep 300
```

| Command | Use |
|---|---|
| `ps -ef`, `pstree` | All processes, process tree |
| `top`, `htop` | Live monitor |
| `kill PID` | Polite stop (SIGTERM, 15) |
| `kill -9 PID` | Force stop (SIGKILL), last resort |
| `pkill name` | Stop by name |

### Services (systemd)

```console
aliaa@server:~$ sudo systemctl enable --now ssh
aliaa@server:~$ systemctl is-active ssh
active
```

Other actions: `status`, `start`, `stop`, `restart`, `disable`.

## 11. Disks and memory

```console
aliaa@server:~$ df -h /
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        50G   18G   30G  38% /
aliaa@server:~$ du -sh /var/log
120M	/var/log
aliaa@server:~$ free -h
               total        used        free      shared  buff/cache   available
Mem:           7.7Gi       2.1Gi       3.4Gi       0.1Gi       2.2Gi       5.3Gi
Swap:          2.0Gi          0B       2.0Gi
```

```mermaid
flowchart LR
    D["Disk /dev/sdb"] --> P["Partition /dev/sdb1"]
    P --> F["Filesystem (ext4)"]
    F --> M["Mounted at /mnt/data"]
```

`lsblk` lists disks. `sudo mount /dev/sdb1 /mnt/data` mounts and `sudo umount /mnt/data` unmounts. Add the entry to `/etc/fstab` to mount at boot.

## 12. Networking and SSH

```console
aliaa@server:~$ ip -brief address
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             192.168.1.10/24
aliaa@server:~$ ping -c 1 192.168.1.20
64 bytes from 192.168.1.20: icmp_seq=1 ttl=64 time=0.42 ms
```

`ss -tulpn` shows listening ports, `ip route` shows the gateway and `curl -I URL` fetches response headers.

### SSH

SSH gives an encrypted remote shell on port 22.

```mermaid
sequenceDiagram
    participant C as Client (aliaa)
    participant S as Server
    C->>S: Connect
    S->>C: Host key (verify on first use)
    C->>S: Offer public key
    S->>C: Challenge
    C->>S: Signature made with private key
    S->>C: Verified, open shell
```

```console
aliaa@laptop:~$ ssh-keygen -t ed25519
aliaa@laptop:~$ ssh-copy-id aliaa@192.168.1.10
aliaa@laptop:~$ ssh aliaa@192.168.1.10 hostname
server
```

A shortcut in `~/.ssh/config` lets you type `ssh lab`:

```
Host lab
    HostName 192.168.1.10
    User aliaa
```

- The public key is stored on the server in `~/.ssh/authorized_keys`.
- Never share the private key, and protect it with a passphrase.
- Copy files with `scp file lab:/tmp/` or sync with `rsync -av dir/ lab:backup/`.

## 13. Package management

| Task | Debian/Ubuntu | Fedora/RHEL |
|---|---|---|
| Refresh lists | `sudo apt update` | automatic (`dnf makecache`) |
| Upgrade | `sudo apt upgrade` | `sudo dnf upgrade` |
| Search | `apt search tree` | `dnf search tree` |
| Install | `sudo apt install tree` | `sudo dnf install tree` |
| Remove | `sudo apt remove tree` | `sudo dnf remove tree` |
| Who owns a file | `dpkg -S /usr/bin/ls` | `rpm -qf /usr/bin/ls` |

Package managers download software and its dependencies from repositories. Snap, Flatpak and AppImage work across distributions.

## 14. Archiving and compression

```console
aliaa@server:~$ mkdir data && echo hi > data/a.txt
aliaa@server:~$ tar -czf data.tar.gz data
aliaa@server:~$ tar -tzf data.tar.gz
data/
data/a.txt
aliaa@server:~$ mkdir restore && tar -xzf data.tar.gz -C restore
aliaa@server:~$ cat restore/data/a.txt
hi
```

`c` create, `t` list, `x` extract, `z` gzip, `j` bzip2, `J` xz, `f` file name.

## 15. Bash scripting

A script is a text file of commands.

```bash
#!/usr/bin/env bash
# hello.sh
name=${1:-Linux}
echo "Hello, $name"
```

```console
aliaa@server:~$ chmod +x hello.sh
aliaa@server:~$ ./hello.sh
Hello, Linux
aliaa@server:~$ ./hello.sh Sami
Hello, Sami
```

| Variable | Meaning |
|---|---|
| `$0`, `$1` | Script name, first argument |
| `$#`, `"$@"` | Number of arguments, all arguments |
| `$?` | Last exit code |

### Conditions, loops and functions

```bash
#!/usr/bin/env bash
# check.sh
is_even() { (( $1 % 2 == 0 )); }

for n in 1 2 abc; do
    if [[ ! $n =~ ^[0-9]+$ ]]; then
        echo "$n: not a number"
    elif is_even "$n"; then
        echo "$n: even"
    else
        echo "$n: odd"
    fi
done
```

```console
aliaa@server:~$ bash check.sh
1: odd
2: even
abc: not a number
```

```bash
users=(aliaa sami)
i=0
while (( i < ${#users[@]} )); do
    echo "User: ${users[i]}"
    (( i += 1 ))
done
```

```
User: aliaa
User: sami
```

- Numbers: `-eq -ne -lt -le -gt -ge`.
- Files: `-e` exists, `-f` file, `-d` directory, `-r -w -x` access.
- Strings: `-z` empty, `-n` not empty.
- Input: `read -p "Name: " name`, and `read -s` for passwords.
- Text: `${#v}` length, `${v,,}` lowercase, `${v^^}` uppercase.

### Example: backup script

```mermaid
flowchart TD
    A[Start] --> B{Source is a directory?}
    B -- No --> C[Print error and exit 1]
    B -- Yes --> D[Create archive]
    D --> E[Print file name]
```

```bash
#!/usr/bin/env bash
# backup.sh
set -euo pipefail

src=${1:?Usage: backup.sh DIRECTORY}
if [[ ! -d $src ]]; then
    echo "Error: $src is not a directory" >&2
    exit 1
fi

out="backup-$(date +%F).tar.gz"
tar -czf "$out" "$src"
echo "Created $out"
```

```console
aliaa@server:~$ bash backup.sh data
Created backup-2026-12-22.tar.gz
aliaa@server:~$ bash backup.sh nothing
Error: nothing is not a directory
```

`set -euo pipefail` stops on most errors and on unset variables. Debug any script with `bash -x script.sh`.

## 16. Scheduling and logs

Edit your schedule with `crontab -e`:

```
# minute hour day month weekday  command
  0      2    *   *     *        /home/aliaa/backup.sh /home/aliaa/data
```

This runs daily at 02:00. The script must be executable. Cron starts in your home directory with a small `PATH`, so use full paths.

```bash
journalctl -u ssh --since today   # logs of one service
journalctl -p err -b              # errors since boot
tail -f /var/log/syslog           # follow a log (Ubuntu/Debian, if present)
```

## 17. Quick troubleshooting

| Problem | Check |
|---|---|
| `command not found` | Spelling, `echo $PATH`, is it installed? |
| `Permission denied` | `ls -l`, `id`, then `sudo` only if needed |
| Disk full | `df -h`, then `du -sh * \| sort -h` |
| Slow machine | `top`, `free -h`, `uptime` |
| Service failed | `systemctl status NAME`, `journalctl -u NAME` |
| Can’t connect | `ip a`, `ping`, `ss -tulpn`, firewall |
