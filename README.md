# Kubernetes-for-Beginner

---------------------------------------------------------

## What Is This Repository?

This repository is a self-contained Kubernetes curriculum built around three pillars:

| Pillar | Location | What It Provides |
|--------|----------|-----------------|
| **Concept Docs** | `k8s/docs/` | The *why* — architecture, theory, comparisons, best practices |

### Who Is This For?

- Beginners learning Kubernetes from scratch
- Engineers preparing for **CKA / CKAD** certification
- Teams onboarding developers onto Kubernetes
- Anyone who prefers learning by doing over reading documentation

---

## How to Use This Repository

### 1. Understand the Three Content Types

**Concept Docs** (`k8s/docs/`) explain *what* something is and *why* it matters. They are reference material — read them when you need background on a topic. Every doc ends with a **Hands-On Labs** section linking to the relevant lab manuals.

### 2. Set Up a Cluster

You need a Kubernetes cluster to follow the labs. The recommended setup:

- **3 Linux VMs** (1 control plane + 2 worker nodes)
- **Ubuntu 22.04** with **2 CPU / 4 GB RAM** per VM (4 CPU / 8 GB recommended)
- **Kubernetes 1.28+** installed via kubeadm


> **Note:** This repository targets standalone kubeadm clusters where you have full control-plane access. Many labs require multi-node scheduling, direct etcd access, or node-level operations that managed services (EKS, GKE, AKS) or single-node tools (minikube) do not support. For local experimentation without VMs, works for most labs except cluster administration and node-specific exercises.

### 3. Work Through Labs

```bash
git clone https://github.com/devopscert202/k8sforbeginners.git
cd k8sforbeginners
```
---

## YAML Manifests (207 Files)

All manifests live under `k8s/labs/` in 18 subdirectories. They are:

- Tested on Kubernetes v1.24–v1.32
- Referenced by lab manuals with direct file links
- Ready to apply: `kubectl apply -f <file>`
- Organized by topic to match the lab structure

---

## Version Compatibility

- Labs tested on **Kubernetes v1.24 through v1.32**
- Modern features (PSS, Gateway API, native sidecars) require **v1.25+** and are marked in their respective labs
- Use a `kubectl` version that matches your cluster's minor version

---

## Environment Requirements

This repository is designed for **standalone kubeadm clusters** in lab or development environments:

- Requires direct control-plane access (etcd backup, cluster upgrades)
- Requires multi-node setup (DaemonSets, affinity, taints/tolerations, scheduling)
- Some labs demonstrate intentionally insecure configurations for educational purposes

Not designed for managed services (EKS, GKE, AKS) or single-node tools (minikube) — though many individual labs will work on any cluster.

---
