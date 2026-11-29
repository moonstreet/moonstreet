---
title: "Concurrency refresher: threads, event loops, and syscalls"
date: 2026-11-28T00:00:00+01:00
description: "A personal refresher on concurrency, parallelism, event
  loops, blocking I/O and how it all maps to the Linux kernel."
featured: false
draft: false
toc: true
codeMaxLines: 50
codeLineNumbers: true
figurePositionShow: true
categories:
  - Technology
tags:
  - linux
  - concurrency
  - python
  - syscalls
---

## Why this post

I keep mixing up concurrency and parallelism, forgetting what an event
loop actually does, and losing track of where blocking happens. This is
my reference. See also: [Containers refresher](/post/containers-refresher).

---

## Single-threaded vs multi-threaded

### Single-threaded: one worker

One thing at a time. Task 2 waits for Task 1 to finish.

```text
Task 1: ████████░░░░░░░░░░░░  (working)
Task 2: ░░░░░░░░████████░░░░  (waiting, then working)
Task 3: ░░░░░░░░░░░░░░░░████  (waiting, then working)
                ─────────────────────►
                          time
```

### Multi-threaded: multiple workers

All tasks run at the same time - if you have enough CPU cores.

```text
Thread 1: ████████░░░░░░░░░░░░
Thread 2: ████████████░░░░░░░░
Thread 3: ████░░░░░░░░░░░░░░░░
          ─────────────────────►
                        time
```

---

## Blocking vs non-blocking

### Blocking: wait until done

```text
Start task
    │
    ▼
WAIT (doing nothing)
    │
    ▼
Task done, start next
```

The thread is stuck. It cannot do anything else while waiting.

### Non-blocking: do other things while waiting

```text
Start task
    │
    ├──► Set a timer / register a callback
    │
    ▼
Do other work
    │
*DONE* Timer fires
    │
    ▼
Handle the result
```

The thread keeps working. It handles the result when it arrives.

---

## Concurrency vs parallelism

These are different things.

### Concurrency: one worker, switching between tasks

```text
Time 0:00  Start pasta water
Time 0:01  Chop vegetables      (while water heats)
Time 0:05  Water boiling, add pasta
Time 0:06  Start sauce          (while pasta cooks)
Time 0:10  Stir pasta
Time 0:11  Continue sauce
```

One chef, juggling multiple dishes. Not truly simultaneous - just
switching fast.

### Parallelism: multiple workers, actually simultaneous

```text
Time 0:00
  Chef 1: Making pasta
  Chef 2: Making sauce        (actually simultaneous)
  Chef 3: Chopping vegetables
```

Three chefs, truly working at the same time. Requires multiple CPU cores.

---

## The event loop

An event loop is a **non-blocking single-threaded system**. One worker,
never standing around waiting.

```text
ONE thread, but never blocks:

1. Take request A         ✓
2. Send request A to I/O  ✓ (non-blocking)
3. Take request B         ✓
4. Send request B to I/O  ✓ (non-blocking)
5. *DONE* Request A's I/O finished
6. Handle request A       ✓
7. Take request C         ✓
8. *DONE* Request B's I/O finished
...
```

The thread never waits. When something is ready, it handles it. This is
how nginx, Node.js, and Python asyncio work.

### When the event loop breaks

The event loop only works if every task is **quick and non-blocking**.

```text
Task: "Fetch a webpage"

1. Send HTTP request     (1ms, non-blocking)
2. Do other things...
3. Response arrives
4. Process response      (1ms)

Total blocking time: 2ms
```

```text
Task: "Fetch 20,000 emails and upload each one to object storage"

1. Fetch email 1...  wait...  (200ms, blocking)
2. Upload email 1...  wait... (200ms, blocking)
3. Fetch email 2...  wait...  (200ms, blocking)
... repeat 20,000 times ...

Total blocking time: ~77 minutes
```

During those 77 minutes:

- Health checks get no response.
- Other users get no response.
- Kubernetes decides the pod is dead and kills it.

The event loop is stuck at one task. Everyone else waits.

---

## Processes and threads

### Process: isolated program

```text
┌──────────────────────┐    ┌──────────────────────┐
│ Process A            │    │ Process B            │
│                      │    │                      │
│  Own memory space    │    │  Own memory space    │
│  Own file handles    │    │  Own file handles    │
│  Own network sockets │    │  Own network sockets │
│                      │    │                      │
│  PID: 1234           │    │  PID: 5678           │
└──────────────────────┘    └──────────────────────┘
```

Completely isolated. Communicate via network, files, or message queues.

### Thread: execution unit inside a process

