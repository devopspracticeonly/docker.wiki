Worked for 1m 5s

### Linux – Complete DevOps and SRE Engineering Handbook

Level: Beginner to Advanced Target experience: 4–8 years Focus: Linux Administration, DevOps, Cloud Engineering, SRE and Production Troubleshooting Practice environment: Windows WSL, Ubuntu, Amazon Linux, AWS EC2, Docker and Kubernetes

### Table of contents

| Chapter | Topic                                    |
| ------- | ---------------------------------------- |
| 1       | Linux fundamentals                       |
| 2       | Linux architecture and internal working  |
| 3       | Linux boot process                       |
| 4       | Linux filesystem architecture            |
| 5       | File and directory management            |
| 6       | Users, groups and permissions            |
| 7       | Process management                       |
| 8       | CPU and memory management                |
| 9       | Disk, partitions, LVM and storage        |
| 10      | Complete Linux networking                |
| 11      | Package management                       |
| 12      | Systemd and service management           |
| 13      | Linux logs and log management            |
| 14      | Cron jobs and task scheduling            |
| 15      | Shell scripting and automation           |
| 16      | Linux security                           |
| 17      | Installation and configuration           |
| 18      | Advanced Linux concepts                  |
| 19      | Production server administration         |
| 20      | Monitoring and observability             |
| 21      | 20 production troubleshooting incidents  |
| 22      | 10 practical hands-on labs               |
| 23      | Integration with DevOps tools            |
| 24      | 110 interview questions and answers      |
| 25      | Best practices and technology comparison |
| 26      | Command cheat sheet and revision notes   |
| 27      | Learning roadmap                         |

### Chapter 1: Linux fundamentals

### 1.1 What is Linux?

Linux is an open-source operating system kernel. Linux distributions combine this kernel with system utilities, package managers, shells and other software to provide a complete operating system.

Linux is widely used for cloud infrastructure, application servers, containers, networking, databases and enterprise production environments.

### 1.2 Why is Linux required in DevOps?

| Requirement               | Linux capability                                   |
| ------------------------- | -------------------------------------------------- |
| Application deployment    | Run application processes and services             |
| Infrastructure automation | Bash, Python and Ansible                           |
| Containerization          | Namespaces, cgroups and filesystem isolation       |
| Kubernetes                | Linux-based container workloads and infrastructure |
| CI/CD                     | Jenkins agents and pipeline execution              |
| Networking                | Routing, DNS, firewall and network diagnostics     |
| Production support        | Process, resource and log management               |
| Cloud computing           | EC2, Azure VMs and Google Compute Engine           |
| Security                  | Permissions, SELinux, AppArmor and SSH             |
| Monitoring                | Prometheus exporters and system metrics            |

### 1.3 Important Linux distributions

Ubuntu

Cloud servers, development, DevOps labs

APT

Debian

Red Hat Enterprise Linux

Enterprise production environments

DNF / YUM

Red Hat

Amazon Linux

AWS EC2 workloads

DNF for AL2023

RPM-based

Debian

Stable server environments

APT

Debian

Rocky Linux

Enterprise server environments

DNF

RHEL-compatible

Alpine Linux

Minimal container images

APK

Alpine

SUSE Linux Enterprise

Enterprise workloads, including SAP

Zypper

SUSE

Check which Linux distribution you are using:

```bash
cat /etc/os-release
```

Check kernel version:

```bash
uname -r
```

Check CPU architecture:

```bash
uname -m
```

### 1.4 Advantages and disadvantages

| Advantages                        | Disadvantages                                |
| --------------------------------- | -------------------------------------------- |
| Open-source ecosystem             | Initial learning curve                       |
| Highly customizable               | Distribution-specific differences            |
| Strong automation capabilities    | Command-line knowledge required              |
| Efficient server resource usage   | Some commercial software has limited support |
| Excellent container support       | Incorrect commands can cause serious outages |
| Extensive networking capabilities | Requires regular patching and maintenance    |

### Chapter 2: Linux architecture and internal working

### 2.1 Complete Linux architecture

### 2.2 Linux components and responsibilities

| Component          | Responsibility                                                   |
| ------------------ | ---------------------------------------------------------------- |
| Kernel             | Manages system resources and hardware                            |
| Shell              | Interprets user commands                                         |
| System libraries   | Provide reusable functions to applications                       |
| System calls       | Allow applications to request kernel services                    |
| Process scheduler  | Determines which tasks execute on CPUs                           |
| Memory manager     | Manages RAM and virtual memory                                   |
| Virtual filesystem | Provides common filesystem interfaces                            |
| Network stack      | Processes network packets                                        |
| Device drivers     | Communicate with hardware                                        |
| systemd            | Manages system initialization and services on many distributions |
| Bootloader         | Loads the kernel                                                 |
| Package manager    | Installs and manages software                                    |

### 2.3 User space vs kernel space

| User space                                | Kernel space                                |
| ----------------------------------------- | ------------------------------------------- |
| Runs applications                         | Runs privileged kernel code                 |
| Restricted hardware access                | Manages hardware and devices                |
| Application failure is generally isolated | Kernel failure can affect the entire server |
| Nginx, Bash, Java, Python                 | Scheduling, memory management, drivers      |

Applications cannot normally access physical hardware directly. They request kernel services through system calls.

### 2.4 What happens when you execute a Linux command?

Example:

```bash
cat /etc/hostname
```

1

Bash shell

Parses the command and arguments

2

Executable lookup

Finds cat using the PATH variable

3

Process creation

Starts the program through normal process execution mechanisms

4

System call

Program requests access to the file

5

Kernel

Checks permissions and resolves filesystem access

6

Page cache or storage

Returns the requested file data

7

Standard output

Displays the hostname in your terminal

### 2.5 Important Linux system calls

| System call   | Purpose                                           |
| ------------- | ------------------------------------------------- |
| fork()        | Create a child process                            |
| clone()       | Create tasks with configurable resource sharing   |
| execve()      | Replace a process program with another executable |
| openat()      | Open a file                                       |
| read()        | Read data                                         |
| write()       | Write data                                        |
| close()       | Close a file descriptor                           |
| socket()      | Create a network communication endpoint           |
| connect()     | Initiate a connection                             |
| accept()      | Accept an incoming connection                     |
| mmap()        | Map memory                                        |
| wait() family | Wait for child process state changes              |
| kill()        | Send a signal                                     |

Trace system calls:

```bash
strace -c cat /etc/hostname
```

`strace` may need to be installed separately. It is useful for diagnosing applications that fail due to missing files, permissions or connection problems.

### Chapter 3: Linux boot process

### 3.1 Complete boot flow

Power ON

Server starts

BIOS / UEFI

Initializes hardware and selects boot device

Bootloader — GRUB

Loads Linux kernel and initramfs

Linux kernel

Initializes memory, CPUs and drivers

initramfs

Prepares access to the real root filesystem

systemd / PID 1

Initializes userspace and service dependencies

System services

Starts networking, SSH and application services

Login / application ready

Server becomes operational

This is a typical modern Linux server boot sequence. Specific bootloaders and initialization systems can differ.

### 3.2 Important boot-related files

| File or directory   | Purpose                                 |
| ------------------- | --------------------------------------- |
| /boot               | Kernel and boot-related files           |
| /boot/efi           | Common EFI system partition mount point |
| /etc/default/grub   | GRUB configuration defaults             |
| /etc/fstab          | Filesystem mount configuration          |
| /etc/systemd/system | Administrator-managed systemd units     |
| /proc/cmdline       | Kernel boot arguments                   |
| /etc/os-release     | Linux distribution information          |

### 3.3 Systemd targets and traditional runlevels

| Traditional runlevel | Typical systemd equivalent |
| -------------------- | -------------------------- |
| 0                    | poweroff.target            |
| 1                    | rescue.target              |
| 3                    | multi-user.target          |
| 5                    | graphical.target           |
| 6                    | reboot.target              |

The mappings are conventional and distribution-dependent.

Check current default target:

```bash
systemctl get-default
```

Check boot duration:

```bash
systemd-analyze
systemd-analyze blame
systemd-analyze critical-chain
```

Check previous boot errors:

```bash
journalctl -b -1 -p err
```

Previous boot logs are available only if the relevant journal data has been retained.

### Chapter 4: Linux filesystem architecture

### 4.1 Linux directory structure

Unlike Windows, Linux uses a single hierarchical filesystem starting from the root directory `/`.

### 4.2 Important Linux directories

| Directory | Purpose                                  |
| --------- | ---------------------------------------- |
| /         | Root filesystem                          |
| /bin      | Essential user commands                  |
| /sbin     | System administration commands           |
| /etc      | System configuration                     |
| /var      | Variable application and system data     |
| /var/log  | System and application logs              |
| /home     | Normal user home directories             |
| /root     | Root user's home directory               |
| /tmp      | Temporary files                          |
| /boot     | Kernel and bootloader files              |
| /dev      | Device files                             |
| /proc     | Virtual process and kernel information   |
| /sys      | Virtual kernel and device information    |
| /usr      | Programs, libraries and shared resources |
| /opt      | Optional application software            |
| /mnt      | Temporary filesystem mounting            |
| /media    | Removable storage mounting               |
| /run      | Runtime information                      |
| /lib      | Essential shared libraries               |
| /srv      | Data served by system services           |

Modern distributions may implement `/bin`, `/sbin` and `/lib` as symbolic links into `/usr`.

### 4.3 Important configuration files

| File                 | Purpose                                      |
| -------------------- | -------------------------------------------- |
| /etc/passwd          | Local user information                       |
| /etc/shadow          | Password hashes and password aging           |
| /etc/group           | Local group information                      |
| /etc/gshadow         | Protected group information                  |
| /etc/hosts           | Local hostname-to-IP mappings                |
| /etc/hostname        | System hostname                              |
| /etc/resolv.conf     | DNS resolver configuration                   |
| /etc/fstab           | Persistent filesystem mounts                 |
| /etc/ssh/sshd_config | SSH server configuration                     |
| /etc/sudoers         | Sudo authorization                           |
| /etc/crontab         | System-wide scheduled tasks                  |
| /etc/sysctl.conf     | Kernel parameter configuration               |
| /etc/nsswitch.conf   | Name service lookup configuration            |
| /etc/profile         | System-wide login shell configuration        |
| ~/.bashrc            | User-specific interactive Bash configuration |

### 4.4 Linux file types

Execute:

```bash
ls -l
```

| First character | File type        |
| --------------- | ---------------- |
| -               | Regular file     |
| d               | Directory        |
| l               | Symbolic link    |
| b               | Block device     |
| c               | Character device |
| s               | Socket           |
| p               | Named pipe       |

### 4.5 What is an inode?

An inode is a filesystem data structure that stores file metadata.

It typically contains ownership, permissions, timestamps, file size, link count and references to file data. The filename is stored in a directory entry, not directly in the inode.

Check inode information:

```bash
ls -li app.log
stat app.log
df -i
```

Production importance: A filesystem can have free storage space but still fail to create files because its available inodes are exhausted.

### 4.6 Hard link vs soft link

