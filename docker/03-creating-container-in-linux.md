# How Linux Actually Creates Containers

You create containers in Linux by combining several kernel features together:

- Namespaces
- cgroups
- Filesystem isolation
- Process execution

At the lowest level, a container is basically:

> Linux creating an isolated process environment.

Let’s build this step-by-step from real Linux behavior.

---

# Step 1 — Normal Process Creation

Suppose you run:

```bash
python app.py
```

Linux performs operations like:

- Creates a process
- Allocates memory
- Schedules CPU time
- Assigns a PID
- Runs the executable

This is normal process execution.

---

# Step 2 — Add Isolation (Namespaces)

Linux provides a syscall called:

# `clone()`

This is similar to:

```text
fork()
```

but with isolation options.

Using `clone()`, Linux can create:

- Isolated PID namespace
- Isolated network namespace
- Isolated mount namespace
- Isolated hostname
- And more

---

# Example Using `unshare`

Linux already provides tools exposing namespace functionality.

Example:

```bash
unshare --pid --fork --mount-proc bash
```

---

# What Happens Here?

Linux creates:

- New PID namespace
- New process tree
- Isolated `/proc`

Now inside the shell:

```bash
ps aux
```

shows only processes inside that namespace.

You already created:

> A primitive container.

---

# Step 3 — Add Filesystem Isolation

The process still sees the host filesystem.

Need isolation.

Linux uses:

- `chroot`
- Mount namespaces
- `pivot_root`

---

# Example

Create a root filesystem:

```bash
mkdir rootfs
```

Put a minimal Linux filesystem there.

Then run:

```bash
chroot rootfs /bin/bash
```

Now the shell thinks:

```text
rootfs = /
```

This isolates the filesystem view.

---

# Step 4 — Add Network Isolation

Linux creates:

# Network namespaces

Now the process gets:

- Its own interfaces
- Its own routing table
- Its own ports

---

# Example

Using:

```bash
ip netns add myns
```

creates an isolated network namespace.

Inside it:

- Own localhost
- Own IP addresses
- Own firewall rules

---

# Step 5 — Add Resource Limits (cgroups)

Without limits:

> A process can consume the entire machine.

Linux uses:

# cgroups (Control Groups)

---

# Example

Linux can enforce:

```text
- Limit RAM to 512MB
- Limit CPU to 2 cores
```

Now the process is constrained.

---

# Step 6 — Start the Process

Finally Linux runs:

```bash
/bin/bash
```

or:

```bash
node app.js
```

inside all those isolated contexts.

That isolated process becomes:

# The container

---

# So Container Creation is Basically ⭐

```text
Create process
+ isolate visibility
+ isolate filesystem
+ isolate networking
+ apply resource limits
= container
```

---

# But Doing This Manually is VERY Hard

You would need to manually configure:

- Namespace setup
- cgroup setup
- Virtual networking
- Root filesystem creation
- Overlay mounts
- Image handling

This becomes extremely complicated.

---

# This is Why Docker Exists ⭐

Docker automates ALL of this.

Instead of manually performing:

- `clone()`
- `unshare()`
- `mount()`
- `cgroups()`
- Network setup

you simply run:

```bash
docker run nginx
```

Docker internally performs all Linux setup automatically.

---

# Modern Container Creation Flow

Today the flow usually looks like:

```text
Docker / containerd
        ↓
runc
        ↓
Linux kernel features
```

---

# What `runc` Actually Does ⭐

`runc` is the low-level container runtime.

It:

- Creates namespaces
- Configures cgroups
- Mounts filesystems
- Starts processes

`runc` is extremely close to the actual Linux container primitives.

---

# Docker Does NOT Directly Create Containers

This is very important.

Docker mainly provides:

- Tooling
- APIs
- Image management
- Developer experience

Actual low-level isolation is usually handled by:

# `runc`

---

# Real Modern Stack

```text
Docker CLI
    ↓
Docker Engine
    ↓
containerd
    ↓
runc
    ↓
Linux kernel
```

---

# Minimal Real Container Example

You can manually create a tiny primitive container.

Example:

```bash
unshare --pid --net --mount --uts --ipc --fork bash
```

Now the shell has:

- Isolated hostname
- Isolated processes
- Isolated networking

---

# Change Hostname

Inside the shell:

```bash
hostname mycontainer
```

This hostname is only visible inside that namespace.

---

# Check Processes

Run:

```bash
ps aux
```

You will see a tiny isolated process tree.

---

# Important Realization ⭐

Containers are NOT magical objects existing separately inside Linux.

Linux fundamentally only knows:

# Processes

Containers are simply:

> A combination of Linux isolation features applied to processes.

That is the core truth behind containers.