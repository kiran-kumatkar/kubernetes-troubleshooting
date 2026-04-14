# Kubernetes Troubleshooting Lab — Pods Not Schedulable

> A hands-on learning repository covering why Kubernetes pods fail to get scheduled onto nodes, and how to diagnose and fix each scenario using a local Kind cluster on Windows.

---

## Overview

One of the most common operational challenges in Kubernetes is a pod stuck in `Pending` state — meaning the scheduler cannot find a suitable node to place it on. This lab explores the three primary scheduling control mechanisms that cause this behavior, with real command output and screenshots from a local **Kind (Kubernetes in Docker)** cluster on Windows 11.

---

## Repository Structure

```
pending-pods/
│
├── cluster-config.yaml              # Kind cluster definition (multi-node setup)
├── deployment-node-selector.yaml    # Node Selector hands-on
├── node-affinity-preferred.yaml     # Node Affinity — soft rule (preferred)
├── node-affinity-required.yaml      # Node Affinity — hard rule (required)
├── simple-deployment.yml            # Taints & Tolerations hands-on
│
└── screenshots/                     # PowerShell command output screenshots
```

---

## Cluster Setup

The Kind cluster was created using a custom config to simulate a multi-node environment for scheduling experiments.

**File:** `cluster-config.yaml`

```bash
# Create the Kind cluster using config
kind create cluster --config cluster-config.yaml

# Verify nodes are up
kubectl get nodes

# Check node labels (used in Node Selector and Affinity labs)
kubectl get nodes --show-labels
```

---

## Topics Covered

---

### 1. Node Selector

**File:** `deployment-node-selector.yaml`

The simplest form of scheduling control — assigns pods to nodes using a direct key-value label match.

| Concept | Description |
|---|---|
| `nodeSelector` field | Placed in `spec` section of pod/deployment manifest |
| Node labels | Applied via `kubectl label node <node-name> <key>=<value>` |
| Failure behavior | Pod stays `Pending` if no node has the matching label |

**Commands practiced:**

```bash
# Apply the deployment
kubectl apply -f deployment-node-selector.yaml

# Check pod status — will show Pending if label not present
kubectl get pods -o wide

# Add the required label to a node
kubectl label node <node-name> <key>=<value>

# Verify pod is now scheduled
kubectl get pods -o wide

# Describe pod to read the scheduling failure reason
kubectl describe pod <pod-name>
```

**What to look for in `kubectl describe pod`:**
```
0/2 nodes are available: 2 node(s) didn't match Pod's node affinity/selector.
```

---

### 2. Node Affinity

An advanced and flexible evolution of `nodeSelector` — allows rules with operators like `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`.

#### 2a. Required (Hard Rule)

**File:** `node-affinity-required.yaml`

Pod will **not** schedule at all if the affinity condition is not met.

```bash
kubectl apply -f node-affinity-required.yaml

# Pod will be Pending — no node satisfies the required rule
kubectl get pods -o wide
kubectl describe pod <pod-name>
```

#### 2b. Preferred (Soft Rule)

**File:** `node-affinity-preferred.yaml`

Scheduler *tries* to match the condition, but will still schedule the pod even if no node matches.

```bash
kubectl apply -f node-affinity-preferred.yaml

# Pod will schedule even if preferred condition isn't met
kubectl get pods -o wide
```

#### Node Affinity Types — Quick Reference

| Type | Scheduling Behavior | Running Behavior |
|---|---|---|
| `requiredDuringSchedulingIgnoredDuringExecution` | Won't schedule if rule not matched | Keeps running even if node label changes |
| `preferredDuringSchedulingIgnoredDuringExecution` | Best-effort match, always schedules | Keeps running even if node label changes |

---

### 3. Taints and Tolerations

**File:** `simple-deployment.yml`

Taints are placed on **nodes** to repel pods. Tolerations are placed on **pods** to allow scheduling onto tainted nodes.

#### Taint Effects

| Effect | Behavior |
|---|---|
| `NoSchedule` | New pods without a matching toleration will NOT be scheduled |
| `PreferNoSchedule` | Scheduler avoids the node but may still place pods there |
| `NoExecute` | Blocks new pods AND evicts already-running pods without toleration |

**Commands practiced:**

```bash
# Apply the deployment (without toleration first to observe blocking)
kubectl apply -f simple-deployment.yml

# Taint a node
kubectl taint nodes <node-name> key=value:NoSchedule

# Observe pod goes Pending
kubectl get pods -o wide
kubectl describe pod <pod-name>

# Remove taint to verify pod schedules
kubectl taint nodes <node-name> key=value:NoSchedule-

# View taints on all nodes
kubectl describe nodes | grep Taints
```

**What to look for in `kubectl describe pod`:**
```
0/2 nodes are available: 2 node(s) had untolerated taint {key: value}.
```

---

##  General Debugging Approach for Pending Pods

```bash
# Step 1: Find pending pods
kubectl get pods -A | grep Pending

# Step 2: Read the Events section — this tells you exactly why
kubectl describe pod <pod-name>

# Step 3: Inspect node labels and taints
kubectl get nodes --show-labels
kubectl describe nodes | grep -A5 Taints

# Step 4: Fix the manifest or node config and reapply
kubectl apply -f <manifest.yaml>
```

---

## Environment

| Tool | Details |
|---|---|
| OS | Windows 11 |
| Cluster | Kind (Kubernetes in Docker) |
| Shell | PowerShell |
| Config | `cluster-config.yaml` |

---

##  Screenshots

All command outputs and observations are captured in the [`/screenshots`](./screenshots) folder.

---

## Key Takeaways

- **Node Selector** is the simplest form — use it for basic label-based placement.
- **Node Affinity** is more expressive — `required` is a hard block, `preferred` is best-effort.
- **Taints** are node-side repellents; **Tolerations** are pod-side overrides — they always work as a pair.
- `kubectl describe pod` is always the first debugging step — the `Events` section at the bottom tells you exactly why scheduling failed.
- Kind's multi-node setup makes it easy to simulate real scheduling constraints locally without any cloud cost.

---

## Author

**Kiran Kumatkar**  
DevOps Engineer | AWS · Kubernetes · Terraform · CI/CD