```bash
touch original.txt

ln original.txt hardlink.txt

ln -s original.txt softlink.txt

ls -li
```

| Hard link                                         | Soft link                                   |
| ------------------------------------------------- | ------------------------------------------- |
| References the same inode                         | References another pathname                 |
| Normally restricted to same filesystem            | Can cross filesystems                       |
| Continues working if original filename is removed | Can become broken if target path is removed |
| Generally cannot link directories                 | Can link directories                        |

### Chapter 5: File and directory management

### 5.1 Fundamental commands

| Command | Purpose                             | Example                 |
| ------- | ----------------------------------- | ----------------------- |
| pwd     | Current directory                   | pwd                     |
| ls      | List files                          | ls -lah                 |
| cd      | Change directory                    | cd /var/log             |
| mkdir   | Create directory                    | mkdir -p app/logs       |
| touch   | Create empty file/update timestamps | touch app.log           |
| cp      | Copy files                          | cp app.conf backup.conf |
| mv      | Move or rename                      | mv old.txt new.txt      |
| rm      | Remove files                        | rm test.txt             |
| rmdir   | Remove empty directory              | rmdir test              |
| cat     | Display file content                | cat app.log             |
| less    | Read large files                    | less app.log            |
| head    | First lines                         | head -n 10 app.log      |
| tail    | Last lines                          | tail -n 100 app.log     |
| wc      | Count lines, words or bytes         | wc -l app.log           |
| stat    | File metadata                       | stat app.log            |
| file    | Identify file content type          | file app.tar.gz         |

### Important `ls` flags

```bash
ls -lah
```

`-l` displays detailed information, `-a` includes hidden files and `-h` displays human-readable sizes.

### 5.2 Searching files using find

Find files larger than 1 GiB:

```bash
find /var -type f -size +1G 2>/dev/null
```

Find files modified within the last seven 24-hour periods:

```bash
find /var/log -type f -mtime -7
```

Find files by name:

```bash
find /opt -type f -name "*.log"
```

Find empty files:

```bash
find /tmp -type f -empty
```

Find files belonging to a particular user:

```bash
find /home -user devops
```

### 5.3 Searching file content using grep

```bash
grep "ERROR" app.log
```

| Flag | Purpose                      |
| ---- | ---------------------------- |
| -i   | Ignore case                  |
| -v   | Exclude matching lines       |
| -n   | Display line numbers         |
| -r   | Recursive search             |
| -c   | Count matching lines         |
| -E   | Extended regular expressions |
| -A   | Lines after match            |
| -B   | Lines before match           |
| -C   | Context around match         |

Find errors while excluding debug lines:

```bash
grep -i "error" app.log | grep -vi "debug"
```

Find errors across application logs:

```bash
grep -rinE "error|exception|timeout" /opt/app/logs
```

### 5.4 Text processing

| Command | Purpose                          | Example                                           |
| ------- | -------------------------------- | ------------------------------------------------- |
| awk     | Column-based text processing     | awk '{print $1}' app.log                          |
| sed     | Text transformation              | sed 's/old/new/g' file.txt                        |
| cut     | Extract fields                   | cut -d: -f1 /etc/passwd                           |
| sort    | Sort lines                       | sort names.txt                                    |
| uniq    | Remove/count adjacent duplicates | sort names.txt \\\| uniq -c                       |
| tr      | Translate characters             | tr 'a-z' 'A-Z'                                    |
| tee     | Write output and display it      | df -h \\\| tee disk.txt                           |
| xargs   | Build command arguments          | find . -name '*.log' -print0 \\\| xargs -0 ls -lh |

Find the most frequent client IP addresses in a conventional Nginx access log:

```bash
awk '{print $1}' /var/log/nginx/access.log |
sort |
uniq -c |
sort -nr |
head -10
```

### 5.5 Input/output redirection

| Operator | Purpose                                   |
| -------- | ----------------------------------------- |
| >        | Overwrite output file                     |
| >>       | Append output                             |
| 2>       | Redirect standard error                   |
| 2>&1     | Redirect error to current standard output |
| <        | Read input from file                      |
| \\\|     | Pass standard output to another command   |
| &&       | Execute next command after success        |
| \\\|\\\| | Execute next command after failure        |

Example:

```bash
./backup.sh > backup.log 2>&1
```

Both normal output and errors are written to `backup.log`.

### 5.6 Compression and archives

Create archive:

```bash
tar -czf backup.tar.gz app/
```

Extract archive:

```bash
tar -xzf backup.tar.gz
```

List archive content:

```bash
tar -tzf backup.tar.gz
```

Copy files efficiently using rsync:

```bash
rsync -avh --progress app/ backup/
```

The trailing slash in `app/` means copy the contents of the directory.

### Chapter 6: Users, groups and permissions

### 6.1 Linux user architecture

### 6.2 User management commands

Create user:

```bash
sudo useradd -m -s /bin/bash devops
```

Set password:

```bash
sudo passwd devops
```

Create group:

```bash
sudo groupadd engineering
```

Add user to group:

```bash
sudo usermod -aG engineering devops
```

Verify:

```bash
id devops
groups devops
getent passwd devops
```

Lock password authentication:

```bash
sudo passwd -l devops
```

Unlock password:

```bash
sudo passwd -u devops
```

Remove user:

```bash
sudo userdel devops
```

`userdel -r` additionally removes the user's home directory and mail spool. Review backups and file ownership before deleting production users.

Important: Locking a password does not necessarily prevent access using an existing SSH key.

### 6.3 Understanding `/etc/passwd`

Example:

```text
devops:x:1001:1001:DevOps User:/home/devops:/bin/bash
```

| Field                | Value        |
| -------------------- | ------------ |
| Username             | devops       |
| Password placeholder | x            |
| UID                  | 1001         |
| Primary GID          | 1001         |
| Description          | DevOps User  |
| Home directory       | /home/devops |
| Login shell          | /bin/bash    |

If a user is accidentally deleted, check `/etc/passwd-`, `/etc/shadow-`, `/etc/group-` and system backups where available.

Restoring the original UID and GID is important because Linux file ownership is associated with numeric IDs.

### 6.4 Linux permissions

Example:

```text
-rwxr-xr--
```

| Permission  | Numeric value |
| ----------- | ------------- |
| Read — r    | 4             |
| Write — w   | 2             |
| Execute — x | 1             |

### 6.5 Interactive Linux permission calculator

Owner

Read

Write

Execute

### 7

Group

Read

Write

Execute

### 5

Others

Read

Write

Execute

### 4

Symbolic permission

### rwxr-xr--

Numeric

### 754

chmod 754 app.sh

 Copy command

### 6.6 Important permission commands

```bash
chmod 755 app.sh
chmod u+x app.sh
chmod g+w app.conf
chmod o-r app.conf
sudo chown devops:engineering app.conf
sudo chgrp engineering app.conf
```

| Permission | Meaning                                |
| ---------- | -------------------------------------- |
| 644        | Owner read/write, everyone else read   |
| 600        | Owner read/write only                  |
| 755        | Owner full, others read/execute        |
| 700        | Owner full access only                 |
| 750        | Owner full, group read/execute         |
| 777        | Everyone full access — generally avoid |

For directories, read allows listing names, write allows modifying directory entries, and execute allows traversing the directory.

### 6.7 Special permissions

| Permission | Numeric prefix | Purpose                                                                  |
| ---------- | -------------- | ------------------------------------------------------------------------ |
| SUID       | 4              | Executable runs with file owner's effective UID, subject to restrictions |
| SGID       | 2              | Executable uses file group; directories support group inheritance        |
| Sticky bit | 1              | Restricts deletion or renaming in shared directories                     |

Example shared directory:

```bash
sudo chmod 2775 /opt/team
```

New files generally inherit the directory's group.

Find SUID files for a security audit:

```bash
sudo find / -xdev -type f -perm -4000 2>/dev/null
```

### 6.8 ACL and umask

ACLs provide more granular permissions than standard owner, group and others.

```bash
setfacl -m u:devops:rw app.conf
getfacl app.conf
```

Check default permission mask:

```bash
umask
```

Typical mask `022` results in newly created regular files having `644` and directories having `755`, assuming the application requests the usual initial permissions and no overriding default ACL applies.

### Chapter 7: Process management

### 7.1 What is a process?

A process is an executing instance of a program with its own PID, memory mappings, resources and execution state.

| Term   | Meaning                         |
| ------ | ------------------------------- |
| PID    | Process ID                      |
| PPID   | Parent process ID               |
| UID    | User identity                   |
| Thread | Execution unit within a process |
| Daemon | Background service process      |
| PID 1  | Initial userspace process       |

### 7.2 Process lifecycle

### 7.3 Linux process states

| State | Meaning                                      |
| ----- | -------------------------------------------- |
| R     | Running or runnable                          |
| S     | Interruptible sleep                          |
| D     | Uninterruptible sleep, often waiting for I/O |
| T     | Stopped                                      |
| Z     | Zombie                                       |
| I     | Idle kernel thread on supported systems      |

### 7.4 Important process commands

```bash
ps aux
ps -ef
pstree -p
top
pgrep -a nginx
pidof nginx
```

Find top CPU-consuming processes:

```bash
ps -eo pid,ppid,user,%cpu,%mem,comm --sort=-%cpu | head
```

Find top memory-consuming processes:

```bash
ps -eo pid,user,%mem,rss,comm --sort=-rss | head
```

### 7.5 Process signals

| Signal  | Number                     | Purpose                      |
| ------- | -------------------------- | ---------------------------- |
| SIGHUP  | 1                          | Often reload configuration   |
| SIGINT  | 2                          | Interrupt process            |
| SIGKILL | 9                          | Force termination            |
| SIGTERM | 15                         | Request graceful termination |
| SIGSTOP | 19 on common architectures | Suspend process              |
| SIGCONT | 18 on common architectures | Resume process               |

Graceful termination:

```bash
kill -TERM 1234
```

Force termination:

```bash
kill -KILL 1234
```

Always identify the correct process and try the application's approved graceful shutdown mechanism first.

### 7.6 Zombie vs orphan process

| Zombie                                           | Orphan                          |
| ------------------------------------------------ | ------------------------------- |
| Process has exited                               | Process may still be running    |
| Parent has not collected exit status             | Original parent has exited      |
| Appears as Z in ps                               | Adopted by PID 1 or a subreaper |
| Cannot be resolved by killing the exited process | May continue normal execution   |

Find zombies:

```bash
ps -eo pid,ppid,stat,comm | awk '$3 ~ /^Z/'
```

### 7.7 Process priority

```bash
nice -n 10 ./batch-job.sh
renice 5 -p 1234
```

Typical nice values range from -20 to 19. Lower values represent higher scheduling priority for normal scheduling classes.

### Chapter 8: CPU and memory management

### 8.1 CPU utilization

Execute:

```bash
top
uptime
nproc
lscpu
mpstat -P ALL 1
```

`mpstat` is normally provided by the sysstat package.

### Understanding CPU metrics

