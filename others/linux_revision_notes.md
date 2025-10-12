# Linux Interview Revision Notes

## Table of Contents
1. [Linux Fundamentals](#linux-fundamentals)
2. [File System Architecture](#file-system-architecture)
3. [File Permissions and Ownership](#file-permissions-and-ownership)
4. [Essential Commands](#essential-commands)
5. [Process Management](#process-management)
6. [Shell Scripting](#shell-scripting)
7. [Networking](#networking)
8. [System Administration](#system-administration)
9. [Security](#security)
10. [Performance Tuning](#performance-tuning)

---

## Linux Fundamentals

### What is Linux?

Linux is a Unix-like, open-source operating system kernel first released by Linus Torvalds on August 25, 1991. It manages hardware resources and provides an interface for user interaction.

### Linux Architecture

```mermaid
graph TB
    A[User Space] --> B[Shell/Applications]
    B --> C[System Libraries glibc]
    C --> D[System Calls]
    D --> E[Linux Kernel]
    E --> F[Hardware Layer]
    
    E --> E1[Process Management]
    E --> E2[Memory Management]
    E --> E3[File System]
    E --> E4[Device Drivers]
    E --> E5[Network Stack]
```

### Key Features

**Open Source**
- Free to use and modify
- Source code available
- Community-driven development

**Security**
- Strong file permissions system
- SELinux/AppArmor support
- Regular security updates
- No antivirus typically needed

**Stability**
- Runs for years without reboot
- Robust error handling
- Used in critical infrastructure

**Flexibility**
- Highly customizable
- Multiple distributions
- Suitable for servers, desktops, embedded systems

### Popular Linux Distributions

**Red Hat Family**
- RHEL (Red Hat Enterprise Linux)
- CentOS/Rocky Linux/AlmaLinux
- Fedora

**Debian Family**
- Debian
- Ubuntu
- Linux Mint

**Others**
- SUSE/openSUSE
- Arch Linux
- Gentoo

---

## File System Architecture

### Linux Directory Structure

```mermaid
graph TB
    A[/ Root] --> B[/bin - Essential binaries]
    A --> C[/boot - Boot files]
    A --> D[/dev - Device files]
    A --> E[/etc - Configuration files]
    A --> F[/home - User directories]
    A --> G[/lib - System libraries]
    A --> H[/opt - Optional software]
    A --> I[/proc - Process information]
    A --> J[/root - Root home directory]
    A --> K[/sbin - System binaries]
    A --> L[/tmp - Temporary files]
    A --> M[/usr - User programs]
    A --> N[/var - Variable data]
```

### Important Directories

| Directory | Purpose |
|-----------|---------|
| /bin | Essential command binaries (ls, cp, cat) |
| /boot | Boot loader files, kernel |
| /dev | Device files (hard drives, terminals) |
| /etc | System configuration files |
| /home | User home directories |
| /lib | Shared libraries and kernel modules |
| /opt | Optional/third-party software |
| /proc | Virtual filesystem for process info |
| /root | Root user home directory |
| /sbin | System administration binaries |
| /tmp | Temporary files (cleared on reboot) |
| /usr | User applications and utilities |
| /var | Variable data (logs, databases) |

### File System Types

**ext4**: Default Linux filesystem
**XFS**: High-performance filesystem
**Btrfs**: Advanced filesystem with snapshots
**NFS**: Network File System
**TMPFS**: Temporary filesystem in RAM
**SWAP**: Virtual memory swap space

---

## File Permissions and Ownership

### Permission Structure

```mermaid
graph LR
    A[File Permissions] --> B[Owner rwx]
    A --> C[Group rwx]
    A --> D[Others rwx]
    
    B --> B1[Read = 4]
    B --> B2[Write = 2]
    B --> B3[Execute = 1]
    
    C --> C1[Read = 4]
    C --> C2[Write = 2]
    C --> C3[Execute = 1]
    
    D --> D1[Read = 4]
    D --> D2[Write = 2]
    D --> D3[Execute = 1]
```

### Understanding Permissions

```
-rwxr-xr--
│││││││││└── Others: read only (4)
││││││││└─── Others: no write (0)
│││││││└──── Others: no execute (0)
││││││└───── Group: read (4)
│││││└────── Group: no write (0)
││││└─────── Group: execute (1)
│││└──────── Owner: read (4)
││└───────── Owner: write (2)
│└────────── Owner: execute (1)
└─────────── File type: - (regular file)
```

### Permission Commands

**chmod** - Change file permissions
```bash
chmod 755 file.sh          # rwxr-xr-x
chmod u+x file.sh          # Add execute for user
chmod go-w file.txt        # Remove write for group/others
chmod -R 644 /path/dir     # Recursive permission change
```

**chown** - Change file ownership
```bash
chown user:group file.txt
chown -R user:group /directory
```

**chgrp** - Change group ownership
```bash
chgrp developers file.txt
```

### Special Permissions

**SUID (Set User ID)** - 4000
- Execute with owner's privileges
```bash
chmod 4755 file
chmod u+s file
```

**SGID (Set Group ID)** - 2000
- Execute with group's privileges
- New files inherit directory's group
```bash
chmod 2755 directory
chmod g+s directory
```

**Sticky Bit** - 1000
- Only owner can delete files in directory
- Common on /tmp
```bash
chmod 1777 /tmp
chmod +t directory
```

### umask

Default permission mask for new files
```bash
umask          # Display current umask
umask 022      # Set umask (files: 644, dirs: 755)
umask 077      # Restrictive (files: 600, dirs: 700)
```

---

## Essential Commands

### File Operations

```bash
# File viewing
cat file.txt           # Display file content
less file.txt          # View file with pagination
head -n 20 file.txt    # First 20 lines
tail -n 20 file.txt    # Last 20 lines
tail -f logfile.log    # Follow file in real-time

# File manipulation
cp source dest         # Copy file
cp -r dir1 dir2        # Copy directory recursively
mv old new             # Move/rename file
rm file.txt            # Remove file
rm -rf directory       # Remove directory forcefully
mkdir -p dir/subdir    # Create nested directories
touch file.txt         # Create empty file

# File search
find /path -name "*.log"              # Find by name
find /path -type f -size +100M        # Find files >100MB
find /path -mtime -7                  # Modified in last 7 days
find /path -user john                 # Find by user
locate filename                       # Fast filename search
which command                         # Show command path
whereis command                       # Show binary/source/man location
```

### Text Processing

```bash
# grep - Search text patterns
grep "pattern" file.txt
grep -r "pattern" /path          # Recursive search
grep -i "pattern" file.txt       # Case insensitive
grep -v "pattern" file.txt       # Invert match
grep -c "pattern" file.txt       # Count matches
grep -n "pattern" file.txt       # Show line numbers

# sed - Stream editor
sed 's/old/new/g' file.txt       # Replace text
sed -i 's/old/new/g' file.txt    # Edit in-place
sed -n '10,20p' file.txt         # Print lines 10-20

# awk - Text processing
awk '{print $1, $3}' file.txt    # Print columns 1 and 3
awk '/pattern/ {print $0}' file  # Print matching lines
awk -F: '{print $1}' /etc/passwd # Use : as delimiter

# cut - Extract sections
cut -d: -f1 /etc/passwd          # Extract first field
cut -c1-10 file.txt              # Extract characters 1-10

# sort and uniq
sort file.txt                    # Sort lines
sort -n file.txt                 # Numeric sort
sort -r file.txt                 # Reverse sort
uniq file.txt                    # Remove duplicates
sort file.txt | uniq -c          # Count duplicates
```

### File Compression

```bash
# tar - Archive
tar -cvf archive.tar files/      # Create archive
tar -xvf archive.tar             # Extract archive
tar -czvf archive.tar.gz files/  # Create gzip compressed
tar -xzvf archive.tar.gz         # Extract gzip
tar -cjvf archive.tar.bz2 files/ # Create bzip2 compressed

# gzip/gunzip
gzip file.txt                    # Compress file
gunzip file.txt.gz               # Decompress file

# zip/unzip
zip archive.zip files/*          # Create zip
unzip archive.zip                # Extract zip
```

### System Information

```bash
# System details
uname -a                         # System information
hostname                         # System hostname
uptime                           # System uptime
date                             # Current date/time
cal                              # Calendar
whoami                           # Current user
id                               # User ID and groups

# Resource monitoring
top                              # Real-time processes
htop                             # Enhanced process viewer
ps aux                           # All running processes
ps -ef                           # Full format listing
df -h                            # Disk usage
du -sh /path                     # Directory size
free -h                          # Memory usage
vmstat                           # Virtual memory stats
iostat                           # I/O statistics
```

---

## Process Management

### Process Lifecycle

```mermaid
graph LR
    A[Created] --> B[Ready]
    B --> C[Running]
    C --> D[Waiting/Blocked]
    D --> B
    C --> E[Zombie]
    E --> F[Terminated]
    C --> F
```

### Process Commands

```bash
# View processes
ps aux                           # All processes
ps -ef                           # Full format
ps -u username                   # User processes
pstree                           # Process tree
pgrep process_name               # Find process by name

# Process control
kill PID                         # Terminate process (SIGTERM)
kill -9 PID                      # Force kill (SIGKILL)
killall process_name             # Kill all instances
pkill -u username                # Kill user processes

# Background/Foreground
command &                        # Run in background
jobs                             # List background jobs
fg %1                            # Bring job 1 to foreground
bg %1                            # Continue job 1 in background
Ctrl+Z                           # Suspend current process
nohup command &                  # Run immune to hangups

# Priority management
nice -n 10 command               # Start with priority
renice -n 5 -p PID               # Change priority
```

### Process Signals

| Signal | Number | Description |
|--------|--------|-------------|
| SIGHUP | 1 | Hangup - reload configuration |
| SIGINT | 2 | Interrupt (Ctrl+C) |
| SIGQUIT | 3 | Quit and core dump |
| SIGKILL | 9 | Force kill (cannot be caught) |
| SIGTERM | 15 | Graceful termination (default) |
| SIGSTOP | 19 | Stop process |
| SIGCONT | 18 | Continue stopped process |

### Process States

**R** - Running or runnable
**S** - Sleeping (waiting for event)
**D** - Uninterruptible sleep (I/O)
**Z** - Zombie (terminated, waiting for parent)
**T** - Stopped (by signal or debugger)

---

## Shell Scripting

### BASH Basics

**Shebang Line**
```bash
#!/bin/bash
```

### Variables

```bash
# Variable assignment (no spaces around =)
NAME="John"
AGE=30
READONLY_VAR="constant"
readonly READONLY_VAR

# Variable usage
echo $NAME
echo ${NAME}

# Command substitution
CURRENT_DATE=$(date)
FILES=`ls -l`

# Environment variables
export PATH=$PATH:/new/path
echo $HOME
echo $USER
echo $SHELL
```

### Conditional Statements

```bash
# If-else
if [ $AGE -gt 18 ]; then
    echo "Adult"
elif [ $AGE -eq 18 ]; then
    echo "Just turned adult"
else
    echo "Minor"
fi

# File tests
if [ -f /path/file ]; then
    echo "File exists"
fi

if [ -d /path/directory ]; then
    echo "Directory exists"
fi

if [ -r file.txt ]; then
    echo "File is readable"
fi

# String comparison
if [ "$NAME" = "John" ]; then
    echo "Hello John"
fi

if [ -z "$VAR" ]; then
    echo "Variable is empty"
fi
```

### Loops

```bash
# For loop
for i in 1 2 3 4 5; do
    echo "Number: $i"
done

for file in *.txt; do
    echo "Processing $file"
done

for ((i=1; i<=10; i++)); do
    echo $i
done

# While loop
counter=1
while [ $counter -le 5 ]; do
    echo $counter
    ((counter++))
done

# Until loop
until [ $counter -gt 5 ]; do
    echo $counter
    ((counter++))
done
```

### Functions

```bash
# Function definition
function greet() {
    echo "Hello, $1!"
}

# Alternative syntax
greet() {
    local name=$1
    echo "Hello, $name!"
}

# Function call
greet "John"

# Return value
add() {
    local sum=$(($1 + $2))
    echo $sum
}

result=$(add 5 3)
echo "Sum: $result"
```

### Script Arguments

```bash
#!/bin/bash
# $0 - Script name
# $1, $2, ... - Arguments
# $# - Number of arguments
# $@ - All arguments
# $? - Exit status of last command

echo "Script name: $0"
echo "First argument: $1"
echo "Number of arguments: $#"
echo "All arguments: $@"
```

### Error Handling

```bash
# Exit on error
set -e

# Exit on undefined variable
set -u

# Check command success
if ! command; then
    echo "Command failed"
    exit 1
fi

# Trap signals
trap "echo 'Script interrupted'; exit" INT TERM
```

---

## Networking

### Network Configuration

```mermaid
graph TB
    A[Network Stack] --> B[Physical Layer]
    A --> C[Data Link Layer]
    A --> D[Network Layer - IP]
    A --> E[Transport Layer - TCP/UDP]
    A --> F[Application Layer]
```

### Network Commands

```bash
# Network interfaces
ifconfig                         # Display network config (deprecated)
ip addr show                     # Show IP addresses
ip link show                     # Show network interfaces
ip route show                    # Show routing table

# Network connectivity
ping hostname                    # Test connectivity
ping -c 4 8.8.8.8               # Ping 4 times
traceroute hostname              # Trace route to host
mtr hostname                     # Network diagnostic tool

# DNS
nslookup domain.com              # DNS lookup
dig domain.com                   # DNS query tool
host domain.com                  # DNS lookup

# Port and connections
netstat -tuln                    # Listening ports
netstat -an | grep LISTEN        # All listening services
ss -tuln                         # Socket statistics (modern)
lsof -i :80                      # Process using port 80

# Network testing
telnet hostname port             # Test port connectivity
nc -zv hostname port             # Netcat port scan
curl -I https://example.com      # HTTP headers
wget https://example.com/file    # Download file

# Network configuration files
/etc/hosts                       # Static hostname to IP mapping
/etc/resolv.conf                 # DNS resolver config
/etc/network/interfaces          # Network interface config (Debian)
/etc/sysconfig/network-scripts/  # Network scripts (RHEL)
```

### SSH

```bash
# SSH connection
ssh user@hostname
ssh -p 2222 user@hostname        # Custom port
ssh -i keyfile user@hostname     # Use key file

# SSH key generation
ssh-keygen -t rsa -b 4096
ssh-keygen -t ed25519

# Copy SSH key
ssh-copy-id user@hostname

# SSH config (~/.ssh/config)
Host myserver
    HostName 192.168.1.100
    User admin
    Port 2222
    IdentityFile ~/.ssh/mykey

# SSH tunneling
ssh -L 8080:localhost:80 user@host    # Local port forward
ssh -R 8080:localhost:80 user@host    # Remote port forward
ssh -D 1080 user@host                 # SOCKS proxy
```

### Firewall - iptables

```bash
# View rules
iptables -L -n -v

# Allow incoming SSH
iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Allow incoming HTTP/HTTPS
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Block specific IP
iptables -A INPUT -s 192.168.1.100 -j DROP

# Save rules
iptables-save > /etc/iptables/rules.v4

# Restore rules
iptables-restore < /etc/iptables/rules.v4
```

---

## System Administration

### User Management

```bash
# User operations
useradd username                 # Create user
useradd -m -s /bin/bash username # Create with home dir and shell
passwd username                  # Set password
usermod -aG sudo username        # Add to sudo group
userdel username                 # Delete user
userdel -r username              # Delete user and home dir

# Group operations
groupadd groupname               # Create group
groupdel groupname               # Delete group
groups username                  # Show user groups
gpasswd -a user group            # Add user to group

# User information
id username                      # User ID and groups
whoami                           # Current user
w                                # Who is logged in
last                             # Last logged in users
lastlog                          # Last login time
```

### Package Management

**Debian/Ubuntu (APT)**
```bash
apt update                       # Update package list
apt upgrade                      # Upgrade packages
apt install package              # Install package
apt remove package               # Remove package
apt autoremove                   # Remove unused packages
apt search keyword               # Search packages
dpkg -i package.deb              # Install .deb file
dpkg -l                          # List installed packages
```

**RHEL/CentOS (YUM/DNF)**
```bash
yum update                       # Update packages
yum install package              # Install package
yum remove package               # Remove package
yum search keyword               # Search packages
rpm -ivh package.rpm             # Install .rpm file
rpm -qa                          # List installed packages
dnf install package              # DNF (newer than YUM)
```

### Service Management (systemd)

```bash
# Service control
systemctl start service          # Start service
systemctl stop service           # Stop service
systemctl restart service        # Restart service
systemctl reload service         # Reload configuration
systemctl status service         # Service status
systemctl enable service         # Enable at boot
systemctl disable service        # Disable at boot

# System control
systemctl reboot                 # Reboot system
systemctl poweroff               # Power off
systemctl list-units             # List all units
systemctl list-unit-files        # List unit files

# Logs
journalctl                       # View all logs
journalctl -u service            # Service logs
journalctl -f                    # Follow logs
journalctl --since "1 hour ago"  # Recent logs
```

### Cron Jobs

```bash
# Cron format
# * * * * * command
# | | | | |
# | | | | +----- Day of week (0-7, Sunday = 0 or 7)
# | | | +------- Month (1-12)
# | | +--------- Day of month (1-31)
# | +----------- Hour (0-23)
# +------------- Minute (0-59)

# Edit crontab
crontab -e                       # Edit user crontab
crontab -l                       # List crontab entries
crontab -r                       # Remove crontab

# Examples
0 2 * * * /path/script.sh        # Daily at 2 AM
*/15 * * * * command             # Every 15 minutes
0 0 * * 0 command                # Weekly on Sunday
0 0 1 * * command                # Monthly on 1st
@reboot command                  # At system boot
```

### Log Files

```bash
# Important log locations
/var/log/syslog                  # System log (Debian)
/var/log/messages                # System log (RHEL)
/var/log/auth.log                # Authentication log
/var/log/kern.log                # Kernel log
/var/log/apache2/                # Apache logs
/var/log/nginx/                  # Nginx logs

# Log viewing
tail -f /var/log/syslog          # Follow system log
grep -i error /var/log/syslog    # Search for errors
journalctl -xe                   # Recent systemd logs
dmesg                            # Kernel ring buffer
```

---

## Security

### Security Best Practices

```mermaid
graph TB
    A[Linux Security] --> B[User Security]
    A --> C[Network Security]
    A --> D[File Security]
    A --> E[System Security]
    
    B --> B1[Strong passwords]
    B --> B2[Principle of least privilege]
    B --> B3[Disable root login]
    
    C --> C1[Firewall configuration]
    C --> C2[SSH hardening]
    C --> C3[Port management]
    
    D --> D1[File permissions]
    D --> D2[Encryption]
    D --> D3[Regular backups]
    
    E --> E1[Keep system updated]
    E --> E2[Disable unused services]
    E --> E3[Security auditing]
```

### SSH Hardening

```bash
# /etc/ssh/sshd_config
PermitRootLogin no               # Disable root login
PasswordAuthentication no        # Use keys only
Port 2222                        # Non-standard port
AllowUsers user1 user2           # Limit allowed users
MaxAuthTries 3                   # Limit auth attempts
ClientAliveInterval 300          # Timeout idle sessions
```

### File Security

```bash
# Find files with SUID/SGID
find / -perm /6000 -type f

# Find world-writable files
find / -perm -002 -type f

# Find files without owner
find / -nouser -o -nogroup

# Secure important files
chmod 600 ~/.ssh/id_rsa          # SSH private key
chmod 644 ~/.ssh/id_rsa.pub      # SSH public key
chmod 700 ~/.ssh                 # SSH directory
chmod 600 /etc/shadow            # Shadow password file
```

### SELinux

```bash
# SELinux status
getenforce                       # Current mode
sestatus                         # Detailed status

# SELinux modes
setenforce 0                     # Set to permissive
setenforce 1                     # Set to enforcing

# SELinux contexts
ls -Z file                       # View file context
ps -Z                            # View process context
chcon -t type file               # Change context
restorecon -R /path              # Restore default context
```

### Sudo Configuration

```bash
# Edit sudoers
visudo                           # Safe sudo config edit

# Sudoers examples
user ALL=(ALL:ALL) ALL           # Full sudo access
user ALL=(ALL) NOPASSWD: ALL     # No password required
%admin ALL=(ALL) ALL             # Group access
user ALL=(ALL) /usr/bin/systemctl # Specific command
```

---

## Performance Tuning

### System Monitoring

```bash
# CPU monitoring
top                              # Real-time processes
htop                             # Enhanced top
mpstat                           # CPU statistics
sar -u 1 10                      # CPU usage (10 samples)

# Memory monitoring
free -h                          # Memory usage
vmstat 1                         # Virtual memory stats
sar -r 1 10                      # Memory stats

# Disk I/O
iostat -x 1                      # Extended I/O stats
iotop                            # I/O by process
sar -d 1 10                      # Disk stats

# Network monitoring
iftop                            # Network bandwidth
nethogs                          # Bandwidth by process
sar -n DEV 1 10                  # Network stats
```

### Performance Analysis

```bash
# Load average
uptime                           # System load
cat /proc/loadavg                # Load average values

# Process analysis
strace -p PID                    # Trace system calls
lsof -p PID                      # Open files by process
pmap -x PID                      # Process memory map

# Disk usage
df -h                            # Filesystem usage
du -sh /*                        # Directory sizes
ncdu /path                       # Interactive disk usage
```

### Swap Management

```bash
# View swap
swapon --show                    # Show swap devices
free -h                          # Memory and swap

# Create swap file
dd if=/dev/zero of=/swapfile bs=1G count=2
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile

# Make permanent (add to /etc/fstab)
/swapfile none swap sw 0 0

# Swappiness (0-100, lower = less swap)
sysctl vm.swappiness=10
echo "vm.swappiness=10" >> /etc/sysctl.conf
```

### LVM (Logical Volume Manager)

```mermaid
graph TB
    A[Physical Disks] --> B[Physical Volumes PV]
    B --> C[Volume Groups VG]
    C --> D[Logical Volumes LV]
    D --> E[File Systems]
```

```bash
# LVM commands
pvdisplay                        # Show physical volumes
vgdisplay                        # Show volume groups
lvdisplay                        # Show logical volumes

# Extend logical volume
lvextend -L +10G /dev/vg/lv      # Add 10GB
resize2fs /dev/vg/lv             # Resize filesystem (ext4)
xfs_growfs /mount/point          # Resize filesystem (xfs)

# Create snapshot
lvcreate -L 5G -s -n snap /dev/vg/lv
```

---

## Advanced Topics

### Boot Process

```mermaid
graph TB
    A[BIOS/UEFI] --> B[Bootloader GRUB]
    B --> C[Kernel Loading]
    C --> D[initramfs]
    D --> E[systemd/init]
    E --> F[System Services]
    F --> G[Login Prompt]
```

**Boot Sequence**
1. BIOS/UEFI - Hardware initialization
2. GRUB - Boot loader
3. Kernel - Linux kernel loads
4. initramfs - Initial RAM filesystem
5. systemd - System and service manager
6. Services - System services start
7. Login - User login available

### Runlevels/Targets (systemd)

| Runlevel | Target | Description |
|----------|--------|-------------|
| 0 | poweroff.target | Shutdown |
| 1 | rescue.target | Single user mode |
| 2 | multi-user.target | Multi-user (no GUI) |
| 3 | multi-user.target | Multi-user (no GUI) |
| 4 | multi-user.target | Unused |
| 5 | graphical.target | Multi-user with GUI |
| 6 | reboot.target | Reboot |

```bash
# Change target
systemctl isolate multi-user.target
systemctl isolate graphical.target

# Default target
systemctl get-default
systemctl set-default multi-user.target
```

### Kernel Tuning

```bash
# View kernel parameters
sysctl -a

# Temporary change
sysctl -w net.ipv4.ip_forward=1

# Permanent change (/etc/sysctl.conf)
net.ipv4.ip_forward = 1
net.core.somaxconn = 1024
vm.swappiness = 10
fs.file-max = 65536

# Apply changes
sysctl -p
```

---

## Quick Command Reference

### File Operations Cheat Sheet
```bash
ls -lah                # List all files with details
cp -r src dst          # Copy directory recursively
mv old new             # Move/rename
rm -rf dir             # Remove directory forcefully
find . -name "*.log"   # Find files by pattern
grep -r "text" .       # Search text recursively
tar -czf arch.tar.gz . # Create compressed archive
```

### System Admin Cheat Sheet
```bash
systemctl status srv   # Check service status
journalctl -fu srv     # Follow service logs
ps aux | grep proc     # Find process
kill -9 PID            # Force kill process
df -h                  # Disk usage
free -h                # Memory usage
top                    # Process monitor
netstat -tuln          # Network connections
```

### Network Cheat Sheet
```bash
ip addr                # Show IP addresses
ping host              # Test connectivity
ssh user@host          # SSH connection
scp file user@host:~   # Secure copy
curl https://url       # HTTP request
wget https://url       # Download file
netstat -an            # Network statistics
```

---

## Interview Tips

### Common Scenarios

**Troubleshooting High CPU Usage**
1. Use `top` or `htop` to identify process
2. Check with `ps aux | grep process`
3. Analyze with `strace -p PID`
4. Review logs in `/var/log/`
5. Check cron jobs if periodic

**Troubleshooting Disk Full**
1. Check usage: `df -h`
2. Find large files: `du -sh /* | sort -rh | head -10`
3. Check for deleted but open files: `lsof | grep deleted`
4. Clean logs: `/var/log/`
5. Clear package cache: `apt clean` or `yum clean all`

**Troubleshooting Network Issues**
1. Check interface: `ip addr`
2. Test connectivity: `ping 8.8.8.8`
3. Check DNS: `nslookup google.com`
4. Review routing: `ip route`
5. Check firewall: `iptables -L`
6. Examine logs: `/var/log/syslog`

**Password Recovery**
1. Reboot into GRUB
2. Edit boot parameters (add `init=/bin/bash`)
3. Mount root as read-write: `mount -o remount,rw /`
4. Change password: `passwd`
5. Sync and reboot: `sync; reboot -f`