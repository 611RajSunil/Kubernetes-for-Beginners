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
- Follow [Lab 06: Kubernetes Installation with kubeadm](k8s/labmanuals/lab06-install-kubernetes-kubeadm.md)

> **Note:** This repository targets standalone kubeadm clusters where you have full control-plane access. Many labs require multi-node scheduling, direct etcd access, or node-level operations that managed services (EKS, GKE, AKS) or single-node tools (minikube) do not support. For local experimentation without VMs, [Lab 05: Kind](k8s/labmanuals/lab05-install-kind-local-kubernetes.md) works for most labs except cluster administration and node-specific exercises.

### 3. Work Through Labs

```bash
git clone https://github.com/devopscert202/k8sforbeginners.git
cd k8sforbeginners

# Open a lab manual
cat k8s/labmanuals/lab01-basics-creating-pods.md

# Apply the referenced YAML
kubectl apply -f k8s/labs/basics/apache1.yaml

# Observe results
kubectl get pods -o wide

# Experiment, break things, fix them, move to the next lab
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

## Quick Links

| Resource | Link |
|----------|------|
| Lab Manuals (start here) | [k8s/labmanuals/README.md](k8s/labmanuals/README.md) |
| Interactive HTML catalog | [devopscert202.github.io/.../index.html](https://devopscert202.github.io/k8sforbeginners/k8s/html/index.html) |
| kubectl reference | [k8s/docs/basics/kubectl-reference.md](k8s/docs/basics/kubectl-reference.md) |
| YAML basics | [k8s/docs/basics/yaml-basics.md](k8s/docs/basics/yaml-basics.md) |
| Architecture overview | [k8s/docs/basics/k8s-architecture.md](k8s/docs/basics/k8s-architecture.md) |
| Troubleshooting | [k8s/docs/troubleshooting/k8s-issues.md](k8s/docs/troubleshooting/k8s-issues.md) |
| Kubernetes official docs | [kubernetes.io/docs](https://kubernetes.io/docs/) |
| kubectl cheat sheet | [kubernetes.io cheat sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/) |

---
