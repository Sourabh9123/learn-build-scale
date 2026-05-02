# Linux And Operating Systems Roadmap

Linux is a daily backend skill. OS knowledge helps you debug production problems, understand performance, and answer deeper interview questions.

## Linux/OS Graph

```mermaid
flowchart TD
    A[Shell Basics] --> B[Filesystem]
    B --> C[Permissions]
    C --> D[Processes]
    D --> E[Signals]
    D --> F[CPU and Memory]
    B --> G[Files and I/O]
    G --> H[File Descriptors]
    H --> I[Pipes and Redirection]
    D --> J[Networking]
    J --> K[DNS TCP TLS Ports]
    F --> L[Performance Debugging]
    J --> L
    L --> M[Production Debugging]
```

## Phase 1: Shell And Filesystem

### Commands

```bash
pwd
ls
cd
mkdir
touch
cp
mv
rm
cat
less
head
tail
find
rg
wc
sort
uniq
cut
awk
sed
```

### Learn

- Absolute vs relative paths.
- Hidden files.
- Home directory.
- File extensions are conventions, not the source of truth.
- Standard input, output, and error.
- Pipes.
- Redirection.

### Practice

- Find all `.py` files in a directory.
- Count lines of code.
- Search logs for errors.
- Extract one column from a CSV.
- Sort and count repeated values.

## Phase 2: Permissions And Users

### Commands

```bash
chmod
chown
id
whoami
groups
umask
sudo
```

### Learn

- Read, write, execute permissions.
- User, group, others.
- Executable scripts.
- Ownership.
- Why services often run as non-root users.

### Interview Questions

- What does `chmod 755 file` mean?
- Why is running production services as root risky?
- What is the difference between authentication and authorization?

## Phase 3: Processes

### Commands

```bash
ps
top
htop
pgrep
kill
pkill
nice
renice
jobs
fg
bg
nohup
```

### Learn

- Process vs thread.
- PID and PPID.
- Foreground/background jobs.
- Signals.
- Exit codes.
- Zombie processes.
- Daemon processes.

### Interview Questions

- What happens when you kill a process?
- What is SIGTERM vs SIGKILL?
- What is a zombie process?
- How do you find what process is using too much CPU?

## Phase 4: Memory, CPU, And Storage

### Commands

```bash
free
vmstat
iostat
df
du
lsof
ulimit
dmesg
```

### Learn

- Virtual memory.
- Stack vs heap.
- Paging.
- Swap.
- CPU scheduling basics.
- File descriptors.
- Disk usage.
- I/O bottlenecks.

### Debugging Recipes

High CPU:

```bash
top
ps aux --sort=-%cpu
```

High memory:

```bash
free -h
ps aux --sort=-%mem
```

Disk full:

```bash
df -h
du -sh *
```

Port already in use:

```bash
lsof -i :8000
```

## Phase 5: Networking

### Commands

```bash
ip addr
ping
curl
dig
nslookup
ss
netstat
traceroute
nc
```

### Learn

- IP address.
- Port.
- DNS.
- TCP handshake.
- TLS.
- HTTP request lifecycle.
- Socket.
- Firewall basics.

### Interview Questions

- What happens when you type a URL and press Enter?
- What is DNS?
- What is TCP three-way handshake?
- What is the difference between TCP and UDP?
- What is TLS used for?
- How do you check if a service is listening on a port?

## Phase 6: OS Concepts

### Must Know

- Process vs thread.
- Context switching.
- Scheduling.
- Race conditions.
- Deadlocks.
- Mutex/semaphore basics.
- Virtual memory.
- System calls.
- File descriptors.
- Buffering.
- Caching.

## Production Debugging Checklist

When a backend service is failing:

1. Is the process running?
2. Is the service listening on the expected port?
3. Can localhost reach it?
4. Can another machine reach it?
5. Are logs showing errors?
6. Is CPU high?
7. Is memory high?
8. Is disk full?
9. Is database reachable?
10. Did config or secrets change?
11. Did a deploy happen recently?
12. Are dependencies slow or down?

## Weekly Linux Practice

- Monday: 10 shell commands.
- Tuesday: permissions and users.
- Wednesday: processes and signals.
- Thursday: networking commands.
- Friday: logs and debugging.
- Weekend: explain one OS concept aloud.