| Metric | Meaning                                                 |
| ------ | ------------------------------------------------------- |
| us     | User-space processing                                   |
| sy     | Kernel processing                                       |
| ni     | Niced user processes                                    |
| id     | Idle CPU                                                |
| wa     | I/O wait accounting                                     |
| hi     | Hardware interrupts                                     |
| si     | Software interrupts                                     |
| st     | CPU time taken by hypervisor scheduling other workloads |

High CPU usage alone does not prove an incident. Correlate it with response time, throughput, saturation and customer impact.

### 8.2 Linux load average

Load average represents average runnable and uninterruptible tasks over 1, 5 and 15 minutes.

### Linux load average calculator

Available CPU cores

24816

Observed load average

8.0

Load per CPU

### 2.00

Relative load

### Above CPU count

Load is not the same as CPU utilization. High load can also result from blocked tasks waiting for I/O.

### 8.3 Linux memory architecture

### 8.4 Understanding `free -h`

```bash
free -h
```

Illustrative output:

```text
         total  used  free  shared  buff/cache  available
Mem:      7.7G  2.0G  1.1G    100M        4.6G       5.3G
Swap:     2.0G    0B  2.0G
```

| Field      | Meaning                                                      |
| ---------- | ------------------------------------------------------------ |
| total      | Total usable physical memory                                 |
| used       | Memory considered in use; calculation varies by tool version |
| free       | Completely unused memory                                     |
| shared     | Mainly shared memory                                         |
| buff/cache | Buffers and filesystem caches                                |
| available  | Estimated memory available for new applications              |

Always check available memory, not only free memory.

Linux intentionally uses available RAM for filesystem caching to improve performance.

### 8.5 What is swap memory?

Swap provides backing storage for eligible memory pages when the kernel needs to reclaim RAM.

It can reduce immediate memory pressure, but heavy swapping can significantly affect performance.

```bash
swapon --show
free -h
vmstat 1
```

In `vmstat`, sustained activity in `si` and `so` can indicate swapping pressure.

### 8.6 OOM killer

When memory cannot be reclaimed sufficiently to satisfy allocations, the kernel may terminate processes using the Out-of-Memory mechanism.

Check:

```bash
sudo journalctl -k | grep -iE "oom|out of memory|killed process"
```

Inspect process memory:

```bash
cat /proc/1234/status
cat /proc/1234/smaps_rollup
```

### 8.7 Advanced memory concepts

| Concept        | Explanation                                             |
| -------------- | ------------------------------------------------------- |
| Virtual memory | Process-specific virtual address space                  |
| Page cache     | RAM used to cache filesystem data                       |
| Page fault     | Access requiring kernel memory mapping handling         |
| RSS            | Resident physical memory mapped by a process            |
| VSZ            | Total virtual address space size                        |
| PSS            | Proportionally accounts for shared memory               |
| Huge pages     | Larger memory pages                                     |
| NUMA           | Memory access architecture associated with CPU topology |
| Swappiness     | Kernel preference concerning memory reclaim and swap    |
| Memory leak    | Memory growth caused by unreleased allocations          |

### Chapter 9: Disk, partitions, LVM and storage

### 9.1 Complete Linux storage architecture

Physical storage

SSD, HDD, AWS EBS

Block device

/dev/sdb or /dev/nvme1n1

Partition

/dev/sdb1

LVM physical volume — optional

PV

Volume group — optional

VG

Logical volume — optional

LV

Filesystem

ext4 or XFS

Mount point

/data

Application

Reads and writes files

Partitions and LVM are optional. A filesystem can also be created directly on a suitable block device.

### 9.2 Important disk commands

| Command         | Purpose                           |
| --------------- | --------------------------------- |
| lsblk           | List block devices                |
| lsblk -f        | Filesystem and UUID information   |
| df -hT          | Mounted filesystem usage and type |
| df -i           | Inode usage                       |
| du -sh /var/log | Directory size                    |
| fdisk -l        | Partition information             |
| blkid           | Block device identifiers          |
| findmnt         | Mounted filesystem hierarchy      |
| mount           | Mount filesystem                  |
| umount          | Unmount filesystem                |
| iostat -xz 1    | Disk performance                  |
| lsof +L1        | Open files with zero link count   |

### 9.3 Filesystem types

| Filesystem | Typical use                            |
| ---------- | -------------------------------------- |
| ext4       | General-purpose Linux storage          |
| XFS        | Enterprise and large storage workloads |
| Btrfs      | Copy-on-write and snapshot features    |
| NFS        | Shared network filesystem              |
| SMB/CIFS   | Network file sharing                   |
| tmpfs      | Temporary memory-backed filesystem     |
| OverlayFS  | Layered container filesystems          |

XFS supports online growth but does not support shrinking. Ext4 supports growth and can be shrunk offline under appropriate conditions. Red Hat Documentation +1

### 9.4 What is LVM?

Logical Volume Manager provides flexible storage allocation by combining physical storage into volume groups and allocating logical volumes.

Check LVM configuration:

```bash
sudo pvs
sudo vgs
sudo lvs
```

Create an LVM volume on a confirmed empty lab disk:

```bash
sudo pvcreate /dev/sdb
sudo vgcreate app-vg /dev/sdb
sudo lvcreate -L 5G -n app-lv app-vg
sudo mkfs.ext4 /dev/app-vg/app-lv
sudo mkdir -p /data
sudo mount /dev/app-vg/app-lv /data
```

Warning: `pvcreate` and `mkfs` can destroy existing storage metadata or data. Never execute these against an unidentified or production disk.

Extend an existing logical volume and supported filesystem:

```bash
sudo lvextend -r -L +2G /dev/app-vg/app-lv
```

Verify:

```bash
sudo lvs
df -hT /data
```

### 9.5 Persistent mounting using fstab

Example entry in `/etc/fstab`:

```text
UUID=your-filesystem-uuid /data ext4 defaults,nofail 0 2
```

| Field           | Meaning                |
| --------------- | ---------------------- |
| UUID            | Filesystem identifier  |
| /data           | Mount point            |
| ext4            | Filesystem type        |
| defaults,nofail | Mount options          |
| 0               | Dump backup field      |
| 2               | Filesystem check order |

Validate configuration before reboot:

```bash
sudo findmnt --verify
sudo systemctl daemon-reload
```

Then test the intended mount during an approved maintenance window.

### 9.6 AWS EBS disk expansion

Typical EC2 workflow:

* Check current disk, partition and filesystem with `lsblk -f`.

* Create an approved snapshot.

* Increase EBS volume size in AWS.

* Extend the partition if required.

* Extend the filesystem.

* Verify the new capacity.

Example for an ext4 filesystem on the first partition of an NVMe device:

```bash
sudo growpart /dev/nvme0n1 1
sudo resize2fs /dev/nvme0n1p1
df -hT
```

For a mounted XFS filesystem:

```bash
sudo xfs_growfs /
```

Device names are examples. LVM-based systems require additional LVM expansion steps.

### Chapter 10: Complete Linux networking

This is one of the most important chapters for cloud engineers and SREs.

### 10.1 Linux networking architecture

Simplified inbound request flow for traffic destined for a local Linux application.

### 10.2 Networking components

| Component           | Responsibility                                          |
| ------------------- | ------------------------------------------------------- |
| NIC                 | Sends and receives network traffic                      |
| IP address          | Identifies network endpoint                             |
| Subnet mask         | Identifies network prefix                               |
| Default gateway     | Next hop for destinations without a more specific route |
| Routing table       | Determines packet forwarding path                       |
| DNS                 | Resolves domain names                                   |
| ARP                 | Resolves local IPv4 next-hop addresses to MAC addresses |
| NDP                 | IPv6 neighbor discovery                                 |
| TCP                 | Reliable connection-oriented transport                  |
| UDP                 | Connectionless datagram transport                       |
| Firewall            | Allows or denies traffic                                |
| Socket              | Application communication endpoint                      |
| NAT                 | Translates IP addresses or ports                        |
| Connection tracking | Tracks network connection state                         |

### 10.3 How Linux understands where traffic should go

Suppose the server has:

```text
IP:       10.0.2.15
Subnet:   10.0.2.0/24
Gateway:  10.0.2.1
```

Routing table:

```text
default via 10.0.2.1 dev eth0
10.0.2.0/24 dev eth0 scope link src 10.0.2.15
```

The kernel performs a route lookup using the destination IP and applicable routing rules.

* Destination `10.0.2.25`: directly connected subnet.

* Destination `8.8.8.8`: default gateway.

* A more specific route, when available and applicable, takes precedence over the default route.

Check the exact selected route:

```bash
ip route get 8.8.8.8
```

Illustrative output:

```text
8.8.8.8 via 10.0.2.1 dev eth0 src 10.0.2.15
```

### 10.4 DNS resolution flow

Application

Requests example.com

System resolver

Uses configured name lookup sources

nsswitch.conf / hosts

Checks local mapping according to lookup order

DNS resolver

Uses configured DNS service

Recursive DNS server

Obtains answer from cache or DNS hierarchy

Application

Receives IP and initiates connection

Useful DNS commands:

```bash
getent hosts example.com
dig example.com
nslookup example.com
cat /etc/resolv.conf
resolvectl status
```

`resolvectl` applies to systems using systemd-resolved. Applications may also use their own resolver implementations.

### 10.5 TCP three-way handshake

### 10.6 TCP vs UDP

| TCP                          | UDP                                           |
| ---------------------------- | --------------------------------------------- |
| Connection-oriented          | Connectionless                                |
| Reliable ordered byte stream | Datagram-based                                |
| Retransmission mechanism     | No built-in retransmission                    |
| HTTP/1.1, HTTPS, SSH         | Common DNS queries, streaming, QUIC transport |
| Flow and congestion control  | Application may implement its own controls    |

### 10.7 Most important networking commands

| Command          | Purpose                              |
| ---------------- | ------------------------------------ |
| ip addr          | Check interface IP addresses         |
| ip link          | Check network interface status       |
| ip route         | Check routing table                  |
| ip route get IP  | Check route to destination           |
| ip neigh         | Check neighbor table                 |
| ss -lntp         | Check listening TCP ports            |
| ss -lunp         | Check listening UDP ports            |
| ss -s            | Connection statistics                |
| ping -c 4 HOST   | Test ICMP connectivity               |
| curl -v URL      | Test application endpoint            |
| nc -vz HOST PORT | Test TCP port connectivity           |
| dig DOMAIN       | Test DNS                             |
| traceroute HOST  | Investigate network path             |
| mtr HOST         | Investigate path and packet loss     |
| tcpdump          | Capture network packets              |
| ethtool eth0     | Interface and driver information     |
| ip -s link       | Interface error and traffic counters |

Modern replacements for older networking tools:

| Older command | Preferred modern command |
| ------------- | ------------------------ |
| ifconfig      | ip addr                  |
| route         | ip route                 |
| netstat       | ss                       |
| arp           | ip neigh                 |

### 10.8 Check whether a port is open

```bash
sudo ss -lntp
```

Illustrative output:

```text
LISTEN 0 511 0.0.0.0:80  0.0.0.0:* users:(("nginx",pid=1234,fd=6))
```