```text
┌─────────────────────────────────────────────┐
│ Process A                                   │
│                                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐    │
│  │ Thread 1 │ │ Thread 2 │ │ Thread 3 │    │
│  └──────────┘ └──────────┘ └──────────┘    │
│                                             │
│  Shared memory  ← all threads see this     │
│  Shared sockets ← can cause race conditions│
│                                             │
└─────────────────────────────────────────────┘
```

Faster communication, but threads can interfere with each other.

### CPU cores: the physical limit

Your CPU has physical cores. These are the only things that can truly
run in parallel.

```text
4-core CPU:

┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
│ Core 0  │ │ Core 1  │ │ Core 2  │ │ Core 3  │
└─────────┘ └─────────┘ └─────────┘ └─────────┘

Only 4 things can TRULY run at the same time.
Everything else is fast switching (context switching).
```

---

## CPU-bound vs I/O-bound

### CPU-bound: the processor is actually working

```python
result = 0
for i in range(1_000_000_000):
    result += i * i
```

The CPU is busy doing calculations. No waiting. Using 100% of one core.

### I/O-bound: the processor is waiting

```python
response = requests.get("https://example.com/api")
```

What actually happens:

```text
1. CPU: "Hey kernel, make this HTTP request"   (1 microsecond)
2. CPU: idle...

   Network card sends packets...  (50ms)
   Server processes request...    (100ms)
   Response comes back...         (50ms)

3. CPU: "Great, processing response"           (1 microsecond)

CPU utilization during I/O: ~0%
```

The CPU is idle for 200ms. That is where event loops and async I/O help.

---

## Syscalls

Everything your code does that touches the outside world goes through
**system calls** - the interface between user space and the kernel.

```text
┌─────────────────────────────────────────────────────────┐
│                      USER SPACE                         │
│                                                         │
│   Your code (Python, Go, Java, ...)                     │
│   Cannot directly access: hardware, files, network      │
│                                                         │
└──────────────────────────┬──────────────────────────────┘
                           │
                      SYSCALLS  ← the only door
                           │
┌──────────────────────────▼──────────────────────────────┐
│                      KERNEL SPACE                       │
│                                                         │
│   Direct access to: CPU, RAM, disk, network card        │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

Common syscalls:

| Category   | Syscalls                          | Triggered by        |
|------------|-----------------------------------|---------------------|
| Files      | `open`, `read`, `write`, `close`  | File I/O            |
| Network    | `socket`, `connect`, `send`       | HTTP, DB            |
| Process    | `fork`, `exec`, `exit`            | Spawning workers    |
| Memory     | `mmap`, `brk`                     | Allocating RAM      |
| Async I/O  | `epoll`, `select`, `poll`         | Event loops         |
| Containers | `clone`, `unshare`, `setns`       | Creating namespaces |

### Blocking syscall

```text
Python: data = socket.recv(1024)  # BLOCKING

Thread:
   │
recv() ──► kernel
   │       │
   │       │  thread state: BLOCKED
   │       │  (sleeping, can't do anything)
   │       │
   │       │  ... data arrives ...
   │       │
   │   ◄───┘  "here's your data, wake up"
   │
   ▼
continues...
```

### Non-blocking syscall

```text
Python: data = await socket.recv(1024)  # NON-BLOCKING

Thread:
   │
recv() ──► kernel: "any data?"
   │       │
   │   ◄───┘  "not yet, here's a file descriptor"
   │
   │  do other work...
   │
   │  epoll: "fd 7 has data!"
   │
recv() ──► kernel: "read fd 7"
   │
   ▼
continues...
```

### The event loop syscall: epoll

The syscall that makes event loops efficient:

```text
epoll_wait([socket_A, socket_B, ..., socket_1000])

"Watch all these sockets.
 Wake me up when any of them has data."

Kernel: "Socket C has data!"

Event loop: "Handle socket C, then wait again."
```

One thread, watching thousands of connections. This is how nginx handles
10,000+ concurrent connections.

---

## Summary table

| Concept         | Simple meaning                        |
|-----------------|---------------------------------------|
| Single-threaded | One worker                            |
| Multi-threaded  | Multiple workers                      |
| Blocking        | Wait until done                       |
| Non-blocking    | Do other things while waiting         |
| Event loop      | One worker, never waits               |
| Concurrency     | Juggling tasks (one worker)           |
| Parallelism     | Truly simultaneous (many workers)     |
| CPU-bound       | Processor is busy calculating         |
| I/O-bound       | Processor is waiting for network/disk |
| Syscall         | Only way to talk to the kernel        |
| epoll           | Watch many sockets, wake on data      |

---

## Sources

- Julia Evans - [What is a syscall?](https://jvns.ca)
- Liz Rice -
  [containers-from-scratch](https://github.com/lizrice/containers-from-scratch)
- [What are Namespaces and cgroups?](https://www.nginx.com/blog/what-are-namespaces-cgroups-how-do-they-work/)
