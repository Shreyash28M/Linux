# Linux
Linux commands 


# Linux Commands Cheat Sheet

## 1. File and Directory Management

| Command | Description |
|----------|-------------|
| `ls` | List files and directories |
| `cd` | Change the current directory |
| `pwd` | Print the current working directory |
| `mkdir` | Create a new directory |
| `rm` | Remove files and directories |
| `cp` | Copy files and directories |
| `mv` | Move or rename files and directories |
| `find` | Search for files and directories |
| `chmod` | Change file permissions |
| `chown` | Change file ownership |
| `chgrp` | Change file group ownership |

---

## 2. Text Manipulation and Viewing

| Command | Description |
|----------|-------------|
| `cat` | Concatenate and display file contents |
| `grep` | Search for patterns in files |
| `head` | Display the beginning of a file |
| `tail` | Display the end of a file |
| `less` | View file contents interactively |
| `sed` | Stream editor for text manipulation |
| `awk` | Text processing and data extraction tool |

---

## 3. Process and System Management

| Command | Description |
|----------|-------------|
| `ps` | View running processes |
| `top` | Monitor system resources and processes in real-time |
| `kill` | Terminate processes |
| `systemctl` | Manage system services |
| `service` | Control system services (older Linux distributions) |
| `df` | Display disk space usage |
| `du` | Estimate file and directory disk usage |
| `free` | Display system memory usage |
| `uptime` | Show system uptime and load averages |

---

## 4. Networking

| Command | Description |
|----------|-------------|
| `ping` | Send ICMP echo requests to a host |
| `curl` / `wget` | Download files from the web |
| `ssh` | Securely connect to remote systems |
| `scp` | Securely copy files between systems |
| `netstat` | Display network statistics and connections |
| `ifconfig` / `ip` | Network interface configuration |
| `iptables` / `ufw` | Firewall configuration |

---

## 5. Package Management

### Debian / Ubuntu

| Command | Description |
|----------|-------------|
| `apt` | Install, update, and remove packages |
| `dpkg` | Query package information and manage individual packages |

### CentOS / RHEL

| Command | Description |
|----------|-------------|
| `yum` | Install, update, and remove packages |
| `rpm` | Query package information and manage individual packages |

---

## 6. Compression and Archiving

| Command | Description |
|----------|-------------|
| `tar` | Create and extract tar archives |
| `gzip` | Compress files |
| `gunzip` | Decompress gzip files |
| `bzip2` | Compress files using bzip2 |
| `unzip` | Extract ZIP archives |
| `zip` | Create ZIP archives |

---

## Quick Examples

### File Operations

```bash
ls -la
mkdir myproject
cp file.txt backup.txt
mv old.txt new.txt
rm file.txt
```

### Text Processing

```bash
cat file.txt
grep "error" logfile.log
head -10 file.txt
tail -f logfile.log
```

### System Monitoring

```bash
ps aux
top
df -h
free -m
uptime
```

### Networking

```bash
ping google.com
curl https://example.com
ssh user@server
scp file.txt user@server:/home/user/
```

### Compression

```bash
tar -cvf archive.tar folder/
tar -xvf archive.tar
gzip file.txt
zip -r archive.zip folder/
```