| Listening address | Meaning                                               |
| ----------------- | ----------------------------------------------------- |
| 127.0.0.1:80      | Local IPv4 access only                                |
| 0.0.0.0:80        | All local IPv4 interfaces                             |
| 10.0.2.15:80      | Specific interface address                            |
| [::]:80           | IPv6 wildcard; IPv4 behavior depends on configuration |

Test remote server connectivity:

```bash
nc -vz 10.0.2.15 80
curl -v http://10.0.2.15
```

### 10.9 Connection timeout vs connection refused

| Connection refused           | Connection timeout                        |
| ---------------------------- | ----------------------------------------- |
| Connection actively rejected | No timely connection response             |
| Service may not be listening | Firewall may be silently dropping traffic |
| Host may send TCP reset      | Routing or network issue possible         |
| Usually returns quickly      | Waits until timeout                       |

These are indications, not guaranteed root causes.

### 10.10 Firewall management

Ubuntu UFW:

```bash
sudo ufw status verbose
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
```

RHEL-style firewalld:

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
```

Inspect nftables:

```bash
sudo nft list ruleset
```

Inspect iptables:

```bash
sudo iptables -L -n -v
```

Only use commands appropriate to the firewall manager active on your system.

When connected remotely, confirm that SSH access remains permitted before enabling or modifying firewall policies.

### 10.11 Packet capture

Capture HTTP traffic on port 80:

```bash
sudo tcpdump -ni any tcp port 80
```

Capture traffic related to a specific host:

```bash
sudo tcpdump -ni any host 10.0.2.15
```

This helps determine whether traffic reaches the Linux server and whether the server responds. Obtain authorization before capturing production traffic because packet contents may contain sensitive information.

### 10.12 AWS EC2 networking troubleshooting flow

Client

DNS / Route 53

Internet Gateway or private network connection

Load balancer, if applicable

Subnet routing and NACL

EC2 security group

Linux network interface

Linux routing and firewall

Listening application socket

Application process

An AWS security group allowing port 80 does not guarantee that Linux is listening on port 80. Similarly, a running Linux application does not guarantee that AWS networking allows external access.

### Chapter 11: Package management

### 11.1 Distribution-specific package managers

| Distribution       | Package manager |
| ------------------ | --------------- |
| Ubuntu / Debian    | apt             |
| RHEL / Rocky Linux | dnf             |
| Amazon Linux 2023  | dnf             |
| Amazon Linux 2     | yum             |
| Alpine Linux       | apk             |
| SUSE               | zypper          |

### 11.2 Ubuntu commands

```bash
sudo apt update
sudo apt install nginx
sudo apt upgrade
sudo apt remove nginx
apt list --installed
apt show nginx
```

### 11.3 Amazon Linux and RHEL commands

```bash
sudo dnf install nginx
sudo dnf check-update
sudo dnf upgrade
sudo dnf remove nginx
dnf list installed
rpm -qa
rpm -qi nginx
```

Amazon Linux 2023 uses versioned repositories. Its operating system update workflow may require selecting a newer release version rather than simply assuming a normal upgrade moves to the newest AL2023 release. Amazon Linux 2023

### 11.4 Production patching process

```text
Review security advisory
        ↓
Identify affected servers
        ↓
Create backup / snapshot
        ↓
Patch non-production
        ↓
Validate application
        ↓
Obtain production approval
        ↓
Patch servers in batches
        ↓
Reboot if required
        ↓
Verify health and monitoring
```

Never automatically update or reboot all production servers simultaneously without an approved strategy.

### Chapter 12: Systemd and service management

### 12.1 What is systemd?

Systemd is a system and service manager used by many modern Linux distributions.

It manages service startup, dependencies, process groups, timers, sockets and system targets.

### 12.2 Important systemctl commands

| Command                             | Purpose                           |
| ----------------------------------- | --------------------------------- |
| systemctl status nginx              | Service status                    |
| sudo systemctl start nginx          | Start service                     |
| sudo systemctl stop nginx           | Stop service                      |
| sudo systemctl restart nginx        | Restart service                   |
| sudo systemctl reload nginx         | Reload configuration if supported |
| sudo systemctl enable nginx         | Configure startup at boot         |
| sudo systemctl disable nginx        | Remove enablement links           |
| systemctl is-active nginx           | Check active state                |
| systemctl is-enabled nginx          | Check enablement                  |
| systemctl --failed                  | List failed units                 |
| systemctl list-units --type=service | List loaded service units         |
| sudo systemctl daemon-reload        | Reload systemd unit definitions   |
| systemctl cat nginx                 | Display effective unit files      |

### 12.3 Start vs enable

| Start                                      | Enable                                         |
| ------------------------------------------ | ---------------------------------------------- |
| Starts service now                         | Configures future automatic activation         |
| Does not necessarily persist across reboot | Does not necessarily start service immediately |

Do both:

```bash
sudo systemctl enable --now nginx
```

### 12.4 Create a custom Linux service

Create an application directory:

```bash
sudo mkdir -p /opt/demoapp
echo "Linux service running" |
sudo tee /opt/demoapp/index.html
```

Create `/etc/systemd/system/demoapp.service`:

```ini
[Unit]
Description=Demo Python HTTP Application
After=network.target

[Service]
Type=simple
User=nobody
WorkingDirectory=/opt/demoapp
ExecStart=/usr/bin/python3 -m http.server 8080 --bind 127.0.0.1
Restart=on-failure
RestartSec=5
MemoryMax=256M
CPUQuota=50%
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

| Configuration    | Meaning                                 |
| ---------------- | --------------------------------------- |
| Description      | Service description                     |
| After            | Startup ordering                        |
| User             | Runtime user                            |
| WorkingDirectory | Application directory                   |
| ExecStart        | Application startup command             |
| Restart          | Restart behavior                        |
| RestartSec       | Delay before restart                    |
| MemoryMax        | Memory limit                            |
| CPUQuota         | CPU quota                               |
| NoNewPrivileges  | Restricts gaining additional privileges |
| PrivateTmp       | Isolates temporary directories          |
| WantedBy         | Enablement target                       |

Deploy:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now demoapp
systemctl status demoapp
curl http://127.0.0.1:8080
```

Expected application response:

```text
Linux service running
```

This Python HTTP server is for training, not public production deployment.

### Chapter 13: Linux logs and log management

### 13.1 Important log locations

| Log                           | Common location           |
| ----------------------------- | ------------------------- |
| System logs on Ubuntu         | /var/log/syslog           |
| System logs on RHEL           | /var/log/messages         |
| Authentication logs on Ubuntu | /var/log/auth.log         |
| Authentication logs on RHEL   | /var/log/secure           |
| Audit logs                    | /var/log/audit/audit.log  |
| Nginx access logs             | /var/log/nginx/access.log |
| Nginx error logs              | /var/log/nginx/error.log  |
| Cloud-init logs               | /var/log/cloud-init.log   |
| Systemd journal               | Access using journalctl   |

Traditional log files may not exist if the corresponding logging service is not installed or configured.

### 13.2 Journalctl commands

```bash
journalctl -u nginx
journalctl -u nginx -f
journalctl -u nginx -n 100
journalctl -u nginx --since "30 minutes ago"
journalctl -p err -b
journalctl -k
journalctl --disk-usage
```

### 13.3 Real-time log monitoring

```bash
tail -f /var/log/nginx/error.log
```

Monitor logs while filtering errors:

```bash
tail -F /var/log/nginx/error.log | grep --line-buffered -i error
```

`tail -F` handles common log rotation and file recreation scenarios better than a simple `tail -f`.

### 13.4 Log rotation

Example for a custom application log in `/etc/logrotate.d/demoapp`:

```text
/var/log/demoapp/app.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
}
```

This rotates logs daily, retains seven rotated versions and compresses older logs.

Applications that hold log files open need an appropriate log reopen procedure, or another supported rotation mechanism.

Test configuration without rotating:

```bash
sudo logrotate -d /etc/logrotate.conf
```

### Chapter 14: Cron jobs and task scheduling

### 14.1 Cron syntax

### Interactive cron expression generator

Minute

Hour

Day of month

Month

Day of week

Command or script

0 8 \* \* \* /opt/scripts/backup.sh

Copy cron expressionUse \* for every value and \*/5 for five-unit intervals where supported. Cron normally uses the server's configured timezone.

### 14.2 Common cron expressions

| Expression  | Schedule                 |
| ----------- | ------------------------ |
| */5 * * * * | Every five minutes       |
| 0 * * * *   | Every hour               |
| 0 8 * * *   | Every day at 8 AM        |
| 0 8 * * 1-5 | Weekdays at 8 AM         |
| 0 0 * * 0   | Sunday at midnight       |
| 0 0 1 * *   | First day of every month |

Manage cron:

```bash
crontab -e
crontab -l
sudo crontab -u devops -l
```

Check cron service:

```bash
systemctl status cron
```

Or on many RPM-based distributions:

```bash
systemctl status crond
```

### 14.3 Why cron jobs fail

Common causes include incorrect PATH, wrong permissions, different environment variables, incorrect timezone, missing interpreter and inactive cron service.

Use absolute paths and redirect output:

```text
0 8 * * * /bin/bash /opt/scripts/backup.sh >> /home/devops/backup.log 2>&1
```

For modern service-managed scheduling, systemd timers are also an important alternative.

```bash
systemctl list-timers --all
```

### Chapter 15: Shell scripting and automation

### 15.1 Shell scripting fundamentals

```bash
#!/usr/bin/env bash

name="DevOps"

echo "Hello, $name"
```

Execute:

```bash
chmod +x script.sh
./script.sh
```

### 15.2 Important shell concepts

| Concept              | Example                  |
| -------------------- | ------------------------ |
| Variable             | name="Linux"             |
| Environment variable | export APP_ENV=prod      |
| Argument             | $1                       |
| All arguments        | "$@"                     |
| Argument count       | $#                       |
| Exit status          | $?                       |
| Current shell PID    | $$                       |
| Command substitution | $(date)                  |
| Condition            | if ... fi                |
| Loop                 | for ... done             |
| Function             | function_name() { ...; } |

### 15.3 Disk utilization monitoring script

```bash
#!/usr/bin/env bash

set -euo pipefail

THRESHOLD=80

df -P | awk -v limit="$THRESHOLD" '
NR > 1 {
    usage = $5
    gsub(/%/, "", usage)

    if (usage >= limit) {
        print "ALERT: " $6 " usage is " usage "%"
        failed = 1
    }
}
END {
    exit failed
}'
```

The script checks filesystem usage and prints an alert for filesystems at or above 80%.

It returns a non-zero status when a threshold is breached, which can be integrated with monitoring or Jenkins.

### 15.4 CPU monitoring script

For a Linux server with sysstat installed:

```bash
#!/usr/bin/env bash

set -euo pipefail

THRESHOLD=80

CPU=$(LC_ALL=C mpstat 1 3 |
    awk '/^Average:/ && $2 == "all" {
        printf "%.0f", 100-$NF
    }')

