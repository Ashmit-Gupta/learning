# Docker Architecture

Docker is not just “one software”.

It is a collection of multiple components working together to:

- Build containers
- Run containers
- Manage images
- Handle networking
- Handle storage
- Communicate with the OS kernel

The biggest beginner misconception is:

> Docker does NOT create virtualization like Virtual Machines.

Containers share the host OS kernel.

---

# High-Level Docker Architecture

```text
                ┌──────────────────────┐
                │   Docker CLI         │
                │ docker run/build/... │
                └──────────┬───────────┘
                           │ REST API
                           ▼
                ┌──────────────────────┐
                │   Docker Daemon      │
                │     (dockerd)        │
                └──────────┬───────────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
 ┌────────────┐    ┌──────────────┐    ┌──────────────┐
 │ Images      │    │ Networking   │    │ Volumes      │
 │ Containers  │    │ Bridge/DNS   │    │ Storage      │
 └────────────┘    └──────────────┘    └──────────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │   containerd         │
                └──────────┬───────────┘
                           ▼
                ┌──────────────────────┐
                │       runc           │
                └──────────┬───────────┘
                           ▼
                ┌──────────────────────┐
                │ Linux Kernel         │
                │ namespaces/cgroups   │
                └──────────────────────┘
```

---

# Core Components of Docker

---

# 1. Docker CLI

This is the command-line tool you use.

Example:

```bash
docker run nginx
docker build .
docker ps
```

The CLI itself does NOT run containers.

It only sends commands to the Docker Daemon.

---

# 2. Docker Daemon (`dockerd`)

This is the main Docker server process.

It runs in the background.

It is responsible for:

- Managing containers
- Managing images
- Managing volumes
- Managing networks
- Pulling images
- Building images
- Exposing Docker API

Think of it as:

> The brain of Docker.

---

# 3. Docker REST API

Docker CLI communicates with the daemon using an API.

Flow:

```text
docker run nginx
        ↓
CLI sends REST request
        ↓
dockerd receives request
        ↓
Container gets created
```

This is why Docker can also be controlled remotely.

---

# 4. Docker Images

Images are:

> Read-only templates for containers.

They contain:

- Application code
- Dependencies
- Libraries
- Runtime
- OS userspace

Example:

```bash
docker pull nginx
```

This downloads an image.

---

# 5. Containers

A container is:

> A running instance of an image.

Think:

```text
Image = Blueprint
Container = Running process
```

Multiple containers can run from the same image.

---

# 6. containerd

Modern Docker does NOT directly manage containers itself anymore.

Docker uses:

# `containerd`

which is a lower-level container runtime.

Its responsibilities:

- Pulling images
- Managing container lifecycle
- Storage management
- Snapshotting
- Running containers

This was extracted from Docker and became an industry-standard runtime.

Kubernetes commonly talks directly to containerd now.

---

# 7. runc

`containerd` internally uses:

# `runc`

This is the actual low-level runtime that creates containers.

It directly interacts with Linux kernel features.

Its job:

- Create namespaces
- Configure cgroups
- Start isolated processes

This is where the container actually becomes real.

---

# 8. Linux Kernel Features

Containers are fundamentally powered by Linux kernel primitives.

Docker itself does NOT magically create isolation.

Linux kernel provides it.

The two most important technologies are:

---

## Namespaces

Namespaces provide isolation.

Examples:

| Namespace | Isolates |
|---|---|
| PID | Processes |
| NET | Networking |
| MNT | Filesystems |
| IPC | Inter-process communication |
| UTS | Hostname/domain |
| USER | User IDs |

This makes containers feel like separate machines.

---

## cgroups (Control Groups)

cgroups limit resources.

Examples:

- CPU limits
- Memory limits
- Disk I/O limits
- Network bandwidth

Without cgroups:

one container could consume the entire server.

---

# Docker Networking

Docker also creates virtual networking.

Common drivers:

| Driver | Purpose |
|---|---|
| bridge | Default local networking |
| host | Uses host networking |
| overlay | Multi-host networking |
| none | No networking |

Example:

```bash
docker network create my-network
```

---

# Docker Storage

Containers are ephemeral.

Docker provides persistent storage using:

# Volumes

Example:

```bash
docker volume create postgres-data
```

This keeps data even if containers are deleted.

---

# Real Internal Flow of `docker run nginx`

When you run:

```bash
docker run nginx
```

Internally:

```text
Docker CLI
    ↓
dockerd
    ↓
containerd
    ↓
runc
    ↓
Linux Kernel
    ↓
Container Process Starts
```

---

# Very Important Reality Check

Docker is NOT:

- A Virtual Machine
- A Hypervisor
- A Full OS

Containers are just:

> Isolated processes running on the host kernel.

This is the single most important concept in containerization.

---

# Modern Industry Reality

Modern Kubernetes usually does NOT use Docker directly anymore.

Today the stack is commonly:

```text
Kubernetes
    ↓
containerd
    ↓
runc
    ↓
Linux Kernel
```


```text
Docker CLI
    ↓
Docker Engine
    ↓
containerd
    ↓
runc
    ↓
Linux Kernel Features
    ↓
Container Process Starts
```

Docker became more of:

- A developer experience tool
- Image building tool
- Local container workflow tool

while Kubernetes interacts more directly with container runtimes like containerd.
