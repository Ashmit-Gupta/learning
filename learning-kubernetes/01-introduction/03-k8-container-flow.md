# Modern Kubernetes Container Flow

This is the real modern Kubernetes flow from top to bottom.

---

# Step 1 — User Sends Desired State

You write something like:

```yaml
apiVersion: apps/v1
kind: Deployment

spec:
  replicas: 3
```

Then apply it:

```bash
kubectl apply -f deployment.yaml
```

You are NOT saying:

> “Start container now.”

You are saying:

> “I want this desired state.”

This is one of the BIGGEST concepts in Kubernetes.

---

# Step 2 — API Server Receives Request

The request goes to:

# `kube-apiserver`

It is the central hub of Kubernetes.

The API Server:

- Validates requests
- Authenticates users
- Authorizes actions
- Stores cluster state
- Exposes Kubernetes APIs

Then it saves the desired state into:

# `etcd`

---

# Step 3 — etcd Stores Cluster State

`etcd` is the distributed database of Kubernetes.

It stores:

- Deployments
- Pods
- Services
- Secrets
- Cluster state

Think of it as:

> Kubernetes memory/database.

---

# Very Important

Only the API Server communicates directly with `etcd`.

Other Kubernetes components interact through the API Server.

---

# Step 4 — Scheduler Watches API Server

Now:

# `kube-scheduler`

sees:

> “A new Pod needs to run.”

The scheduler decides:

- Which node/server is best

based on factors like:

- CPU availability
- Memory availability
- Taints/tolerations
- Affinity rules
- Resource constraints

Then the scheduler writes the decision BACK to:

# API Server

---

# Important

The scheduler does NOT directly start containers.

It only selects the appropriate node.

---

# Step 5 — kubelet Watches API Server

Each worker node runs:

# `kubelet`

`kubelet` constantly watches the API Server.

When kubelet sees:

> “A Pod is assigned to my node”

it begins creating the Pod.

---

# Step 6 — kubelet Uses CRI

`kubelet` does NOT directly create containers.

Instead it communicates through:

# CRI (Container Runtime Interface)

Flow:

```text
kubelet
    ↓
CRI
```

CRI is simply:

> A standard communication interface/API.

---

# Step 7 — containerd Receives Request

Now:

# `containerd`

receives instructions like:

- Pull image
- Create container
- Start container

`containerd` is the actual runtime manager.

---

# Step 8 — containerd Uses runc

`containerd` then calls:

# `runc`

`runc` is extremely low-level.

It directly interacts with:

- Linux namespaces
- cgroups
- Process isolation
- Filesystem isolation

This is where the container is ACTUALLY created.

---

# Step 9 — Linux Kernel Runs Container

Finally:

# Linux Kernel

provides:

- Isolation
- Resource limits
- Networking
- Process separation

Containers are fundamentally:

> Isolated Linux processes.

They are NOT virtual machines.

---

# Complete Real Flow

```text
User (kubectl)
        ↓
API Server
        ↓
etcd stores desired state
        ↓
Scheduler selects node
        ↓
API Server updated
        ↓
kubelet watches API Server
        ↓
CRI
        ↓
containerd
        ↓
runc
        ↓
Linux Kernel
        ↓
Container Running
```

---

# MOST IMPORTANT UNDERSTANDING ⭐

Kubernetes itself:

> Does NOT directly run containers.

Kubernetes is mainly responsible for:

- Orchestration
- Scheduling
- Reconciliation
- Cluster management

Actual container creation happens much lower in the stack.

---

# The Real Responsibility Split

| Layer | Responsibility |
|---|---|
| Kubernetes | Orchestration |
| kubelet | Node agent |
| CRI | Runtime communication standard |
| containerd | Container management |
| runc | Container creation |
| Linux Kernel | Isolation and execution |

---

# Final Mental Model

Think of Kubernetes as:

> A distributed control system.

And think of `containerd` and `runc` as:

> The actual machinery executing workloads underneath.