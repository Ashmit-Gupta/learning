# Understanding Docker Internals and Architecture

Good.

Now you’re entering the:

> “How Docker actually works internally”

phase.

Most people only learn commands like:

```bash
docker run
docker compose up
```

But Docker is actually an ecosystem of multiple subsystems working together.

Understanding these components is VERY important because later:

- Kubernetes concepts become easier
- Networking becomes understandable
- Service discovery starts making sense
- Container isolation becomes clearer

---

# Big Picture of Docker Architecture ⭐

At a high level:

```text
Docker CLI
    ↓
Docker Engine (dockerd)
    ↓
Docker Subsystems
    ├── Images
    ├── Containers
    ├── Networks
    ├── Volumes
    ├── Build System
    ├── Registry System
    └── Runtime (containerd/runc)
```

Let’s break these down properly.

---

# 1. Docker Images ⭐

Images are:

> Read-only templates for containers.

Think of them like:

- Blueprints
- Snapshots of filesystem + application

---

# Example

An nginx image contains:

- nginx binary
- Libraries
- Configurations
- Filesystem layers

BUT:

> It is NOT a running process.

---

# Important Understanding

| Concept | Meaning |
|---|---|
| Image | Static package |
| Container | Running instance of image |

---

# Analogy

| Thing | Analogy |
|---|---|
| Image | Class |
| Container | Object instance |

---

# 2. Containers ⭐

A container is:

> A running isolated process environment.

Containers are created FROM images.

---

# Example

```bash
docker run nginx
```

Docker internally:

- Creates writable layer
- Creates namespaces
- Configures cgroups
- Starts nginx process

Now the container is running.

---

# 3. Docker Networks ⭐⭐⭐

This is VERY important.

Containers need communication.

Docker networking enables:

- Container-to-container communication
- Internet access
- Port exposure
- Service discovery

---

# Problem Without Docker Networking

Containers are isolated.

Without networking:

```text
backend cannot talk to database
```

---

# Docker Creates Virtual Networks

Docker internally uses:

- Linux bridges
- veth pairs
- iptables/NAT
- Network namespaces

to connect containers.

---

# Default Docker Network

When Docker starts,
it creates a default bridge network usually called:

```text
docker0
```

on Linux systems.

---

# How It Works

Suppose you run:

```bash
docker run nginx
```

Docker:

- Creates network namespace
- Creates virtual ethernet pair (`veth`)
- Attaches one side to container
- Attaches other side to Docker bridge

Now the container gets:

- Internal IP address
- Internet access

---

# Visual Flow

```text
Container A
    │
    ├── veth pair
    │
docker0 bridge
    │
    ├── veth pair
    │
Container B
```

The Docker bridge behaves like:

> A virtual network switch.

---

# Types of Docker Networks ⭐

---

# A. Bridge Network (Most Common)

Default local container networking.

Containers communicate internally.

Example:

```bash
docker network create mynet
```

---

# B. Host Network

Container shares host networking directly.

No network isolation.

Example:

```text
Container uses host ports directly
```

---

# C. None Network

No networking at all.

Fully isolated container.

---

# D. Overlay Network

Used for:

- Docker Swarm
- Multi-host communication

Very important concept later in Kubernetes networking.

---

# 4. Docker Volumes ⭐⭐⭐

Containers are ephemeral.

If a container dies:

> Filesystem changes disappear.

Need persistent storage.

Docker volumes provide:

# Persistent storage

---

# Example

Suppose a database container runs without volumes:

```text
Container deleted
→ Data lost
```

Very bad for databases.

---

# Volume Example

Create volume:

```bash
docker volume create postgres-data
```

Mount it:

```bash
-v postgres-data:/var/lib/postgresql/data
```

Now the data survives container restarts.

---

# 5. Docker Registry ⭐

A registry is where images are stored.

Examples:

- Docker Hub
- Amazon ECR
- Google GCR
- GitHub GHCR

---

# Flow

```bash
docker pull nginx
```

Docker downloads image layers from the registry.

---

# 6. Docker Build System ⭐

The build system converts source code into Docker images.

Using:

# Dockerfile

---

# Example

```dockerfile
FROM node:20

COPY . .

RUN npm install

CMD ["npm", "start"]
```

Then run:

```bash
docker build .
```

This creates an image.

---

# 7. Docker Engine (`dockerd`) ⭐⭐⭐

This is the main Docker daemon.

It manages:

- Images
- Containers
- Networks
- Volumes
- APIs
- Lifecycle management

The Docker CLI communicates with:

# `dockerd`

---

# 8. containerd ⭐

`containerd` is a lower-level runtime manager.

It handles:

- Container lifecycle
- Image management
- OCI runtime interactions

---

# 9. runc ⭐⭐⭐

`runc` is the low-level OCI runtime.

It ACTUALLY:

- Creates namespaces
- Configures cgroups
- Launches isolated processes

This is the closest thing to:

> “Real container creation.”

---

# 10. Docker Compose ⭐

Docker Compose is higher-level orchestration for:

- Multiple containers
- Networking
- Configurations
- Dependencies

on ONE machine.

---

# Real Full Stack ⭐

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
```

Supporting systems include:

- Networking
- Volumes
- Registries
- Build system

---

# MOST Important Docker Components ⭐

If you remember ONLY these:

| Component | Purpose |
|---|---|
| Image | Blueprint |
| Container | Running isolated process |
| Network | Communication |
| Volume | Persistent storage |
| Registry | Image storage |
| Dockerfile | Build instructions |
| Compose | Multi-container orchestration |
| containerd | Runtime manager |
| runc | Low-level container creator |

then you already understand Docker better than many developers.

---

# VERY Important Final Connection ⭐

Docker mostly manages:

> One machine.

Kubernetes later takes these SAME concepts:

- Networking
- Storage
- Containers
- Orchestration

and scales them across:

> Many machines/nodes.