if [[ -z "$CPU" ]]; then
    echo "Unable to collect CPU metrics"
    exit 2
fi

if (( CPU >= THRESHOLD )); then
    echo "ALERT: CPU utilization ${CPU}%"
    exit 1
else
    echo "CPU utilization normal: ${CPU}%"
fi
```

This estimates non-idle CPU percentage over three sampling intervals. I/O wait and steal time should be investigated separately when diagnosing actual CPU saturation.

### 15.5 Application health-check script

```bash
#!/usr/bin/env bash

URL="http://127.0.0.1:8080/health"

if curl --fail --silent --show-error \
    --max-time 5 "$URL" > /dev/null; then

    echo "$(date -Is) Application healthy"
else
    echo "$(date -Is) Application unavailable"
    exit 1
fi
```

### 15.6 Backup automation script

```bash
#!/usr/bin/env bash

set -euo pipefail

SOURCE="/opt/myapp"
DEST="$HOME/backups"
STAMP=$(date +%F_%H%M%S)

mkdir -p "$DEST"

tar -czf "$DEST/app_${STAMP}.tar.gz" \
    -C "$(dirname "$SOURCE")" \
    "$(basename "$SOURCE")"

tar -tzf "$DEST/app_${STAMP}.tar.gz" > /dev/null

echo "Backup completed successfully"
```

This is a file-level backup. Databases generally require application-consistent backup methods.

### 15.7 Shell scripting best practices

* Quote variables to prevent unexpected word splitting.

* Check command exit codes.

* Use absolute paths in scheduled jobs.

* Use `set -euo pipefail` where appropriate, understanding its exceptions.

* Never hardcode credentials.

* Log actions and errors.

* Validate input before destructive operations.

* Use ShellCheck for static analysis.

* Test scripts in non-production.

### Chapter 16: Linux security

### 16.1 Complete security architecture

Network security

Firewall, security groups and restricted ports

Authentication

SSH keys, identity management and MFA integration

Authorization

Users, groups, sudo and ACLs

Mandatory access control

SELinux or AppArmor

Application security

Non-root services and least privilege

Operating system security

Patching and kernel hardening

Data security

Disk encryption, TLS and protected backups

Auditing

Authentication logs, auditd and security alerts

### 16.2 SSH authentication

Generate SSH key:

```bash
ssh-keygen -t ed25519
```

Copy public key to an authorized server:

```bash
ssh-copy-id devops@server-ip
```

Connect:

```bash
ssh devops@server-ip
```

Using an EC2 key:

```bash
ssh -i my-key.pem ec2-user@server-ip
```

Ubuntu EC2 AMIs commonly use the `ubuntu` username instead of `ec2-user`.

### 16.3 SSH hardening

Example settings:

```text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
```

Validate:

```bash
sudo sshd -t
sudo sshd -T
```

Only disable password authentication after confirming working SSH key access and an alternative recovery method. Keep the existing SSH session open while testing the new configuration.

### 16.4 Sudo management

```bash
sudo visudo
sudo -l
```

Prefer narrowly scoped authorization instead of granting unrestricted sudo access to every user.

Example sudoers rule:

```text
devops ALL=(root) /usr/bin/systemctl status nginx
```

### 16.5 SELinux

SELinux provides mandatory access control beyond traditional Linux permissions.

| Mode       | Behaviour                |
| ---------- | ------------------------ |
| Enforcing  | Enforces security policy |
| Permissive | Logs policy violations   |
| Disabled   | SELinux inactive         |

Commands:

```bash
getenforce
sestatus
ls -Z /var/www/html
sudo ausearch -m AVC -ts recent
```

Restore expected file security contexts:

```bash
sudo restorecon -Rv /var/www/html
```

Do not disable SELinux simply to resolve an application permission issue. Identify and correct the actual security policy or file-context problem.

### 16.6 AppArmor

AppArmor restricts applications using security profiles.

```bash
sudo aa-status
```

Commonly used on Ubuntu environments.

### 16.7 Security auditing commands

| Command              | Purpose                                      |
| -------------------- | -------------------------------------------- |
| last                 | Login history                                |
| lastlog              | Last-login information where supported       |
| who                  | Logged-in users                              |
| w                    | Logged-in users and activities               |
| sudo -l              | Sudo privileges                              |
| ss -lntup            | Listening network services                   |
| getent passwd        | User database                                |
| sudo ausearch -m AVC | SELinux-related audit events                 |
| journalctl -u sshd   | SSH daemon journal on relevant distributions |

### Chapter 17: Linux installation and configuration

### 17.1 Windows laptop using WSL

Open PowerShell as administrator:

```powershell
wsl --install -d Ubuntu
```

Verify:

```powershell
wsl --status
wsl --list --verbose
```

Open Ubuntu:

```powershell
wsl -d Ubuntu
```

Inside Ubuntu:

```bash
cat /etc/os-release
uname -r
sudo apt update
```

Install common administration utilities:

```bash
sudo apt install -y \
curl wget git vim jq \
dnsutils iproute2 netcat-openbsd \
sysstat lsof tree \
acl strace tcpdump traceroute
```

Check whether systemd is active:

```bash
ps -p 1 -o comm=
```

Modern WSL installations can support systemd. Behavior depends on WSL version and distribution configuration.

### 17.2 Amazon Linux EC2 setup

Launch an Amazon Linux 2023 instance with appropriate IAM role, subnet and security group.

Connect using SSH or AWS Systems Manager Session Manager where configured.

```bash
cat /etc/os-release
uname -r
hostnamectl
sudo dnf install -y \
git jq sysstat lsof \
bind-utils tcpdump traceroute
```

Amazon Linux 2023 uses systemd-networkd with AWS-specific network configuration utilities. Avoid assuming that every RHEL-style networking configuration procedure also applies to AL2023. Amazon Linux 2023

### 17.3 Linux server initial configuration checklist

| Area             | Verification                             |
| ---------------- | ---------------------------------------- |
| Hostname         | hostnamectl                              |
| Distribution     | cat /etc/os-release                      |
| Kernel           | uname -r                                 |
| CPU              | lscpu                                    |
| Memory           | free -h                                  |
| Disk             | lsblk, df -hT                            |
| Network          | ip addr, ip route                        |
| Timezone         | timedatectl                              |
| Running services | systemctl --type=service --state=running |
| Failed services  | systemctl --failed                       |
| Firewall         | Distribution-specific firewall tools     |
| SSH              | sshd -t and service status               |
| Monitoring       | Verify exporter and logging agent        |

### Chapter 18: Advanced Linux concepts

### 18.1 `/proc` and `/sys`

These are virtual filesystems that expose kernel and process information.

```bash
cat /proc/cpuinfo
cat /proc/meminfo
cat /proc/loadavg
cat /proc/uptime
cat /proc/self/status
cat /proc/sys/net/ipv4/ip_forward
```

### 18.2 Kernel parameters — sysctl

Read parameters:

```bash
sysctl net.ipv4.ip_forward
sysctl vm.swappiness
sysctl fs.file-max
```

Configuration can be persisted in supported files under `/etc/sysctl.d/`.

Never change kernel settings simply because an online tuning guide recommends them. Evaluate the workload and understand the consequences.

### 18.3 File descriptors

A file descriptor is a process-level identifier for an open resource such as a file, socket or pipe.

| FD  | Purpose         |
| --- | --------------- |
| 0   | Standard input  |
| 1   | Standard output |
| 2   | Standard error  |

Check shell limits:

```bash
ulimit -n
```

Check limits of an existing process:

```bash
cat /proc/1234/limits
```

Check open descriptors:

```bash
sudo ls -l /proc/1234/fd
sudo lsof -p 1234
```

### 18.4 Linux namespaces

| Namespace | Isolation                   |
| --------- | --------------------------- |
| PID       | Processes                   |
| NET       | Network                     |
| MNT       | Mounts                      |
| UTS       | Hostname                    |
| IPC       | Inter-process communication |
| USER      | UID/GID mapping             |
| CGROUP    | Cgroup hierarchy visibility |

Inspect namespaces:

```bash
lsns
ls -l /proc/self/ns
```

Docker and Kubernetes container runtimes use namespaces to isolate workloads.

### 18.5 Control groups — cgroups

Cgroups manage and account for CPU, memory, I/O and other resource consumption.

Check cgroup configuration:

```bash
stat -fc %T /sys/fs/cgroup
cat /proc/self/cgroup
systemd-cgls
systemd-cgtop
```

Cgroup v2 uses a unified hierarchy and provides files for resource control, accounting and pressure monitoring. The Linux Kernel documentation +1

### 18.6 Pressure Stall Information — PSI

PSI provides information about resource contention and time spent waiting for CPU, memory or I/O resources.

```bash
cat /proc/pressure/cpu
cat /proc/pressure/memory
cat /proc/pressure/io
```

PSI is especially useful when resource utilization metrics alone do not explain application slowdown.

Availability depends on kernel configuration. The Linux Kernel documentation

### 18.7 Other advanced topics

| Concept         | Production relevance                                              |
| --------------- | ----------------------------------------------------------------- |
| Kernel modules  | Dynamically extend kernel functionality                           |
| eBPF            | Advanced observability, networking and security                   |
| RAID            | Storage redundancy or performance                                 |
| NFS             | Shared storage across servers                                     |
| iSCSI           | Network-based block storage                                       |
| Huge pages      | Database and memory-intensive workloads                           |
| NUMA            | Large multiprocessor server optimization                          |
| OOM scoring     | Influences OOM victim selection                                   |
| TCP backlog     | Pending connection handling                                       |
| Conntrack       | Stateful network connection tracking                              |
| Ephemeral ports | Temporary outbound connection ports                               |
| SSH tunneling   | Authorized secure connectivity                                    |
| PAM             | Pluggable authentication framework                                |
| NSS             | User, group and hostname lookup                                   |
| Chroot          | Changes apparent root directory, not a complete security boundary |
| SELinux         | Mandatory access control                                          |
| Auditd          | Security-related system auditing                                  |

### Chapter 19: Production Linux server administration

### 19.1 Enterprise AWS Linux architecture

### 19.2 Daily Linux administration responsibilities

| Activity            | What to check                               |
| ------------------- | ------------------------------------------- |
| Server health       | Uptime, availability and failed services    |
| CPU and memory      | Utilization, saturation and pressure        |
| Storage             | Disk usage, inodes and latency              |
| Networking          | Connectivity, DNS, routing and listeners    |
| Security            | Authentication failures and vulnerabilities |
| Patching            | Operating system and kernel updates         |
| Backups             | Backup completion and restore testing       |
| Application support | Logs, service health and dependencies       |
| Automation          | Repetitive operational tasks                |
| Incident management | Detection, recovery, RCA and prevention     |

### 19.3 High availability and disaster recovery

Linux itself does not automatically make an application highly available.

Production HA requires multiple servers, load balancers, application redundancy, health checks and reliable storage.

| Failure                     | Recovery mechanism                           |
| --------------------------- | -------------------------------------------- |
| Process failure             | systemd restart or orchestrator              |
| Server failure              | Auto Scaling Group or replacement server     |
| Disk failure                | Redundant storage or backup restoration      |
| Availability Zone failure   | Multi-AZ deployment                          |
| Application release failure | Rollback                                     |
| Configuration failure       | Version-controlled configuration restoration |
| Data loss                   | Tested database and filesystem backups       |

### Chapter 20: Monitoring and observability

### 20.1 Linux monitoring architecture

Linux servers

Node Exporter / CloudWatch Agent

Prometheus / CloudWatch

Grafana dashboards

Alertmanager / notification service

SRE and operations team

### 20.2 Example Linux production monitoring dashboard

Illustrative server metrics — not live data

CPU utilization

### 87%

Memory utilization

### 65%

Root disk utilization

### 96%

Load average

### 6.42

4 vCPU server

CPU

87%

Memory

65%

Root filesystem

96%

Inodes

40%

Prioritize the disk-space risk while investigating whether CPU and load are affecting application performance.

### 20.3 Important Prometheus metrics and queries

CPU non-idle percentage:

```promql
100 * (
  1 - avg by(instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  )
)
```

Memory utilization based on available memory:

```promql
100 * (
  1 - node_memory_MemAvailable_bytes
      / node_memory_MemTotal_bytes
)
```

Filesystem utilization:

```promql
100 * (
  1 - node_filesystem_avail_bytes
      / node_filesystem_size_bytes
)
```

Inode utilization:

```promql
100 * (
  1 - node_filesystem_files_free
      / node_filesystem_files
)
```

Load average:

```promql
node_load1
```

Network receive rate:

```promql
rate(node_network_receive_bytes_total[5m])
```

Node availability:

```promql
up{job="node"}
```

Production dashboards should filter pseudo-filesystems, unwanted interfaces and other irrelevant metric series.

### 20.4 Example Prometheus alerting rules

```yaml
groups:
  - name: linux-alerts
    rules:
      - alert: HighCPUUsage
        expr: |
          100 * (1 - avg by(instance)
          (rate(node_cpu_seconds_total{mode="idle"}[5m]))) > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU on {{ $labels.instance }}"

      - alert: LinuxNodeDown
        expr: up{job="node"} == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Node exporter unavailable"
