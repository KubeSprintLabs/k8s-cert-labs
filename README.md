![Kubernetes Certs Labs. Break and fix labs for CKA and CKS](assets/kubernetes-certs-labs-banner-animated-2560x640.png)

# k8s-cert-labs

**Break it. Fix it. Pass it.**

[![Exam version](https://img.shields.io/badge/exam-v1.37-FF5A2B?labelColor=14181C)](https://kubernetes.io/)
[![CKA track](https://img.shields.io/badge/track-CKA-FF5A2B?labelColor=14181C)](#priority-track-cka-certified-kubernetes-administrator)
[![CKS track](https://img.shields.io/badge/track-CKS-FF5A2B?labelColor=14181C)](#security-track-cks-certified-kubernetes-security-specialist)
[![License: MIT](https://img.shields.io/badge/license-MIT-E9ECEE?labelColor=14181C)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-E9ECEE?labelColor=14181C)](.github/ISSUE_TEMPLATE/)


Practice real-world troubleshooting, Gateway API, RBAC, Pod Security Standards, Supply Chain &amp; Runtime security and more. Plus clean YAML references and exam cheatsheets - built to grow across the CNCF ecosystem.

[⚡ Quick Start](#-quick-start-2-minute-local-multi-node-cluster) ·
[CKA Track](#priority-track-cka-certified-kubernetes-administrator) ·
[CKS Track](#security-track-cks-certified-kubernetes-security-specialist) ·
[YAML References](#-repository-map) ·
[Cheatsheets](#-what-you-get-features--capabilities)

---

## ⚡ Quick Start: 2-Minute Local Multi-Node Cluster

No long theory. Spin up a local 3-node Kubernetes cluster in minutes and start breaking & fixing workloads right away.

### 1. Prerequisites
Install the latest recommended versions before starting the labs:

| Tool | Recommended Version | Official Install Guide |
| :--- | :--- | :--- |
| **Docker** | Engine `29.x` (or Docker Desktop) | [Install Docker Engine](https://docs.docker.com/engine/install/) · [Quick script (Linux)](https://docs.docker.com/get-docker/engine/) |
| **`kubectl`** | `v1.38.0` *(or ±1 minor of cluster)* | [Linux / macOS / Windows docs](https://kubernetes.io/docs/tasks/tools/) · [Check latest](https://dl.k8s.io/release/stable.txt) |
| **`kind`** | `v0.33.0` *(default K8s `v1.37.0`)* | [kind Quick Start](https://kind.sigs.k8s.io/docs/user/quick-start/) · [GitHub Releases](https://github.com/kubernetes-sigs/kind/releases) |

<details>
<summary><b>Fast CLI Install (Linux x86_64)</b></summary>

```bash
# 1. Docker Engine (quick script)
curl -fsSL https://get.docker.com | sudo sh

# 2. kubectl (latest stable v1.38.x)
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl && rm kubectl

# 3. kind v0.33.0
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind
```

#### ✅ Verify Your Installation
Run these commands to confirm all three tools are installed and ready:

```bash
docker --version && docker info --format '{{.ServerVersion}}'
kubectl version --client
kind version
```

**Expected output (similar to):**
```text
Docker version 29.x.x, build ...
29.x.x
Client Version: v1.38.x
Kustomize Version: v5.x.x
kind v0.33.0 go1.2x.x linux/amd64   # (or darwin/arm64 on Apple Silicon)
```
</details>

<details>
<summary><b>Fast CLI Install on macOS (Homebrew)</b></summary>

```bash
# 1. Docker Desktop (open the Docker app once after install to start the daemon)
brew install --cask docker

# 2. kubectl (latest stable v1.38.x)
brew install kubectl

# 3. kind (latest stable)
brew install kind
```

#### ✅ Verify Your Installation
Run these commands to confirm all three tools are installed and ready:

```bash
docker --version && docker info --format '{{.ServerVersion}}'
kubectl version --client
kind version
```

**Expected output (similar to):**
```text
Docker version 29.x.x, build ...
29.x.x
Client Version: v1.38.x
Kustomize Version: v5.x.x
kind v0.33.0 go1.2x.x linux/amd64   # (or darwin/arm64 on Apple Silicon)
```

> **Troubleshooting tip:** If `docker info` prints `Cannot connect to the Docker daemon`, start the Docker Desktop app (macOS) or run `sudo systemctl start docker` (Linux) before creating the `kind` cluster.
</details>


### 2. Clone & Boot Your Cluster
```bash
git clone https://github.com/KubeSprintLabs/k8s-cert-labs.git
cd k8s-cert-labs

# Create a 3-node cluster (1 control-plane + 2 workers)
kind create cluster --name kubesprint --config 00-setup/kind-cluster-config.yaml

# Verify all nodes are Ready
kubectl get nodes -o wide
```

### 3. Exam Speed Habits (`kubectl`)
```bash
alias k=kubectl
export do="--dry-run=client -o yaml"
```
*(See `00-setup/kubectl-aliases-and-kuberc.md` for full speed tips and `kuberc` GA setup.)*

### 4. Cleanup
```bash
kind delete cluster --name kubesprint
```

---

## ✨ What You Get (Features & Capabilities)

- **Reproducible Broken Clusters:** Real-world outage and misconfiguration labs you can spin up and reset in seconds via `setup.sh`.
- **Anti-Spoiler Solutions:** Every lab isolates its root cause analysis, verification commands, and final fix inside a dedicated `solution/` folder.
- **Copy-Paste YAML Field Manual:** Clean, validated reference manifests organized by Kubernetes resource type (`references/`).
- **Searchable Markdown Cheatsheets:** Fast-lookup troubleshooting flows and comparison tables (e.g., `CrashLoopBackOff`, `PV/PVC/StorageClass`) stored in `00-setup/cheatsheets/`.
- **Kubernetes v1.38+ Security Watch:** Hands-on coverage of emerging exam and production topics (`kuberc` GA, `seccompProfile.type: OCI`, OIDC/RSA key updates).

---

## How Each Lab Works

Every scenario inside `cka/` and `cks/` is self-contained and follows the same 3-part layout:
1. **`README.md`** — Problem statement, constraints, and optional hints.
2. **`setup.sh`** — Injects the broken state or security flaw into your local cluster.
3. **`solution/fix.md`** — Step-by-step diagnosis, exact `kubectl` commands, and verified fix.

```bash
# Example workflow
cd cka/01-workloads-and-scheduling/hpa-pending-pod
bash setup.sh          # Break the cluster
# ... diagnose and fix the issue ...
cat solution/fix.md    # Verify your solution
```

---
<a id="target-skills--certification-roadmap"></a>
## 🎯 Target Skills & Certification Roadmap

### Priority Track: CKA (Certified Kubernetes Administrator)
Aligned with the latest CNCF curriculum updates, giving **first priority to newly emphasized and high-weight domains**:

| Domain | Weight | Target Skills & Priority Focus |
| :--- | :---: | :--- |
| **Troubleshooting** | **30%** | *Top Priority:* Multi-component failures, `CrashLoopBackOff`, `ImagePullBackOff`, DNS/networking debugging, Metrics Server & CRI log access |
| **Cluster Architecture, Install & Config** | **25%** | `kubeadm` setup & upgrades, `etcd` backup/restore, **Advanced RBAC**, **Pod Security Standards (PSS)** |
| **Services & Networking** | **20%** | *New Field Priority:* **Gateway API** (`GatewayClass`, `Gateway`, `HTTPRoute`), Ingress, Services, CoreDNS, NetworkPolicies |
| **Workloads & Scheduling** | **15%** | Deployments, StatefulSets, DaemonSets, Jobs, HPA, PDB, requests/limits, node affinity, taints & tolerations |
| **Storage** | **10%** | *Enhanced Focus:* **Custom StorageClasses & Dynamic Provisioning**, PV/PVC binding modes, volume troubleshooting |

### Security Track: CKS (Certified Kubernetes Security Specialist)

| Domain | Weight | Target Skills |
| :--- | :---: | :--- |
| **Minimize Microservice Vulnerabilities** | **20%** | PSS (`restricted`/`baseline`), SecurityContexts, Secrets management, sandboxing, mTLS |
| **Supply Chain Security** | **20%** | Minimal base images, SBOMs, `trivy`, `cosign`, static manifest analysis, admission policies |
| **Monitoring, Logging & Runtime Security** | **20%** | Threat detection, Falco rules, runtime immutability, Kubernetes Audit Logs |
| **Cluster Setup** | **15%** | Default-deny NetworkPolicies, CIS Benchmarks (`kube-bench`), Ingress with TLS |
| **Cluster Hardening** | **15%** | Least-privilege RBAC, ServiceAccount hardening, API server restrictions, safe upgrades |
| **System Hardening** | **10%** | Least-privilege host OS, IAM, minimizing network surface, `AppArmor`, `seccomp` |

> **Planned Expansions:** `CKAD`, `KCNA`, `KCSA`, `Openshift`, and `GitOps (ArgoCD)`.

---

## 📂 Repository Map

```text
k8s-cert-labs/
├── README.md                        # Quick Start, target skills & roadmap
├── LICENSE                          # MIT License
├── .github/
│   ├── workflows/                   # Automated YAML validation (yamllint / kubeconform)
│   └── ISSUE_TEMPLATE/              # Bug reports & new scenario suggestions
├── 00-setup/                        # Kind cluster config, kubectl aliases, Markdown cheatsheets
├── cka/                             # CKA labs organized by exam domain
│   ├── 01-workloads-and-scheduling/
│   ├── 02-cluster-maintenance/
│   └── 03-storage/
├── cks/                             # CKS labs organized by security domain
│   ├── 01-pod-security/
│   ├── 02-networking/
│   ├── 03-rbac-least-privilege/
│   └── 04-k8s-v138-security-watch/
└── references/                      # Clean, copy-paste-ready YAML templates
    ├── workloads/
    ├── security/
    └── cluster/
```

---

## 🤝 Contributing, Roadmap & License

Found a broken manifest, a typo, or a real-world Kubernetes outage you'd like to turn into a lab?
- **Suggest a scenario:** Open an Issue using the templates in `.github/ISSUE_TEMPLATE/`.
- **Submit a fix or lab:** Fork the repo, add your scenario following the 3-file anatomy, and open a Pull Request.

**License:** This project is licensed under the [MIT License](LICENSE).

---

Independent project. Not affiliated with or endorsed by The Linux Foundation or CNCF. Kubernetes is a registered trademark of The Linux Foundation.
