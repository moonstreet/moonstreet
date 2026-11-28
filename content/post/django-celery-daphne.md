---
title: "Django + Daphne + Celery: handling slow tasks without blocking"
date: 2026-11-28T00:00:00+01:00
description: "A practical guide to offloading blocking I/O tasks from
  Django to Celery workers, so Daphne stays responsive."
featured: false
draft: false
toc: true
codeMaxLines: 50
codeLineNumbers: true
figurePositionShow: true
categories:
  - Technology
tags:
  - django
  - python
  - celery
  - concurrency
---

## The problem

You have a Django app served by Daphne. A user triggers a slow task -
fetching thousands of records from an external API and uploading them to
object storage. The task takes minutes.

During those minutes:

- Health checks get no response.
- Other users get no response.
- Kubernetes decides the pod is dead and kills it.

The fix is not more CPU or RAM. The fix is Celery.

See also: [Concurrency refresher](/post/concurrency-refresher) for the
theory behind this.

---

## Why more CPU does not help

Daphne is single-threaded. One process, one event loop.

```text
Daphne pod:

┌─────────────────────────────────────┐
│ 1 Process                           │
│                                     │
│   ┌─────────────────────────────┐   │
│   │ 1 Thread (event loop)       │   │
│   │                             │   │
│   │  while true:                │   │
│   │    check sockets            │   │
│   │    handle request           │   │
│   └─────────────────────────────┘   │
│                                     │
│  CPU: uses 1 core max               │
└─────────────────────────────────────┘
```

If you give this pod 8 cores and 16 GB RAM:

```text
┌─────────────────────────────────────┐
│ ┌──────┐  BUSY (processing task)    │
│ └──────┘                            │
│ ┌──────┐  IDLE                      │
│ └──────┘                            │
│ ┌──────┐  IDLE                      │
│ └──────┘                            │
│ ... 5 more idle cores ...           │
│                                     │
│ Health check: still blocked         │
└─────────────────────────────────────┘
```

Single-threaded code cannot use multiple cores. More resources are
wasted resources.

---

## Daphne vs the Django dev server

Both are single-threaded. But they handle requests differently.

```text
Dev server (runserver): WSGI - synchronous

Request 1 ──► Process ──► Response 1
                 │
Request 2 ──►  wait...
                 │
Request 3 ──►  wait...

One at a time. Blocks immediately on slow code.
```

```text
Daphne: ASGI - asynchronous event loop

Request 1 ──┐
Request 2 ──┼──► Event loop ──► Responses
Request 3 ──┘    (juggling)

Many quick requests at once. Still blocks on slow synchronous code.
```

| Feature      | Dev server       | Daphne             |
|--------------|------------------|--------------------|
| Protocol     | WSGI (sync)      | ASGI (async)       |
| WebSockets   | No               | Yes                |
| Requests/sec | ~50              | ~1000+             |
| Production   | Never            | Yes                |
| Slow tasks   | Blocks           | Also blocks        |

Daphne is better at handling many quick requests. Neither is good at
one slow request that blocks the thread.

---

## The solution: Celery

Move the slow task to a separate process. Daphne queues the work and
returns immediately. A Celery worker picks it up and does the blocking
I/O on its own thread.

```text
┌─────────────────────┐     ┌─────────────────────┐
│ DAPHNE POD          │     │ CELERY WORKER POD   │
│                     │     │                     │
│ 1 process           │     │ 1 process           │
│ 1 thread            │     │ 1 thread            │
│                     │     │                     │
│ CPU: 0.5 core       │     │ CPU: 0.5 core       │
│ Mem: 200 MB         │     │ Mem: 200 MB         │
│                     │     │                     │
│ Health check: OK    │     │ Blocking I/O: OK    │
│ User requests: OK   │     │ (nobody cares)      │
└─────────────────────┘     └─────────────────────┘
          │                           ^
          │   Redis (message queue)   │
          └───────────────────────────┘
```

Yes, Celery means more resources. But those resources are actually used.

---

## Implementation

### Install

```bash
pip install celery redis
```

### Configure Celery

```python
# myapp/celery.py
import os
from celery import Celery

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "myapp.settings")

app = Celery("myapp")
app.config_from_object("django.conf:settings", namespace="CELERY")
app.autodiscover_tasks()
```

```python
# myapp/__init__.py
from .celery import app as celery_app

__all__ = ("celery_app",)
```

```python
# settings.py
CELERY_BROKER_URL = "redis://localhost:6379/0"
CELERY_RESULT_BACKEND = "redis://localhost:6379/0"
```

### Define a task

```python
# myapp/tasks.py
from celery import shared_task


@shared_task
def sync_data(user_id: int) -> dict:
    """Fetch records from external API and upload to object storage."""
    records = fetch_from_api(user_id)      # blocking I/O - fine here
    upload_to_storage(records)             # blocking I/O - fine here
    return {"synced": len(records)}
```

### Call the task from a view

```python
# myapp/views.py
from django.http import JsonResponse
from .tasks import sync_data


def start_sync(request):
    task = sync_data.delay(request.user.id)  # returns immediately
    return JsonResponse({"task_id": task.id, "status": "queued"})
```

The view returns in milliseconds. Daphne is never blocked.

### Check task status

```python
from celery.result import AsyncResult


def task_status(request, task_id):
    result = AsyncResult(task_id)
    return JsonResponse({
        "task_id": task_id,
        "status": result.status,
        "result": result.result if result.ready() else None,
    })
```

### Run everything

```bash
# Terminal 1: Redis
docker run -p 6379:6379 redis:alpine

# Terminal 2: Daphne
daphne myapp.asgi:application

# Terminal 3: Celery worker
celery -A myapp worker --loglevel=info
```

---

## Kubernetes deployment

Each component runs as a separate deployment.

```yaml
# daphne-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: daphne
spec:
  replicas: 2
  template:
    spec:
      containers:
        - name: daphne
          command: ["daphne", "myapp.asgi:application"]
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
```

```yaml
# celery-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: celery-worker
spec:
  replicas: 2
  template:
    spec:
      containers:
        - name: celery
          command:
            - celery
            - -A
            - myapp
            - worker
            - --loglevel=info
          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              cpu: "1"
              memory: "1Gi"
```

Scale Celery workers independently from Daphne. If the queue grows,
add more Celery pods - not more Daphne pods.

---

## Why horizontal scaling alone does not fix blocking

Adding more Daphne pods helps when you have many concurrent users.
It does not help when one slow request blocks a pod.

```text
1 user, 1 slow task:

┌─────────┐  ┌─────────┐  ┌─────────┐
│ Pod 1   │  │ Pod 2   │  │ Pod 3   │
│ BLOCKED │  │ idle    │  │ idle    │
│ 10 min  │  │         │  │         │
└─────────┘  └─────────┘  └─────────┘

Two pods are idle. One pod is stuck. Health check on pod 1 fails.
```

Celery moves the blocking work to a process that is designed to block.
Daphne pods stay free.

---

## Summary

| Approach               | Health check | Resources     | Note              |
|------------------------|--------------|---------------|-------------------|
| More CPU/RAM to Daphne | Fails        | Wasted        | Can't use cores   |
| More Daphne pods       | Fails        | Wasted        | Stuck pod stuck   |
| Celery worker          | Passes       | Actually used | This is the fix   |

The key insight: Daphne is a fast waiter. Celery is the kitchen.
The waiter does not cook.