```

A failed exporter scrape does not necessarily mean the entire server is down. Confirm using independent health checks.

### 20.5 Example alert thresholds

| Metric             | Warning example    | Critical example      |
| ------------------ | ------------------ | --------------------- |
| CPU                | 80%                | 95%                   |
| Memory             | 80%                | 95%                   |
| Disk               | 80%                | 90%                   |
| Inodes             | 80%                | 90%                   |
| Node availability  | —                  | Sustained unavailable |
| Application errors | SLO-dependent      | SLO-dependent         |
| Disk latency       | Workload-dependent | Workload-dependent    |

These are starting points, not universal industry-mandated thresholds.

### Chapter 21: 20 real-world Linux production incidents

### Standard troubleshooting methodology

1

Detect

Confirm the alert and business impact

2

Investigate

Check metrics, logs and recent changes

3

Identify

Isolate the failing component

4

Fix

Implement the safest approved recovery

5

Verify

Confirm application and infrastructure recovery

6

Prevent

Document RCA and preventive actions

All following alerts, severities and outputs are illustrative training examples.

### Incident 1: Linux server CPU above 95%

Alert: CPU utilization above 95% for five minutes. Severity: P2, potentially P1 if critical transactions fail. Impact: Slow application response.

Investigate:

```bash
uptime
top
mpstat -P ALL 1
ps -eo pid,user,%cpu,comm --sort=-%cpu | head
pidstat 1
```

Possible causes include traffic spikes, infinite loops, expensive queries and CPU-intensive background jobs.

Fix: Optimize the responsible workload, stop an approved nonessential job or scale the application.

Verify: CPU utilization, load average, latency and transaction success return to acceptable levels.

Prevention: Resource limits, capacity planning and performance testing.

### Incident 2: Memory utilization above 95%

```bash
free -h
vmstat 1
ps -eo pid,user,rss,comm --sort=-rss | head
cat /proc/pressure/memory
```

Unhealthy: Low available memory combined with heavy reclaim or swapping.

Healthy: Sufficient available memory and stable application performance.

Identify memory leaks, workload growth or oversized caches. Recover through an approved restart, capacity increase or application fix.

Monitor memory trends to prevent recurrence.

### Incident 3: Application killed by OOM killer

```bash
sudo journalctl -k | grep -iE "oom|killed process"
systemctl status myapp
free -h
```

Alert: Application process unexpectedly terminated.

Confirm the OOM event and identify whether it was caused by host-level or cgroup-level memory constraints.

Restore the application and investigate the underlying memory demand.

Prevent recurrence through resource sizing and memory leak analysis.

### Incident 4: Root disk 100% full

Impact: Applications cannot write logs or temporary files.

```bash
df -hT
df -i
sudo du -xhd1 /var | sort -hr
sudo lsof +L1
```

Possible causes: large logs, backups, Docker images and deleted-but-open files.

Remove only confirmed unnecessary data, rotate logs or extend storage.

Verify:

```bash
df -hT /
```

Confirm that applications can write data again.

### Incident 5: Disk has free space but files cannot be created

```bash
df -h
df -i
```

Illustrative unhealthy output:

```text
Filesystem     IUse%
/dev/sdb1       100%
```

The filesystem may have exhausted its inodes because of large numbers of small files.

Clean up verified unnecessary files and implement appropriate retention.

### Incident 6: Deleted log file still consuming disk

```bash
sudo lsof +L1
```

Illustrative output:

```text
java  1234  appuser  10w  REG  ...  app.log (deleted)
```

Linux retains file data while an open reference exists.

Use the application's approved log reopen mechanism or graceful restart to release the descriptor.

Avoid blindly killing production processes.

### Incident 7: SSH connection timeout

Impact: Operations team cannot access server.

From client:

```bash
ssh -vvv user@server
nc -vz server 22
```

Using an alternative approved server access method:

```bash
sudo ss -lntp
sudo systemctl status sshd
ip route
```

Check AWS security groups, NACL, routing, Linux firewall and SSH service.

Verify a new SSH session succeeds.

### Incident 8: SSH permission denied

```bash
ssh -vvv user@server
```

On the server:

```bash
getent passwd user
sudo journalctl -u sshd -n 100
sudo ls -ld /home/user/.ssh
sudo ls -l /home/user/.ssh/authorized_keys
```

Possible causes include incorrect username, wrong private key, file ownership, SSH policy and SELinux context.

Fix the relevant authentication problem without weakening SSH security.

### Incident 9: DNS resolution failure

```bash
getent hosts example.com
dig example.com
cat /etc/resolv.conf
ip route
```

If IP-based connectivity works but name resolution fails, investigate resolver availability and configuration.

Verify successful name resolution and application connectivity.

### Incident 10: Server cannot access Internet

```bash
ip addr
ip route
ip route get 1.1.1.1
curl -v --connect-timeout 5 https://example.com
```

Check DNS, default route, host firewall, NAT, AWS route tables and VPC endpoints where appropriate.

For private EC2 instances, Internet egress commonly requires a NAT gateway or another configured egress mechanism.

### Incident 11: Application running but port inaccessible

```bash
sudo ss -lntp
curl -v http://127.0.0.1:8080
sudo tcpdump -ni any tcp port 8080
```

Check listener address, incorrect port, host firewall and AWS network rules.

Healthy: Expected socket is listening and authorized client requests succeed.

### Incident 12: Systemd service failed

```bash
systemctl status myapp
journalctl -u myapp -n 100 --no-pager
systemctl cat myapp
```

Possible causes include missing configuration, invalid startup command, wrong user permissions and port conflicts.

Correct configuration or roll back the failed change.

### Incident 13: Nginx returns HTTP 502

```bash
sudo nginx -t
sudo tail -n 100 /var/log/nginx/error.log
sudo ss -lntp
curl -v http://127.0.0.1:8000/health
```

A backend process may be unavailable, misconfigured or listening on the wrong port.

Restore upstream service and verify requests through Nginx.

### Incident 14: High load average but low CPU usage

```bash
uptime
vmstat 1
iostat -xz 1
ps -eo pid,stat,wchan,comm | awk '$2 ~ /^D/'
```

Possible cause: tasks blocked on disk, NFS or other kernel I/O operations.

Investigate storage latency and blocked processes instead of immediately increasing CPU capacity.

### Incident 15: High disk I/O latency

```bash
iostat -xz 1
pidstat -d 1
cat /proc/pressure/io
```

Check `await`, queue depth, throughput and application latency.

Investigate heavy jobs, storage limits and workload changes.

Use storage optimization or increased storage performance when justified.

### Incident 16: Linux server stuck during boot

Use console or approved recovery access:

```bash
journalctl -xb
systemctl --failed
cat /etc/fstab
lsblk -f
```

Possible causes include invalid fstab entries, filesystem failure, kernel problems and failed dependencies.

Restore known-good configuration or recover using an approved rescue environment.

### Incident 17: Cron job not executing

```bash
crontab -l
systemctl status cron
journalctl -u cron
```

On relevant distributions, substitute `crond`.

Check environment variables, script permissions, interpreter, timezone and output redirection.

Run the job manually as the scheduled user to reproduce the failure.

### Incident 18: Too many open files

```bash
cat /proc/1234/limits
sudo ls /proc/1234/fd | wc -l
sudo lsof -p 1234
```

Possible causes: connection leaks, excessive open sockets or inadequate file descriptor limits.

Fix application resource leaks and adjust service-specific limits only where justified.

### Incident 19: Permission denied after application deployment

```bash
id
namei -l /opt/app/config.yaml
ls -l /opt/app/config.yaml
getfacl /opt/app/config.yaml
getenforce
```

Investigate file permissions, parent directory traversal, ownership, ACLs and mandatory access control.

Apply the minimum required permissions. Do not use `chmod 777` as a generic fix.

### Incident 20: Linux application outage after production release

Alert: HTTP 5xx errors increased immediately following deployment.

```bash
systemctl status myapp
journalctl -u myapp --since "15 minutes ago"
ss -lntp
free -h
df -h
```

Compare recent changes, release version, configuration and dependencies.

If customer impact is significant, use the approved rollback procedure after confirming rollback compatibility.

Verify application health, error rate, latency and business transactions.

Document the root cause and improve release validation.

### Incident quick-reference matrix

| Symptom                    | First command            |
| -------------------------- | ------------------------ |
| High CPU                   | top                      |
| High memory                | free -h                  |
| Disk full                  | df -h                    |
| Inode exhaustion           | df -i                    |
| High disk latency          | iostat -xz 1             |
| Service down               | systemctl status SERVICE |
| DNS failure                | dig DOMAIN               |
| Port inaccessible          | ss -lntp                 |
| Network timeout            | ip route, nc             |
| OOM event                  | journalctl -k            |
| Boot failure               | journalctl -xb           |
| Deleted open files         | lsof +L1                 |
| Process failure            | ps, journalctl           |
| File permission            | namei -l PATH            |
| File descriptor exhaustion | /proc/PID/limits         |

### Chapter 22: 10 practical Linux hands-on labs

Complete these on your WSL Ubuntu environment or a dedicated Linux practice VM. Storage, firewall and service-related exercises are safer on disposable virtual machines.

### Linux practical training tracker

Mark each exercise after completing it successfully.

### 0/10

Lab 1: User and group administration

Create an account and verify group membership.View commands

Lab 2: File permissions

Understand numeric and symbolic permissions.View commands

Lab 3: Hard and symbolic links

Understand inode references and pathname links.View commands

Lab 4: CPU troubleshooting

Create a temporary CPU-consuming process.View commands

Lab 5: Disk usage investigation

Create and locate a controlled large file.View commands

Lab 6: Local web server troubleshooting

Test application listeners and HTTP connectivity.View commands

Lab 7: Systemd custom service

Deploy the demoapp unit from Chapter 12.View commands

Lab 8: Log analysis

Find and count application error messages.View commands

Lab 9: Backup and recovery

Create and validate a file archive.View commands

Lab 10: Container and Linux internals

Explore namespaces and resource constraints.View commands

Common lab errors include missing packages, unavailable systemd in a restricted environment, occupied ports, existing usernames and insufficient permissions.

### Chapter 23: Integration with DevOps tools

### 23.1 Linux and Docker

Docker relies on Linux kernel mechanisms:

```text
Docker CLI
     ↓
