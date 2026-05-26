# Linux 101: Practical Fundamentals for Servers, DevOps, and ML

> Goal: build a strong practical Linux foundation so you can navigate terminals, manage files, use SSH, debug servers, run services, and work comfortably on GPU/ML machines.

This guide is a guided lab plus cheatsheet. Read a section, run the commands, then try the mini exercise. Linux becomes easier when your hands recognize the patterns.

---

## Table of Contents

1. [How to Use This Guide](#1-how-to-use-this-guide)
2. [Linux Mental Model](#2-linux-mental-model)
3. [Terminal Basics](#3-terminal-basics)
4. [Filesystem and Paths](#4-filesystem-and-paths)
5. [Essential Commands](#5-essential-commands)
6. [Viewing and Editing Files](#6-viewing-and-editing-files)
7. [Searching with grep and find](#7-searching-with-grep-and-find)
8. [History and Command Productivity](#8-history-and-command-productivity)
9. [Users, Root, sudo, and Permissions](#9-users-root-sudo-and-permissions)
10. [Processes and System Monitoring](#10-processes-and-system-monitoring)
11. [Networking, Ports, and SSH](#11-networking-ports-and-ssh)
12. [Package Management with apt](#12-package-management-with-apt)
13. [System Services and Logs](#13-system-services-and-logs)
14. [Storage and Disk Usage](#14-storage-and-disk-usage)
15. [GPU and ML Server Basics](#15-gpu-and-ml-server-basics)
16. [Bash Basics and Scripts](#16-bash-basics-and-scripts)
17. [Common Mistakes](#17-common-mistakes)
18. [Debugging Playbooks](#18-debugging-playbooks)
19. [Mini Exercises](#19-mini-exercises)
20. [Linux Confidence Test](#20-linux-confidence-test)
21. [Quick Summary](#21-quick-summary)

---

## 1. How to Use This Guide

**Intuition:** Linux mastery comes from repeating small real tasks until the terminal feels normal.

Use each section in this pattern:

1. Read the 1-line intuition.
2. Run the commands.
3. Study the real-world example.
4. Remember the pro tip or warning.
5. Do the mini lab.

**Command shape to remember:**

```bash
command [options] target
```

Examples:

```bash
ls -lah /var/log
cp app.py backup_app.py
ssh ubuntu@203.0.113.10
systemctl status nginx
```

**What to memorize first:**

| Must memorize | Why |
|---|---|
| `pwd` | Know where you are |
| `ls -lah` | See files clearly |
| `cd` | Move around |
| `mkdir`, `cp`, `mv`, `rm` | Manage files |
| `cat`, `less`, `nano` | Read and edit files |
| `grep`, `find` | Search fast |
| `chmod`, `chown`, `sudo` | Fix permission issues |
| `ps`, `top`, `kill` | Manage processes |
| `ssh`, `scp` | Work with servers |
| `apt`, `systemctl`, `journalctl` | Manage packages and services |
| `df`, `du` | Debug disk usage |
| `nvidia-smi`, `tmux` | Work on GPU/ML servers |

**What to recognize, not memorize immediately:**

| Recognize | Why |
|---|---|
| Complex `find` commands | You can look them up |
| Advanced `journalctl` filters | Useful when debugging |
| `awk`, `sed`, `xargs` | Powerful but later |
| Firewall tools | Important for deployment, but learn after ports/SSH |
| Shell scripting tricks | Learn after basic Bash |

---

## 2. Linux Mental Model

**Intuition:** Linux is an operating system where almost everything is controlled through files, processes, users, and commands.

### Core Ideas

| Concept | Simple meaning | Practical example |
|---|---|---|
| File | Data stored somewhere | `app.py`, `config.json`, `server.log` |
| Directory | Folder containing files | `/home/ubuntu/project` |
| Process | Running program | Python server, database, training job |
| User | Identity with permissions | `ubuntu`, `root`, `www-data` |
| Permission | What a user can do | Read, write, execute |
| Package | Installable software | `nginx`, `git`, `python3` |
| Service | Managed background program | Web server, database, API |
| Port | Network door for apps | `22` for SSH, `80` for HTTP |

### Commands

```bash
whoami          # show current user
hostname        # show machine name
uname -a        # show kernel/system info
lsb_release -a  # show Ubuntu/Debian version, if available
```

### Real-World Example

You SSH into a VPS and want to understand where you are:

```bash
whoami
hostname
pwd
ls -lah
uname -a
```

This tells you your user, server name, current folder, visible files, and system type.

### Pro Tip / Warning

Do not treat a server terminal like a disposable playground. A single command can change production files. Always run `pwd` before file operations.

### Mini Lab

```bash
whoami
hostname
pwd
ls -lah
```

Say out loud: "I am user X, on machine Y, inside folder Z."

---

## 3. Terminal Basics

**Intuition:** The terminal is a text interface where you give direct instructions to the operating system.

### Command Cheat Table

| Command | Meaning | Example |
|---|---|---|
| `pwd` | Print current directory | `pwd` |
| `clear` | Clear screen | `clear` |
| `whoami` | Show current user | `whoami` |
| `man` | Open manual | `man ls` |
| `--help` | Show quick help | `ls --help` |
| `Ctrl + C` | Stop current command | Stop stuck process |
| `Ctrl + L` | Clear screen shortcut | Same as `clear` |
| `Tab` | Auto-complete | Type `cd Doc` then Tab |
| Up arrow | Previous command | Reuse command |

### Commands

```bash
pwd
clear
whoami
man ls
ls --help
```

### Real-World Example

You forgot how `cp` works:

```bash
cp --help
man cp
```

Use `/pattern` inside `man` pages to search.

### Pro Tip / Warning

When a command is stuck, press `Ctrl + C`. Do not close the entire terminal first.

### Mini Lab

```bash
pwd
ls --help
clear
```

Then press the Up arrow to bring back the previous command.

---

## 4. Filesystem and Paths

**Intuition:** Linux paths are addresses for files and folders.

### Important Linux Folders

| Path | Meaning | Real-world use |
|---|---|---|
| `/` | Root of everything | Top-level filesystem |
| `/home` | User home folders | `/home/ubuntu` |
| `/root` | Root user's home | Admin-only files |
| `/etc` | System configs | Nginx, SSH, services |
| `/var` | Variable app/system data | Logs, caches |
| `/var/log` | Log files | Debug server issues |
| `/tmp` | Temporary files | Short-lived scratch files |
| `/usr/bin` | Installed commands | `python3`, `git`, `curl` |
| `/opt` | Optional software | Manually installed apps |
| `/mnt` | Mounted disks | Extra drives, cloud disks |

### Absolute vs Relative Paths

| Path type | Meaning | Example |
|---|---|---|
| Absolute | Starts from `/` | `/home/ubuntu/app` |
| Relative | Starts from current folder | `./app`, `../logs` |

### Special Path Symbols

| Symbol | Meaning |
|---|---|
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Current user's home directory |
| `/` | Filesystem root |

### Commands

```bash
pwd
cd /
cd ~
cd ..
ls -lah /var/log
```

### Real-World Example

You are inside `/home/ubuntu/project` and want to open logs in `/var/log`:

```bash
pwd
cd /var/log
ls -lah
```

Then return home:

```bash
cd ~
```

### Pro Tip / Warning

Use absolute paths when writing deployment scripts. Scripts run from different folders more often than beginners expect.

### Mini Lab

```bash
cd ~
pwd
cd /
pwd
cd /var/log
pwd
cd -
```

`cd -` jumps back to the previous directory.

---

## 5. Essential Commands

**Intuition:** Most Linux work is moving around, creating files/folders, copying, renaming, and deleting carefully.

### Navigation Commands

| Command | Meaning | Example |
|---|---|---|
| `pwd` | Current directory | `pwd` |
| `ls` | List files | `ls` |
| `ls -l` | Detailed list | `ls -l` |
| `ls -a` | Include hidden files | `ls -a` |
| `ls -lah` | Human-readable detailed list | `ls -lah` |
| `cd DIR` | Enter directory | `cd /var/log` |
| `cd ..` | Go up one level | `cd ..` |
| `cd ~` | Go home | `cd ~` |
| `cd -` | Go previous folder | `cd -` |

### File and Folder Commands

| Command | Meaning | Example |
|---|---|---|
| `mkdir DIR` | Create directory | `mkdir logs` |
| `mkdir -p A/B` | Create nested dirs | `mkdir -p app/logs` |
| `touch FILE` | Create empty file | `touch notes.txt` |
| `cp SRC DST` | Copy file | `cp app.py app_backup.py` |
| `cp -r SRC DST` | Copy directory | `cp -r app app_backup` |
| `mv SRC DST` | Move or rename | `mv old.txt new.txt` |
| `rm FILE` | Delete file | `rm notes.txt` |
| `rm -r DIR` | Delete directory | `rm -r old_folder` |

### Commands

```bash
mkdir linux-practice
cd linux-practice
touch notes.txt
cp notes.txt backup.txt
mv backup.txt notes_backup.txt
ls -lah
rm notes_backup.txt
```

### Real-World Example

Create a clean project structure on a VPS:

```bash
mkdir -p ~/apps/my-api/{src,logs,configs}
cd ~/apps/my-api
touch README.md
ls -lah
```

This creates:

```text
my-api/
  src/
  logs/
  configs/
  README.md
```

### Pro Tip / Warning

Be careful with `rm -r`. Linux usually does not ask twice. Before deleting a folder, run:

```bash
pwd
ls -lah target_folder
```

### Mini Lab

```bash
mkdir -p ~/linux-lab/day1
cd ~/linux-lab/day1
touch first.txt
cp first.txt second.txt
mv second.txt renamed.txt
ls -lah
rm renamed.txt
```

---

## 6. Viewing and Editing Files

**Intuition:** Servers are mostly configured by reading and editing text files.

### Command Cheat Table

| Command | Meaning | Best for |
|---|---|---|
| `cat FILE` | Print whole file | Small files |
| `less FILE` | Scroll through file | Large files/logs |
| `head FILE` | First lines | Quick preview |
| `tail FILE` | Last lines | Recent log output |
| `tail -f FILE` | Follow live file | Live logs |
| `nano FILE` | Simple editor | Beginner editing |
| `vim FILE` | Powerful editor | Servers, advanced users |

### Commands

```bash
cat README.md
less /var/log/syslog
head -n 20 file.txt
tail -n 50 file.txt
tail -f app.log
nano config.txt
vim config.txt
```

### Real-World Example

Check the latest app logs:

```bash
cd ~/apps/my-api/logs
tail -n 100 app.log
tail -f app.log
```

Press `Ctrl + C` to stop following the log.

### Nano Basics

| Action | Shortcut |
|---|---|
| Save | `Ctrl + O`, Enter |
| Exit | `Ctrl + X` |
| Search | `Ctrl + W` |
| Cut line | `Ctrl + K` |
| Paste line | `Ctrl + U` |

### Vim Survival Basics

| Action | Keys |
|---|---|
| Insert text | `i` |
| Stop inserting | `Esc` |
| Save | `:w` then Enter |
| Quit | `:q` then Enter |
| Save and quit | `:wq` then Enter |
| Quit without saving | `:q!` then Enter |
| Search | `/text` then Enter |

### Pro Tip / Warning

If you are new and editing production config, use `nano` first. Vim is excellent, but panic inside Vim is a rite of passage you do not need during an outage.

### Mini Lab

```bash
mkdir -p ~/linux-lab/files
cd ~/linux-lab/files
nano notes.txt
cat notes.txt
tail -n 5 notes.txt
```

Write a few lines, save, exit, then read them.

---

## 7. Searching with grep and find

**Intuition:** Search commands help you locate text, files, configs, logs, and errors fast.

### grep Cheat Table

| Command | Meaning |
|---|---|
| `grep "text" file` | Search text in file |
| `grep -i "text" file` | Case-insensitive search |
| `grep -n "text" file` | Show line numbers |
| `grep -r "text" DIR` | Search recursively |
| `grep -v "text" file` | Show lines not matching |

### find Cheat Table

| Command | Meaning |
|---|---|
| `find . -name "file.txt"` | Find by exact name |
| `find . -name "*.log"` | Find matching extension |
| `find /var/log -type f` | Find files only |
| `find . -type d` | Find directories only |
| `find . -size +100M` | Find files larger than 100 MB |

### Commands

```bash
grep -n "ERROR" app.log
grep -ri "database" .
find . -name "*.py"
find /var/log -name "*.log"
find . -size +100M
```

### Real-World Example

Your API fails and logs mention an error somewhere:

```bash
cd ~/apps/my-api
grep -rin "error" logs/
grep -rin "connection refused" logs/
```

Find all Python files:

```bash
find . -name "*.py"
```

### Pro Tip / Warning

Use quotes around search terms, especially if they include spaces:

```bash
grep -rin "permission denied" /var/log
```

### Mini Lab

```bash
mkdir -p ~/linux-lab/search
cd ~/linux-lab/search
echo "Database connected" > app.log
echo "ERROR: permission denied" >> app.log
grep -n "ERROR" app.log
find . -name "*.log"
```

---

## 8. History and Command Productivity

**Intuition:** Linux rewards reusing and editing previous commands instead of typing everything from scratch.

### Command Cheat Table

| Command | Meaning |
|---|---|
| `history` | Show previous commands |
| `history | grep ssh` | Find previous SSH commands |
| `!!` | Run previous command again |
| `!123` | Run command number 123 from history |
| `Ctrl + R` | Reverse search command history |

### Commands

```bash
history
history | grep apt
history | grep ssh
```

### Real-World Example

You forgot the exact SSH command for a server:

```bash
history | grep ssh
```

Then copy the correct command and run it again.

### Pro Tip / Warning

Avoid putting secrets directly into commands. Shell history may store them:

```bash
# Avoid this
curl -H "Authorization: Bearer SECRET_TOKEN" https://example.com
```

### Mini Lab

```bash
pwd
ls -lah
history | tail
```

Try `Ctrl + R`, type `ls`, and press Enter.

---

## 9. Users, Root, sudo, and Permissions

**Intuition:** Permissions decide who can read, change, or run files.

### Root vs User

| User type | Meaning | Practical rule |
|---|---|---|
| Normal user | Safer daily account | Use for normal work |
| Root | Full system power | Use only when needed |
| sudo | Temporarily run as admin | Use carefully |

### Permission Model

Linux permissions are usually shown like this:

```text
-rwxr-xr--
```

Breakdown:

```text
file type | owner | group | others
-         | rwx   | r-x   | r--
```

| Symbol | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |
| `-` | Missing permission |

### Numeric chmod

| Number | Meaning |
|---|---|
| `7` | Read + write + execute |
| `6` | Read + write |
| `5` | Read + execute |
| `4` | Read only |
| `0` | No permission |

Common values:

| Mode | Meaning | Use |
|---|---|---|
| `644` | Owner writes, everyone reads | Normal files |
| `755` | Owner writes, everyone can execute/read | Scripts/directories |
| `600` | Owner only read/write | Private keys |
| `700` | Owner only full access | Private folders |

### Command Cheat Table

| Command | Meaning |
|---|---|
| `whoami` | Current user |
| `id` | User and groups |
| `sudo COMMAND` | Run command as admin |
| `ls -l` | See permissions |
| `chmod MODE FILE` | Change permissions |
| `chown USER:GROUP FILE` | Change owner/group |

### Commands

```bash
whoami
id
ls -l script.sh
chmod +x script.sh
chmod 644 config.txt
chmod 600 ~/.ssh/id_rsa
sudo chown ubuntu:ubuntu app.log
```

### Real-World Example: Fix Permission Denied for a Script

You try to run a script:

```bash
./deploy.sh
```

Error:

```text
Permission denied
```

Fix:

```bash
ls -l deploy.sh
chmod +x deploy.sh
./deploy.sh
```

### Real-World Example: Fix Wrong File Owner

A file was created with `sudo`, and now your normal user cannot edit it:

```bash
ls -l config.yml
sudo chown $USER:$USER config.yml
nano config.yml
```

### Pro Tip / Warning

Avoid `chmod 777`. It means everyone can read, write, and execute. It often hides the real problem and creates security risk.

### Mini Lab

```bash
mkdir -p ~/linux-lab/perms
cd ~/linux-lab/perms
echo 'echo Hello Linux' > hello.sh
ls -l hello.sh
chmod +x hello.sh
./hello.sh
```

---

## 10. Processes and System Monitoring

**Intuition:** A process is a running program; monitoring tells you what is consuming CPU, RAM, and time.

### Command Cheat Table

| Command | Meaning |
|---|---|
| `ps aux` | Show running processes |
| `ps aux | grep NAME` | Find a process |
| `top` | Live system monitor |
| `htop` | Friendlier live monitor, if installed |
| `kill PID` | Ask process to stop |
| `kill -9 PID` | Force kill process |
| `jobs` | Show background jobs in current shell |
| `COMMAND &` | Run command in background |
| `fg` | Bring background job to foreground |
| `free -h` | Show memory |
| `uptime` | Show load average and uptime |

### Commands

```bash
ps aux
ps aux | grep python
top
htop
free -h
uptime
kill 12345
```

### Real-World Example: Find and Stop a Stuck Python Job

```bash
ps aux | grep python
```

Example output:

```text
ubuntu  12345  99.0  40.0  python train.py
```

Stop it:

```bash
kill 12345
```

If it refuses to stop:

```bash
kill -9 12345
```

### Background Jobs

Run a command in the background:

```bash
python script.py &
```

See shell jobs:

```bash
jobs
```

Bring latest job back:

```bash
fg
```

### System Resource Basics

| Resource | Meaning | Check with |
|---|---|---|
| CPU | Processing work | `top`, `htop` |
| RAM | Memory | `free -h`, `top` |
| Disk | Storage | `df -h`, `du -sh` |
| Load average | System pressure | `uptime`, `top` |

### Pro Tip / Warning

Use `kill -9` only when normal `kill` fails. It forcefully terminates the process and may prevent clean shutdown or file cleanup.

### Mini Lab

```bash
sleep 300 &
jobs
ps aux | grep sleep
kill %1
jobs
```

---

## 11. Networking, Ports, and SSH

**Intuition:** Networking is how machines talk; SSH is your secure remote terminal into servers.

### Important Ports

| Port | Common use |
|---:|---|
| `22` | SSH |
| `80` | HTTP |
| `443` | HTTPS |
| `3000` | Node/React dev apps |
| `5000` | Flask/dev APIs |
| `8000` | Python dev servers |
| `8080` | Alternate web apps |
| `5432` | PostgreSQL |
| `3306` | MySQL |
| `6379` | Redis |

### SSH Commands

| Command | Meaning |
|---|---|
| `ssh user@host` | Login to server |
| `ssh -p PORT user@host` | Login using custom port |
| `ssh -i KEY user@host` | Login with private key |
| `exit` | Leave SSH session |

### SSH Key Commands

| Command | Meaning |
|---|---|
| `ssh-keygen` | Create SSH key pair |
| `cat ~/.ssh/id_rsa.pub` | Show public key |
| `chmod 700 ~/.ssh` | Secure SSH folder |
| `chmod 600 ~/.ssh/id_rsa` | Secure private key |

### Copy Files with scp

| Command | Meaning |
|---|---|
| `scp file user@host:/path/` | Upload file |
| `scp user@host:/path/file .` | Download file |
| `scp -r folder user@host:/path/` | Upload folder |

### Connectivity Commands

| Command | Meaning |
|---|---|
| `ping HOST` | Check if host responds |
| `curl URL` | Make HTTP request |
| `curl -I URL` | Show HTTP headers |
| `ss -tulpen` | Show listening ports/processes |
| `ip addr` | Show network interfaces/IPs |

### Commands

```bash
ssh ubuntu@203.0.113.10
ssh -i ~/.ssh/my_key ubuntu@203.0.113.10
scp app.py ubuntu@203.0.113.10:/home/ubuntu/apps/
ping google.com
curl -I https://example.com
ss -tulpen
```

### Real-World Example: First VPS Login

```bash
ssh ubuntu@203.0.113.10
```

After login:

```bash
whoami
hostname
pwd
ls -lah
```

Leave:

```bash
exit
```

### Real-World Example: Upload a File to Server

From your local machine:

```bash
scp app.py ubuntu@203.0.113.10:/home/ubuntu/app.py
```

Then SSH in and verify:

```bash
ssh ubuntu@203.0.113.10
ls -lah /home/ubuntu/app.py
```

### Real-World Example: Check if an App Is Listening

```bash
ss -tulpen
curl http://localhost:8000
curl -I http://203.0.113.10:8000
```

If `localhost` works but public IP does not, possible causes include firewall, cloud security group, app bound to `127.0.0.1`, or wrong port.

### Pro Tip / Warning

Your private key must stay private. Never paste `~/.ssh/id_rsa` into websites, chats, or GitHub. Share only the `.pub` public key.

### Mini Lab

On a machine with SSH access:

```bash
ssh user@server_ip
whoami
hostname
exit
```

If you do not have a server yet, practice:

```bash
ping google.com
curl -I https://example.com
```

---

## 12. Package Management with apt

**Intuition:** A package manager installs, updates, removes, and searches software safely from trusted repositories.

This section targets Ubuntu/Debian systems using `apt`.

### Command Cheat Table

| Command | Meaning |
|---|---|
| `sudo apt update` | Refresh package list |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt install NAME` | Install package |
| `sudo apt remove NAME` | Remove package |
| `sudo apt autoremove` | Remove unused dependencies |
| `apt search NAME` | Search packages |
| `apt show NAME` | Show package details |
| `which COMMAND` | Show command path |
| `COMMAND --version` | Show version |

### Commands

```bash
sudo apt update
sudo apt install git curl htop
git --version
curl --version
which git
sudo apt remove htop
sudo apt autoremove
```

### Real-World Example: Prepare a Fresh VPS

```bash
sudo apt update
sudo apt upgrade
sudo apt install -y git curl wget htop unzip tmux
```

Verify:

```bash
git --version
curl --version
tmux -V
```

### Real-World Example: Install Nginx

```bash
sudo apt update
sudo apt install -y nginx
systemctl status nginx
curl -I http://localhost
```

### Pro Tip / Warning

Run `sudo apt update` before installing packages on a fresh server. It updates the package index, not the installed software itself.

### Mini Lab

```bash
sudo apt update
apt search htop
sudo apt install -y htop
htop
```

Press `q` to quit `htop`.

---

## 13. System Services and Logs

**Intuition:** Services are background programs managed by the system, and logs are where they explain what happened.

### systemctl Cheat Table

| Command | Meaning |
|---|---|
| `systemctl status NAME` | Check service status |
| `sudo systemctl start NAME` | Start service |
| `sudo systemctl stop NAME` | Stop service |
| `sudo systemctl restart NAME` | Restart service |
| `sudo systemctl reload NAME` | Reload config if supported |
| `sudo systemctl enable NAME` | Start on boot |
| `sudo systemctl disable NAME` | Do not start on boot |
| `systemctl list-units --type=service` | List services |

### journalctl Cheat Table

| Command | Meaning |
|---|---|
| `journalctl -u NAME` | Logs for service |
| `journalctl -u NAME -f` | Follow live service logs |
| `journalctl -u NAME -n 100` | Last 100 lines |
| `journalctl -xe` | Recent system errors |
| `journalctl --since "1 hour ago"` | Recent logs |

### Commands

```bash
systemctl status nginx
sudo systemctl restart nginx
journalctl -u nginx -n 100
journalctl -u nginx -f
```

### Real-World Example: Debug a Broken Web Service

```bash
systemctl status nginx
journalctl -u nginx -n 100
sudo nginx -t
sudo systemctl restart nginx
systemctl status nginx
```

`nginx -t` checks Nginx config syntax before restarting.

### Real-World Example: App Service Will Not Start

```bash
sudo systemctl restart my-api
systemctl status my-api
journalctl -u my-api -n 200
```

Look for:

```text
permission denied
address already in use
file not found
module not found
connection refused
```

### Pro Tip / Warning

Always check logs after restarting a service. A restart command can succeed while the app immediately crashes afterward.

### Mini Lab

If Nginx is installed:

```bash
systemctl status nginx
journalctl -u nginx -n 20
```

If not:

```bash
systemctl list-units --type=service | head
```

---

## 14. Storage and Disk Usage

**Intuition:** Disk issues often break servers quietly, so learn to check free space and find large files.

### Command Cheat Table

| Command | Meaning |
|---|---|
| `df -h` | Disk free space by filesystem |
| `du -sh DIR` | Size of one directory |
| `du -h --max-depth=1 DIR` | Size of direct children |
| `find . -size +1G` | Find files over 1 GB |
| `ls -lh` | Human-readable file sizes |

### Commands

```bash
df -h
du -sh .
du -h --max-depth=1 /var
find . -size +1G
```

### Real-World Example: Server Disk Is Full

Check disk:

```bash
df -h
```

Find large areas:

```bash
sudo du -h --max-depth=1 /var
sudo du -h --max-depth=1 /home
```

Find large files:

```bash
sudo find / -type f -size +1G
```

Common large locations:

```text
/var/log
/var/lib/docker
/home/ubuntu
/tmp
```

### Real-World Example: Check a Project Folder Size

```bash
cd ~/apps
du -h --max-depth=1 .
```

### Pro Tip / Warning

Do not blindly delete files from `/var/lib`, `/usr`, or `/etc`. Find what they are first. Logs, caches, and old artifacts are safer cleanup targets than system files.

### Mini Lab

```bash
mkdir -p ~/linux-lab/storage
cd ~/linux-lab/storage
dd if=/dev/zero of=test.bin bs=1M count=10
ls -lh
du -sh .
rm test.bin
du -sh .
```

---

## 15. GPU and ML Server Basics

**Intuition:** On ML servers, you need to know which GPU is free, which process uses it, and how to keep jobs alive after disconnecting.

### GPU Command Cheat Table

| Command | Meaning |
|---|---|
| `nvidia-smi` | Show GPU status |
| `watch -n 1 nvidia-smi` | Refresh GPU view every second |
| `nvidia-smi pmon` | Per-process GPU usage |
| `ps aux | grep python` | Find training processes |
| `kill PID` | Stop a training process |

### nvidia-smi Fields

| Field | Meaning |
|---|---|
| GPU-Util | How busy the GPU is |
| Memory-Usage | VRAM used vs total |
| Temperature | GPU temperature |
| Processes | Programs using GPU |

### Commands

```bash
nvidia-smi
watch -n 1 nvidia-smi
nvidia-smi pmon
ps aux | grep python
```

### Real-World Example: Check If a GPU Is Free

```bash
nvidia-smi
```

Look at:

```text
Memory-Usage
GPU-Util
Processes
```

If memory is mostly free and no training process is listed, the GPU is likely available.

### Long-Running Jobs with tmux

`tmux` keeps terminal sessions alive after SSH disconnects.

| Command | Meaning |
|---|---|
| `tmux new -s train` | Create session named train |
| `Ctrl + B`, then `D` | Detach from session |
| `tmux ls` | List sessions |
| `tmux attach -t train` | Reconnect |
| `tmux kill-session -t train` | End session |

Run training inside tmux:

```bash
tmux new -s train
python train.py
```

Detach:

```text
Ctrl + B, then D
```

Reconnect later:

```bash
tmux attach -t train
```

### Long-Running Jobs with nohup

`nohup` keeps a command running after logout.

```bash
nohup python train.py > train.log 2>&1 &
```

Watch logs:

```bash
tail -f train.log
```

### Real-World Example: Start a Training Job Safely

```bash
ssh ubuntu@gpu-server
tmux new -s exp1
cd ~/projects/my-model
nvidia-smi
python train.py 2>&1 | tee train.log
```

Detach with `Ctrl + B`, then `D`.

Later:

```bash
ssh ubuntu@gpu-server
tmux attach -t exp1
tail -f train.log
nvidia-smi
```

### Pro Tip / Warning

Do not run long ML training directly in a plain SSH session. If your internet drops, the job may stop. Use `tmux` as your default habit.

### Mini Lab

If you have `tmux`:

```bash
tmux new -s test
sleep 60
```

Detach with `Ctrl + B`, then `D`, then:

```bash
tmux ls
tmux attach -t test
```

---

## 16. Bash Basics and Scripts

**Intuition:** Bash lets you combine commands into repeatable workflows.

### Variables

```bash
NAME="Linux"
echo "$NAME"
```

### Useful Built-in Variables

| Variable | Meaning |
|---|---|
| `$USER` | Current username |
| `$HOME` | Home directory |
| `$PWD` | Current directory |
| `$PATH` | Command search paths |
| `$?` | Exit code of previous command |

### Simple Script

Create `hello.sh`:

```bash
nano hello.sh
```

Content:

```bash
#!/usr/bin/env bash

echo "Hello, $USER"
echo "You are in: $PWD"
```

Run it:

```bash
chmod +x hello.sh
./hello.sh
```

### Script with Arguments

Create `backup.sh`:

```bash
#!/usr/bin/env bash

SOURCE="$1"
DEST="$2"

cp -r "$SOURCE" "$DEST"
echo "Copied $SOURCE to $DEST"
```

Run:

```bash
chmod +x backup.sh
./backup.sh app app_backup
```

### Safer Script Header

```bash
#!/usr/bin/env bash
set -e
```

`set -e` stops the script when a command fails.

### Commands

```bash
echo "$USER"
echo "$HOME"
echo "$PWD"
chmod +x script.sh
./script.sh
bash script.sh
```

### Real-World Example: Simple Deployment Script

```bash
#!/usr/bin/env bash
set -e

APP_DIR="$HOME/apps/my-api"

cd "$APP_DIR"
git pull
source .venv/bin/activate
pip install -r requirements.txt
sudo systemctl restart my-api
sudo systemctl status my-api
```

### Pro Tip / Warning

Always quote variables unless you intentionally want word splitting:

```bash
cp "$SOURCE" "$DEST"
```

This protects paths with spaces.

### Mini Lab

```bash
mkdir -p ~/linux-lab/bash
cd ~/linux-lab/bash
nano hello.sh
chmod +x hello.sh
./hello.sh
```

Use the simple script above.

---

## 17. Common Mistakes

**Intuition:** Most beginner Linux problems come from being in the wrong directory, missing permissions, or guessing before checking logs.

### Mistake Cheat Table

| Mistake | Why it hurts | Better habit |
|---|---|---|
| Running commands without `pwd` | You edit/delete wrong files | Run `pwd` first |
| Using `sudo` for everything | Creates root-owned files | Use `sudo` only when needed |
| Using `chmod 777` | Opens security holes | Fix owner or use narrower permissions |
| Running long jobs over plain SSH | Job may die on disconnect | Use `tmux` |
| Ignoring logs | You guess instead of debug | Use `journalctl`, `tail`, app logs |
| Deleting with wildcards too fast | Deletes unintended files | Run `ls` pattern first |
| Forgetting hidden files | Misses `.env`, `.ssh`, `.git` | Use `ls -la` |
| Confusing local and remote terminal | Commands run on wrong machine | Check `hostname` |
| Public key vs private key confusion | Security risk | Share `.pub`, protect private key |
| App works locally but not publicly | Binding/firewall/port issue | Check `ss`, `curl`, cloud firewall |

### Dangerous Commands

Treat these with respect:

```bash
rm -rf path
sudo rm -rf path
chmod -R 777 path
sudo chown -R user:user /
kill -9 PID
sudo reboot
```

### Real-World Example: Safe Delete Pattern

Instead of deleting immediately:

```bash
rm -rf logs/*
```

Check first:

```bash
pwd
ls -lah logs/
```

Then delete only if correct:

```bash
rm -rf logs/*
```

### Pro Tip / Warning

When tired, avoid destructive commands. Sleepy terminal work is how people delete production files.

---

## 18. Debugging Playbooks

**Intuition:** Debugging is a checklist, not a personality test.

### Universal Linux Debug Order

When something breaks, check in this order:

```text
1. Where am I?
2. Am I on the correct machine?
3. Does the file/folder exist?
4. Do I have permission?
5. Is the process running?
6. Is the port listening?
7. Can I reach it locally?
8. Can I reach it remotely?
9. What do logs say?
10. Are disk, RAM, CPU, or GPU full?
```

### Command Checklist

```bash
hostname
pwd
ls -lah
whoami
id
ps aux | grep app_name
ss -tulpen
curl http://localhost:PORT
systemctl status service_name
journalctl -u service_name -n 100
df -h
free -h
nvidia-smi
```

### Playbook: Permission Denied

```bash
whoami
id
ls -l target_file
ls -ld target_directory
```

Possible fixes:

```bash
chmod +x script.sh
sudo chown $USER:$USER file
sudo chown -R $USER:$USER folder
```

Warning: do not use recursive `chown` on system folders unless you fully understand the target.

### Playbook: Command Not Found

```bash
which command_name
command_name --version
apt search command_name
sudo apt update
sudo apt install package_name
```

### Playbook: App Not Reachable

```bash
ps aux | grep app_name
ss -tulpen
curl http://localhost:PORT
curl -I http://server_ip:PORT
systemctl status app_service
journalctl -u app_service -n 100
```

Common causes:

| Symptom | Possible cause |
|---|---|
| Process not running | App crashed |
| Port not listening | App never started or wrong port |
| Local curl works, public curl fails | Firewall/security group |
| Public IP works but domain fails | DNS issue |
| Service restarts repeatedly | Config/code error |

### Playbook: Disk Full

```bash
df -h
sudo du -h --max-depth=1 /
sudo du -h --max-depth=1 /var
sudo find / -type f -size +1G
```

Check logs:

```bash
sudo du -h --max-depth=1 /var/log
```

### Playbook: GPU Memory Full

```bash
nvidia-smi
ps aux | grep python
```

If the process is yours and should stop:

```bash
kill PID
```

If it refuses:

```bash
kill -9 PID
```

### Pro Tip / Warning

Write down the exact error message before trying fixes. Searching or debugging from exact text is much faster than from memory.

---

## 19. Mini Exercises

**Intuition:** Small labs make commands stick because your hands learn the rhythm.

### Exercise 1: Navigation and Files

```bash
mkdir -p ~/linux-practice/navigation
cd ~/linux-practice/navigation
pwd
touch file1.txt
cp file1.txt file2.txt
mv file2.txt renamed.txt
ls -lah
rm renamed.txt
```

Success check:

```bash
ls -lah
```

You should see `file1.txt`.

### Exercise 2: Search

```bash
mkdir -p ~/linux-practice/search
cd ~/linux-practice/search
echo "INFO: app started" > app.log
echo "ERROR: database failed" >> app.log
grep -n "ERROR" app.log
find . -name "*.log"
```

Success check: `grep` shows the error line.

### Exercise 3: Permissions

```bash
mkdir -p ~/linux-practice/perms
cd ~/linux-practice/perms
echo 'echo "Deploying app..."' > deploy.sh
./deploy.sh
chmod +x deploy.sh
./deploy.sh
```

Success check: first run fails, second run works.

### Exercise 4: Processes

```bash
sleep 300 &
jobs
ps aux | grep sleep
kill %1
jobs
```

Success check: the background sleep job stops.

### Exercise 5: Networking

```bash
ping -c 3 google.com
curl -I https://example.com
```

Success check: `curl` returns HTTP headers.

### Exercise 6: Storage

```bash
mkdir -p ~/linux-practice/storage
cd ~/linux-practice/storage
dd if=/dev/zero of=test.bin bs=1M count=5
ls -lh
du -sh .
rm test.bin
```

Success check: folder size decreases after deleting `test.bin`.

### Exercise 7: tmux

```bash
tmux new -s practice
```

Inside tmux:

```bash
sleep 60
```

Detach with `Ctrl + B`, then `D`.

Reconnect:

```bash
tmux attach -t practice
```

---

## 20. Linux Confidence Test

**Intuition:** If you can complete this flow, you can handle many real VPS, DevOps, and ML terminal tasks.

### Task A: Inspect the Machine

```bash
whoami
hostname
pwd
uname -a
df -h
free -h
```

### Task B: Create a Project Folder

```bash
mkdir -p ~/apps/linux-confidence/{src,logs,configs}
cd ~/apps/linux-confidence
touch README.md
ls -lah
```

### Task C: Write and Run a Script

```bash
nano src/hello.sh
```

Add:

```bash
#!/usr/bin/env bash
set -e

echo "Hello from Linux"
echo "User: $USER"
echo "Directory: $PWD"
```

Run:

```bash
chmod +x src/hello.sh
./src/hello.sh
```

### Task D: Search Logs

```bash
echo "INFO: app started" > logs/app.log
echo "ERROR: fake error for practice" >> logs/app.log
grep -n "ERROR" logs/app.log
tail -n 10 logs/app.log
```

### Task E: Check Processes and Ports

```bash
ps aux | head
ss -tulpen
```

### Task F: If on a GPU Server

```bash
nvidia-smi
tmux new -s confidence
```

Detach and reconnect:

```bash
tmux ls
tmux attach -t confidence
```

### Success Criteria

You can say yes to these:

| Skill | Can you do it? |
|---|---|
| Navigate folders without confusion | Yes / No |
| Create, copy, rename, and delete files | Yes / No |
| Read and edit files in terminal | Yes / No |
| Search text and find files | Yes / No |
| Understand basic permissions | Yes / No |
| Run and stop processes | Yes / No |
| SSH into a server | Yes / No |
| Copy files with `scp` | Yes / No |
| Install packages with `apt` | Yes / No |
| Check services and logs | Yes / No |
| Check disk/RAM/CPU | Yes / No |
| Monitor GPU jobs | Yes / No |
| Use `tmux` for long jobs | Yes / No |

---

## 21. Quick Summary

**Intuition:** Linux confidence means knowing what to check, where to look, and which command pattern solves the next small problem.

### Daily Command Pack

```bash
pwd
ls -lah
cd path
mkdir -p path
cp source dest
mv source dest
rm file
cat file
less file
tail -f file
grep -rin "text" .
find . -name "*.log"
chmod +x script.sh
sudo chown user:user file
ps aux | grep name
top
free -h
df -h
ssh user@host
scp file user@host:/path/
curl -I URL
ss -tulpen
sudo apt update
sudo apt install package
systemctl status service
journalctl -u service -f
nvidia-smi
tmux new -s session
```

### The Practical Linux Loop

```text
Where am I?
What exists here?
Who owns it?
Is it running?
Is the port open?
What do logs say?
Are resources full?
What changed recently?
```

### Final Mental Model

Linux is not about memorizing every command. It is about learning a few reliable patterns:

| Pattern | Example |
|---|---|
| Inspect before acting | `pwd`, `ls -lah`, `whoami` |
| Read errors exactly | `tail`, `journalctl`, `grep` |
| Change carefully | `chmod`, `chown`, `systemctl restart` |
| Verify after change | `status`, `curl`, `logs` |
| Protect long jobs | `tmux`, `nohup` |
| Watch resources | `top`, `df`, `free`, `nvidia-smi` |

If you can inspect, change, and verify, you can work your way through most Linux server problems.

