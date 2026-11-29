---
title: "Containers refresher: PIDs, namespaces, cgroups and syscalls"
date: 2026-11-28T00:00:00+01:00
description: "A personal refresher on how containers actually work under the
  hood."
featured: false
draft: false
toc: true
codeMaxLines: 50
codeLineNumbers: true
figurePositionShow: true
categories:
  - Technology
tags:
  - containers
  - linux
  - kubernetes
---

## Why this post

I keep forgetting how containers work at the kernel level. This is my personal
reference. Not an intro for beginners, just the stuff I need to remember.

---

## PIDs

Every process on Linux gets a **Process ID (PID)**. The first process is
`systemd` (PID 1). Everything else is a child of that.

```bash
pstree   # see the full process tree
ps aux   # list all processes
```

When you run `npm start` or `python main.py`, this happens:

1. Your shell asks the kernel for a new process with `clone`. The kernel
   copies the shell. The copy gets its own PID and is a child of the shell.
2. The copy replaces itself with the program you asked for, using `execve`.
   Same PID, new code: it is now `npm` or `python`.
3. That program can start children of its own. `npm` typically starts `sh`,
   which starts `node`. `python main.py` usually has no extra `sh` in between.

```text
bash (PID 1500)
 └── npm (PID 1600)
      └── sh (PID 1610)
           └── node (PID 1620)
```

A process is what the kernel tracks for one running program: a PID, its own
memory, one or more threads, open files and sockets, environment variables and
a user. It also records the namespaces and cgroup the process belongs to. A
child inherits these from its parent, so every process ends up in a set of
namespaces without asking for it.

Some things that are easy to mix up:

- **A process is one running instance of a program.** Start the same binary ten
  times and you get ten processes.
- **Every child is its own process.** `npm`, `sh` and `node` each have their
  own PID, memory and open files. They are three processes, not parts of one.
- **Threads are not processes.** One process can have many threads, for example
  Node.js with its event loop and the libuv thread pool. Threads share the
  memory and file descriptors of their process.
- **A process can change binary.** With `execve` it keeps its PID but runs
  different code.

A **namespace** is a kernel feature that gives a process its own view of a
system resource, like the process tree or the network. You can see which ones a
process is in with `ls /proc/PID/ns`. A container is just a process with its
own set.

PIDs matter for containers because namespaces create **isolated process trees**.
Inside a container, the first process gets PID 1, even though it has a different
PID on the host.

```bash
# outside the container
sudo ps -ax | grep bash
# you'll see the real PID, e.g. 23540

# inside the container
ps aux
# you'll see PID 1 (or a low number)
```

These are the same process, just seen from different namespaces.

---

## Namespaces

Namespaces isolate what a process can **see**. There are 8:

| Namespace   | Isolates                            |
|-------------|-------------------------------------|
| PID         | Process IDs                         |
| Network     | Network stack, IP addresses, ports  |
| Mount (mnt) | Filesystem mount points             |
| UTS         | Hostname and domain name            |
| IPC         | Interprocess communication          |
| User        | User and group IDs                  |
| Cgroup      | Cgroup root directory               |
| Time        | Clock offsets (monotonic, boottime) |

A process always lives in exactly one of each namespace type. A shell running on
the host has 8 namespaces. It just uses the default (host) ones.

```bash
lsns              # list all namespaces
ls /proc/PID/ns   # see which namespaces a process uses
```

Key things to remember:

- **PID namespace**: nested process trees. PID 1 inside the container is
  special: killing it kills everything in that namespace.
- **Network namespace**: its own routing table, IP addresses, and ports.
  Containers get private IPs (10.x, 172.16.x, 192.168.x) because they are not
  directly on the public internet.
- **User namespace**: root inside the container can be mapped to an unprivileged
  user on the host. Not all container runtimes use this.
- **Mount namespace**: existed before containers. Originally created so some
  processes could have mounted storage without other processes seeing it.

```bash
unshare --net bash   # start bash in a new network namespace
nsenter -t PID --all bash   # enter all namespaces of a running process
```

---

## Cgroups

Namespaces control what you can **see**. Cgroups control what you can **use**.

Cgroups (control groups) are a kernel mechanism to set **resource limits** on
processes. Originally from Google, merged into the kernel in 2007.

What cgroups control:

- CPU shares
- Memory limits
- Block device I/O
- Network packet classification

```bash
# see cgroup info for a process
cat /proc/PID/cgroup

# see resource usage
ls /sys/fs/cgroup
```

What happens when you hit a limit:

- **Too much memory**: OOM killer terminates the process.
- **Too much CPU**: the process gets throttled, not killed.

Cgroups are a **last line of defense** before the system crashes. Setting limits
explicitly is better than relying on the OOM killer.

---

## Syscalls

Everything in Linux happens through **system calls**, the interface between a
process and the kernel.

```text
program → syscall → kernel → hardware
```

Containers are created with three key syscalls:

| Syscall   | What it does                                       |
|-----------|----------------------------------------------------|
| `clone`   | Create a new process, optionally in new namespaces |
| `unshare` | Move the current process into new namespaces       |
| `setns`   | Join an existing namespace                         |

Example: `docker run` under the hood calls `clone` with flags like
`CLONE_NEWPID`, `CLONE_NEWNET`, `CLONE_NEWNS` to create new namespaces for the
container process.

Security: containers limit which syscalls a process can make using
**seccomp-BPF**. Docker blocks dozens of dangerous syscalls by default. You can
also limit permissions with **capabilities**. For example, `CAP_NET_ADMIN` lets
a process change network settings.

A minimal container from scratch in Go:
<https://github.com/lizrice/containers-from-scratch>

---

## How it fits together: `docker run`

```bash
docker run --rm -it ubuntu /bin/bash
```

What actually happens:

1. Docker downloads the image (a tarball of a filesystem, one per layer).
2. It unpacks the layers using an **overlay filesystem**. Layers are read-only,
   writes go to a temporary upper layer.
3. It calls `pivot_root` (or `chroot`) to make the unpacked filesystem the root
   for the new process.
4. It creates new **namespaces** via `clone`: PID, network, mount, UTS, IPC.
5. It creates a **cgroup** and assigns the process to it, setting memory and CPU
   limits.
6. It applies a **seccomp-BPF** filter to block dangerous syscalls.
7. It drops **capabilities** the container does not need.
8. `/bin/bash` starts as PID 1 inside the container.

---

## Quick reference

```bash
# see namespaces of a process
lsns -p PID

# create a new network namespace
unshare --net bash

# see cgroup limits
cat /sys/fs/cgroup/memory/docker/CONTAINER_ID/memory.limit_in_bytes

# see overlay filesystem mounts inside a container
mount -t overlay

# list capabilities of a process
getpcaps PID
```

---

## Sources

- Julia Evans: [Containers from scratch zine](https://wizardzines.com)
- Liz Rice:
  [containers-from-scratch](https://github.com/lizrice/containers-from-scratch/blob/master/main.go)
- NGINX blog: [What Are Namespaces and
  cgroups](https://www.nginx.com/blog/what-are-namespaces-cgroups-how-do-they-work/)
- Julia Evans: [What even is a
  container](https://jvns.ca/blog/2016/10/10/what-even-is-a-container/)