Docker daemon
     ↓
containerd / OCI runtime
     ↓
Linux namespaces + cgroups
     ↓
Application container
     ↓
Linux kernel
```

Important container-host troubleshooting:

```bash
docker stats
docker ps -a
df -h
free -h
journalctl -u docker
```

### 23.2 Linux and Kubernetes

On a typical systemd-based Kubernetes worker:

```bash
systemctl status kubelet
systemctl status containerd
journalctl -u kubelet -n 100
journalctl -u containerd -n 100
df -h
free -h
```

For OpenShift, check CRI-O where applicable.

For your Kind environment, the Kubernetes nodes are themselves Docker containers. You can inspect the node environment using:

```bash
kind get nodes --name devops-cluster
docker exec -it devops-cluster-control-plane bash
```

Use the actual node name returned by Kind.

### 23.3 Linux and Jenkins

Jenkins commonly uses Linux agents to execute builds, tests, Docker commands and infrastructure automation.

```groovy
pipeline {
    agent any

    stages {
        stage('Server Health') {
            steps {
                sh '''
                    hostname
                    uptime
                    free -h
                    df -h
                '''
            }
        }

        stage('Application Check') {
            steps {
                sh '''
                    curl --fail --max-time 10 \
                    http://app-server:8080/health
                '''
            }
        }
    }
}
```

This example assumes a Linux agent and a reachable application endpoint.

### 23.4 Linux and other tools

| Tool                    | Linux integration                             |
| ----------------------- | --------------------------------------------- |
| Terraform               | Provision EC2, VMs, networking and storage    |
| Ansible                 | Automate packages, services and configuration |
| Jenkins                 | Build agents and automation                   |
| GitHub Actions          | Linux-based CI/CD runners                     |
| GitLab CI/CD            | Runner and build environments                 |
| Docker                  | Container execution                           |
| Kubernetes              | Cluster nodes and container runtime           |
| OpenShift               | RHCOS and CRI-O infrastructure                |
| Argo CD                 | GitOps deployment of workloads                |
| Prometheus              | Linux monitoring using Node Exporter          |
| Grafana                 | Infrastructure dashboards                     |
| Splunk                  | Centralized log collection                    |
| AWS SSM                 | Server access, commands and patching          |
| Azure Monitor           | VM metrics and logs                           |
| Google Cloud Operations | Compute Engine monitoring and logging         |

### Chapter 24: Linux interview preparation

The following question bank contains 110 core questions, plus additional tricky questions. Answers are intentionally direct and easy to speak during interviews.

### 24.1 Thirty fundamental Linux interview questions

1. What is Linux?

Linux is an open-source operating system kernel. Distributions such as Ubuntu and RHEL combine the kernel with system tools to provide a complete operating system used widely in production servers.

2. What is the Linux kernel?

The kernel is the core component responsible for CPU scheduling, memory, devices, networking and filesystem access. Applications interact with it through system calls.

3. What is a shell?

A shell is an interface used to execute commands and automate tasks. Bash is one of the commonly used Linux shells.

4. What is the difference between Linux and Unix?

Unix refers to a family of operating systems and standards. Linux is an independently developed Unix-like kernel used in open-source distributions.

5. How do you check the Linux version?

I use cat /etc/os-release to check the distribution and version. For the kernel version, I use uname -r.

6. How do you check the hostname?

I use hostname or hostnamectl. Hostnamectl also provides additional system information on supported systems.

7. How do you create a Linux user?

I use useradd -m -s /bin/bash username, then passwd if password access is required. I verify the account using id.

8. How do you create a group?

I use groupadd to create the group and usermod -aG to add a user. I verify membership using id or groups.

9. What is UID and GID?

UID identifies a user and GID identifies a group. Linux uses these numeric identities for ownership and access checks.

10. What is /etc/passwd?

It stores local account information such as usernames, UID, GID, home directory and shell. It does not normally contain password hashes.

11. What is /etc/shadow?

It stores protected local password hash and password aging information. Access is restricted because the contents are sensitive.

12. How do you change file permissions?

I use chmod with numeric or symbolic permissions. For example, chmod u+x app.sh adds execute permission for the owner.

13. How do you change file ownership?

I use chown username:group filename. I verify the ownership using ls -l.

14. What is chmod 755?

It gives the owner read, write and execute permissions. Group and other users receive read and execute permissions.

15. What is a hidden file?

A Linux filename beginning with a dot is conventionally hidden from normal directory listings. I use ls -a to display it.

16. How do you check disk usage?

I use df -h for filesystem capacity and du -sh for directory usage. If file creation fails, I also check df -i.

17. How do you check memory usage?

I use free -h and top. I focus on available memory and swap activity rather than only the free-memory value.

18. What is swap?

Swap is backing storage for eligible memory pages. It helps with memory management but excessive swapping can reduce performance.

19. How do you check CPU utilization?

I use top for current utilization and mpstat for CPU-level statistics. I then identify the responsible process using ps or pidstat.

20. What is a process?

A process is an executing instance of a program with a process ID, memory mappings and operating system resources.

21. How do you check running processes?

I use ps -ef or ps aux for process details and top for real-time resource consumption.

22. What is PID?

PID is the unique identifier of a process within its PID namespace. PPID identifies its parent process.

23. What is a daemon?

A daemon is a background process providing a service. Examples include sshd and system logging services.

24. How do you stop a process?

I first use the approved service stop procedure or send SIGTERM. I use SIGKILL only when required because it does not allow graceful cleanup.

25. What is grep?

Grep searches text for matching patterns. I commonly use grep -i for case-insensitive log analysis.

26. What is awk?

Awk processes structured text and columns. I use it to extract fields, calculate values and analyze Linux command output.

27. What is sed?

Sed is a stream editor used to transform text. It is useful for configuration processing and automated replacements.

28. What is cron?

Cron schedules commands or scripts at configured intervals. I use crontab to manage schedules and validate logs when jobs fail.

29. What is SSH?

SSH provides encrypted remote access to servers. It supports authentication using passwords or cryptographic keys.

30. What is systemd?

Systemd manages system initialization and services on many Linux distributions. I use systemctl for service operations and journalctl for logs.

### 24.2 Thirty advanced Linux interview questions

| Question                       | Interview answer                                                                                          |
| ------------------------------ | --------------------------------------------------------------------------------------------------------- |
| 1. What is an inode?           | Filesystem metadata structure storing ownership, permissions and references to file content.              |
| 2. Hard link vs soft link?     | Hard links reference the same inode; symbolic links reference a pathname.                                 |
| 3. What is LVM?                | Flexible storage management using physical volumes, volume groups and logical volumes.                    |
| 4. What is fstab?              | Configuration describing filesystems and their intended mount options.                                    |
| 5. What is load average?       | Average runnable and uninterruptible tasks over 1, 5 and 15 minutes.                                      |
| 6. What is I/O wait?           | CPU accounting associated with waiting for outstanding I/O; investigate alongside actual storage metrics. |
| 7. What is a zombie process?   | An exited process whose parent has not collected its exit status.                                         |
| 8. What is an orphan process?  | A process whose original parent has exited.                                                               |
| 9. What is OOM killer?         | Kernel mechanism that terminates selected processes when necessary to recover from memory exhaustion.     |
| 10. What is virtual memory?    | An address-space abstraction used by processes and managed by the kernel.                                 |
| 11. RSS vs VSZ?                | RSS represents resident memory, while VSZ represents virtual address space size.                          |
| 12. What is page cache?        | Memory used to cache file data and improve I/O performance.                                               |
| 13. What is swappiness?        | A kernel setting influencing reclaim decisions involving swap and filesystem cache.                       |
| 14. What is a file descriptor? | An integer handle used by a process to access an open resource.                                           |
| 15. What is ulimit?            | A shell mechanism to inspect or configure process resource limits.                                        |
| 16. What is sysctl?            | A mechanism for reading and changing supported runtime kernel parameters.                                 |
| 17. What are namespaces?       | Kernel mechanisms isolating views of processes, networking and other resources.                           |
| 18. What are cgroups?          | Kernel mechanisms managing resource consumption and accounting.                                           |
| 19. What is SELinux?           | A mandatory access-control security system.                                                               |
| 20. What is AppArmor?          | A mandatory access-control mechanism using application profiles.                                          |
| 21. What is SUID?              | Permission enabling supported executables to run with the file owner's effective UID.                     |
| 22. What is SGID?              | Special permission affecting effective group or directory group inheritance.                              |
| 23. What is sticky bit?        | On shared directories, restricts deletion and renaming by unrelated users.                                |
| 24. What is ACL?               | Additional file access rules for specific users or groups.                                                |
| 25. What is umask?             | A mask restricting permissions requested when creating files and directories.                             |
| 26. What is ARP?               | Resolves local IPv4 next-hop addresses into MAC addresses.                                                |
| 27. What is NAT?               | Translation of network addresses and optionally transport ports.                                          |
| 28. What is conntrack?         | Kernel connection-state tracking used by networking and firewall mechanisms.                              |
| 29. What is strace?            | A tool that traces system calls and signals for application troubleshooting.                              |
| 30. What is eBPF?              | A kernel technology for programmable observability, networking and other supported functions.             |

### 24.3 Thirty scenario-based Linux interview questions

| Scenario                                | Answer approach                                                                    |
| --------------------------------------- | ---------------------------------------------------------------------------------- |
| 1. CPU usage is 100%                    | Identify process, check workload, logs and recent changes, then optimize or scale. |
| 2. Memory utilization is high           | Check available memory, process RSS, swap and memory pressure.                     |
| 3. Server disk is full                  | Check filesystem and directory usage, logs and deleted open files.                 |
| 4. Disk has space but writes fail       | Check inode availability, filesystem state and quotas.                             |
| 5. Application is slow                  | Investigate CPU, memory, I/O, network, dependencies and application metrics.       |
| 6. SSH is not connecting                | Check DNS, routes, port 22, firewall and SSH service.                              |
| 7. SSH authentication fails             | Check user, key, ownership, permissions and authentication logs.                   |
| 8. User accidentally deleted            | Check account backups and restore original UID/GID safely.                         |
| 9. Need write and execute permission    | Use chmod u+wx FILE for owner permission.                                          |
| 10. Need to recover deleted file        | Check backups, snapshots and existing open references.                             |
| 11. Process is a zombie                 | Check parent process and fix its child-reaping behavior.                           |
| 12. Application killed unexpectedly     | Check service logs, exit status and OOM events.                                    |
| 13. Cron job failed                     | Check schedule, timezone, environment, permissions and logs.                       |
| 14. DNS is failing                      | Check resolver configuration, nameserver reachability and lookup results.          |
| 15. Server cannot access Internet       | Check routes, DNS, firewall and upstream egress.                                   |
| 16. Port is already occupied            | Identify owner using ss -lntp and resolve the conflict.                            |
| 17. Service not starting after reboot   | Check service enablement, dependency failures and journal.                         |
| 18. Server stuck at boot                | Use console access, inspect boot logs and fstab.                                   |
| 19. Application returns 502             | Check reverse proxy configuration and upstream application health.                 |
| 20. High load but low CPU               | Investigate blocked tasks and storage or network filesystem latency.               |
| 21. EBS volume full                     | Snapshot, increase volume size and extend partition/filesystem as required.        |
| 22. Need persistent disk mounting       | Use filesystem UUID in fstab and validate before reboot.                           |
| 23. Need application backup             | Use application-consistent backups and test restoration.                           |
| 24. Need zero-downtime patching         | Drain and patch load-balanced servers in batches.                                  |
| 25. Need to find files above 1 GB       | Use find PATH -type f -size +1G.                                                   |
| 26. Deleted log still uses disk         | Check lsof +L1 and safely reopen logs.                                             |
| 27. Permission issue despite chmod      | Check ownership, parent directories, ACL and SELinux/AppArmor.                     |
| 28. Application exceeds open file limit | Inspect process descriptors, fix leaks and review limits.                          |
| 29. Latest deployment failed            | Confirm recent changes and restore the known-good release safely.                  |
| 30. Critical SLA is close to breach     | Assess impact, escalate, prioritize safe service restoration and provide updates.  |

### 24.4 Twenty production troubleshooting questions

| Question                    | Important commands       |
| --------------------------- | ------------------------ |
| Check server uptime?        | uptime                   |
| Check CPU architecture?     | lscpu                    |
| Check CPU usage?            | top, mpstat              |
| Check memory?               | free -h, vmstat          |
| Check swap?                 | swapon --show            |
| Check partitions?           | lsblk, fdisk -l          |
| Check disk space?           | df -hT                   |
| Check directory sizes?      | du -sh DIRECTORY         |
| Check disk performance?     | iostat -xz 1             |
| Check IP address?           | ip addr                  |
| Check route?                | ip route                 |
| Check listening ports?      | ss -lntp                 |
| Check TCP connectivity?     | nc -vz HOST PORT         |
| Check DNS?                  | dig DOMAIN               |
| Check application endpoint? | curl -v URL              |
| Check service status?       | systemctl status SERVICE |
| Check application logs?     | journalctl -u SERVICE    |
| Check OOM killer?           | journalctl -k            |
| Check failed services?      | systemctl --failed       |
| Check process open files?   | lsof -p PID              |

### 24.5 Frequently asked tricky questions

Can CPU utilization be low while load average is high?

Yes. Load average includes tasks in uninterruptible sleep, which can happen during storage I/O problems. I check `vmstat`, `iostat` and process states to identify the actual bottleneck.

Why does Linux show low free memory even when there is no issue?

Linux uses available memory for filesystem caching. This memory can often be reclaimed when applications need it. I check available memory and actual memory pressure before concluding that memory is exhausted.

What happens when you delete a file that a process is using?

The filename is removed, but the file data can remain allocated until the process closes its file descriptor. I use `lsof +L1` to identify these files.

Does ping success mean the application is working?

No. Ping tests ICMP connectivity, not application health. I use `nc` to test the TCP port and `curl` to test the actual HTTP endpoint.

What is the difference between restart and reload?

Restart stops and starts the service. Reload asks the service to re-read its configuration without a full restart, if supported. I normally validate configuration before performing either action.

What is the difference between kill -9 and kill -15?

SIGTERM allows the application to handle shutdown and clean up resources. SIGKILL immediately terminates the process without allowing cleanup. I prefer graceful termination first.

Can root do everything in Linux?

Root has extensive privileges, but mandatory access controls, capability restrictions, namespaces and other security mechanisms can restrict even UID 0 processes.

### Chapter 25: Linux production best practices

### Production readiness checklist

### Linux server readiness

0/18

SSH key-based access is configured

Root remote login is restricted

Least-privilege sudo access is enforced

Operating system and kernel are patched

Unnecessary services are disabled

Host firewall rules are reviewed

CPU and memory monitoring is configured

Disk and inode alerts are configured

Application health checks are configured

Logs are centralized and rotated

Persistent storage is configured correctly

Backups are created and restore-tested

Time synchronization is working

Configuration is version controlled

SELinux or AppArmor policy is maintained

Service startup and recovery are tested

Rollback and disaster recovery are documented

Production changes follow approval procedures

### Linux vs Windows Server

| Linux                                 | Windows Server                            |
| ------------------------------------- | ----------------------------------------- |
| Strong shell automation ecosystem     | PowerShell and Windows administration     |
| Common for cloud-native workloads     | Common for Microsoft enterprise workloads |
| Many open-source distributions        | Microsoft-managed operating system        |
| Native Linux container support        | Native Windows container support          |
| systemd or other init systems         | Windows Service Control Manager           |
| Traditional Unix permissions and ACLs | NTFS ACL and Windows security model       |

The choice depends on application requirements, licensing, operational expertise and compatibility.

### Chapter 26: Linux revision notes and command cheat sheet

### 26.1 Important Linux ports

| Port      | Service                         |
| --------- | ------------------------------- |
| 20/21     | Traditional FTP data/control    |
| 22        | SSH/SFTP                        |
| 25        | SMTP                            |
| 53        | DNS                             |
| 67/68 UDP | DHCP                            |
| 80        | HTTP                            |
| 123 UDP   | NTP                             |
| 443       | HTTPS                           |
| 445       | SMB                             |
| 2049      | NFS                             |
| 2379/2380 | Common etcd ports               |
| 3306      | MySQL                           |
| 5432      | PostgreSQL                      |
| 6379      | Redis                           |
| 6443      | Kubernetes API server           |
| 8080      | Common Jenkins/application port |
| 9090      | Prometheus                      |
| 9100      | Prometheus Node Exporter        |
| 3000      | Grafana                         |
| 10250     | Kubelet API                     |

These are conventional or commonly configured ports. Verify actual listeners instead of assuming every application uses its default.

### 26.2 Essential Linux troubleshooting command collection

Server information

hostnamectl cat /etc/os-release uname -r uptime

CPU and memory

top free -h vmstat 1 mpstat -P ALL 1

Disk and storage

df -hT df -i lsblk -f iostat -xz 1

Networking

ip addr ip route ss -lntp ip -s link

Process management

ps aux pstree -p pgrep -a nginx

Service and logs

systemctl --failed journalctl -p err -b journalctl -k -n 100

Security and users

who w last getent passwd sudo -l

### 26.3 Frequently forgotten concepts

| Concept           | Remember                                     |
| ----------------- | -------------------------------------------- |
| CPU utilization   | Different from load average                  |
| Free memory       | Different from available memory              |
| Disk capacity     | Different from inode capacity                |
| Running service   | Does not guarantee application health        |
| Successful ping   | Does not guarantee TCP connectivity          |
| Open TCP port     | Does not guarantee successful transactions   |
| systemctl start   | Does not necessarily enable startup at boot  |
| Deleted file      | May still consume storage                    |
| Root filesystem / | Different from root user's home /root        |
| chmod             | Changes permissions                          |
| chown             | Changes ownership                            |
| kill -9           | Does not permit graceful application cleanup |
| df                | Mounted filesystem usage                     |
| du                | File and directory storage usage             |
| Security group    | Different from Linux host firewall           |

### Chapter 27: Linux learning roadmap

Considering your AWS, Kubernetes, OpenShift and DevOps production support experience, concentrate especially on Linux networking, storage, systemd, resource management and production troubleshooting.

Day 1

Fundamentals and architecture

Kernel, shell, boot process and distributions

Day 2

Filesystem and commands

Directories, inodes, find, grep, awk and sed

Day 3

Users and permissions

UID, GID, chmod, chown, ACL and sudo

Day 4

Process management

PID, signals, zombies, scheduling and priorities

Day 5

CPU and memory

Load average, swap, OOM and pressure metrics

Day 6

Storage management

Partitions, filesystem, LVM and EBS expansion

Day 7–8

Advanced networking

TCP/IP, DNS, routing, firewall and packet capture

Day 9

Systemd and logs

Service creation, journalctl and log rotation

Day 10

Shell scripting

Monitoring, backups and automation

Day 11

Linux security

SSH, SELinux, AppArmor and auditing

Day 12

Advanced Linux internals

Namespaces, cgroups, file descriptors and sysctl

Day 13–14

Production troubleshooting

Reproduce and troubleshoot realistic incidents

Day 15

Interview preparation

Practice concise spoken answers and practical commands

### Official documentation and study resources

| Resource                   | Link                     |
| -------------------------- | ------------------------ |
| Linux kernel documentation | docs.kernel.org          |
| Linux manual pages         | man7.org                 |
| Ubuntu Server              | Ubuntu documentation     |
| RHEL administration        | Red Hat documentation    |
| Amazon Linux 2023          | AWS documentation        |
| Systemd                    | Systemd documentation    |
| Bash                       | GNU Bash manual          |
| Prometheus                 | Prometheus documentation |

Scope note: This handbook contains 27 chapters, 20 production incidents, 10 practical labs and 110 core interview questions. Some advanced concepts, incident procedures and interview answers are summarized rather than expanded into individual full-length lessons. Example outputs and monitoring dashboards are illustrative, and the commands have not been executed against your specific servers.

### Most important Linux concepts for experienced DevOps engineers

Linux networking

Essential

Production troubleshooting

Essential

CPU and memory management

Essential

Processes and systemd

Essential

Shell scripting and automation

High priority

Disk, filesystem and LVM

High priority

Security and permissions

High priority

Namespaces and cgroups

High priority

Monitoring and observability

High priority

Suggested study priorities for your DevOps and SRE interview preparation, not measured proficiency scores.

The most important skill is not memorizing hundreds of Linux commands. It is understanding which command to execute, why you are executing it, how to interpret the output, and what action to take next.
