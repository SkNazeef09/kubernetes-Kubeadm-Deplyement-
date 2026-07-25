# Kubernetes Deployment with kubeadm

Two methods for bootstrapping a Kubernetes cluster (1 master + 2 workers) using `kubeadm`. Both launch the same 3-node topology but differ in container runtime setup and Kubernetes version/package source.

## Table of Contents

- [Cluster Layout](#cluster-layout)
- [Choosing a Method](#choosing-a-method)
- [Common: Initialize Hostnames](#common-initialize-hostnames)
- [Method 1: Docker Engine + containerd (K8s v1.27)](#method-1-docker-engine--containerd-k8s-v127)
  - [1. Set Up Docker Engine and containerd](#1-set-up-docker-engine-and-containerd)
  - [2. Install kubeadm, kubectl, and kubelet](#2-install-kubeadm-kubectl-and-kubelet)
  - [3. Initialize the Control Plane](#3-initialize-the-control-plane)
  - [4. Configure kubectl for a Non-Root User](#4-configure-kubectl-for-a-non-root-user)
  - [5. Install the Calico Network Add-on](#5-install-the-calico-network-add-on)
  - [6. Join the Worker Nodes](#6-join-the-worker-nodes)
  - [7. Verify the Cluster](#7-verify-the-cluster)
- [Method 2: containerd + Docker Shim (K8s v1.30)](#method-2-containerd--docker-shim-k8s-v130)
  - [1. Prep the System and Disable Swap](#1-prep-the-system-and-disable-swap)
  - [2. Install and Configure containerd](#2-install-and-configure-containerd)
  - [3. Install kubeadm, kubectl, and kubelet](#3-install-kubeadm-kubectl-and-kubelet-1)
  - [4. Initialize the Control Plane](#4-initialize-the-control-plane-1)
  - [5. Install the Calico Network Add-on](#5-install-the-calico-network-add-on-1)
  - [6. Join the Worker Nodes](#6-join-the-worker-nodes-1)
- [References](#references)

---

## Cluster Layout

Launch 3 nodes: **1 master** and **2 workers**.

| Role     | Hostname     |
|----------|--------------|
| Master   | k8s-master   |
| Worker 1 | k8s-worker1  |
| Worker 2 | k8s-worker2  |

## Choosing a Method

| | Method 1 | Method 2 |
|---|---|---|
| Kubernetes version | v1.27.0 | v1.30 (latest patch) |
| Package repo | Legacy `apt.kubernetes.io` | New `pkgs.k8s.io` community-owned repo |
| Container runtime | Docker Engine + containerd (manual APT repo setup) | `containerd` package (Ubuntu repo) + `docker.io` |
| Cgroup driver | Default | Explicitly set to `systemd` |
| `/etc/hosts` entries | Yes | Not required (uses hostname resolution / DNS) |

Pick one method per cluster — don't mix steps between them.

---

## Common: Initialize Hostnames

On each node, set its hostname, then exit and reconnect for the change to take effect:

```bash
# Master
sudo hostnamectl set-hostname k8s-master

# Worker 1
sudo hostnamectl set-hostname k8s-worker1

# Worker 2
sudo hostnamectl set-hostname k8s-worker2
```

---

## Method 1: Docker Engine + containerd (K8s v1.27)

### 1. Set Up Docker Engine and containerd

Run on **every node**.

Add `/etc/hosts` entries so nodes can resolve one another:

```bash
sudo nano /etc/hosts
```

```
172.31.39.255 m1
172.31.33.196 w1
172.31.37.69  w2
```

Load kernel modules and sysctl settings:

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

Install Docker Engine:

```bash
sudo apt-get update && sudo apt-get install -y \
  ca-certificates curl gnupg lsb-release apt-transport-https

sudo mkdir -m 0755 -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update

VERSION_STRING=5:23.0.1-1~ubuntu.20.04~focal
sudo apt-get install -y \
  docker-ce=$VERSION_STRING \
  docker-ce-cli=$VERSION_STRING \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin

sudo usermod -aG docker $USER
```

Configure containerd and disable swap:

```bash
# Ensure 'disabled_plugins' is commented out in config.toml
sudo sed -i 's/disabled_plugins/#disabled_plugins/' /etc/containerd/config.toml
sudo systemctl restart containerd

sudo swapoff -a
```

### 2. Install kubeadm, kubectl, and kubelet

Run on **every node**.

```bash
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

cat << EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF

sudo apt-get update && sudo apt-get install -y \
  kubelet=1.27.0-00 \
  kubeadm=1.27.0-00 \
  kubectl=1.27.0-00

sudo apt-mark hold kubelet kubeadm kubectl
```

### 3. Initialize the Control Plane

Run **only on the master node**:

```bash
sudo kubeadm init --pod-network-cidr 192.168.0.0/16 --kubernetes-version 1.27.0
```

### 4. Configure kubectl for a Non-Root User

Run **on the master node**:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

kubectl get nodes
```

### 5. Install the Calico Network Add-on

Run **on the master node**:

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml
```

### 6. Join the Worker Nodes

Generate the join command **on the master node**:

```bash
kubeadm token create --print-join-command
```

Copy and run the printed `kubeadm join ...` command on **each worker node**.

### 7. Verify the Cluster

Back on the master node:

```bash
kubectl get nodes
```

---

## Method 2: containerd + Docker Shim (K8s v1.30)

### 1. Prep the System and Disable Swap

Run on **every node**.

```bash
sudo apt update -y && sudo apt dist-upgrade -y

sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

### 2. Install and Configure containerd

Run on **every node**.

```bash
sudo apt install -y apt-transport-https ca-certificates curl
sudo apt install -y containerd

sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml

# Use the systemd cgroup driver
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

sudo systemctl restart containerd
sudo systemctl enable containerd

sudo apt install docker.io -y
```

### 3. Install kubeadm, kubectl, and kubelet

Run on **every node**.

```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/kubernetes-apt-keyring.gpg

echo "deb https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo systemctl enable kubelet
```

### 4. Initialize the Control Plane

Run **only on the master node**:

```bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### 5. Install the Calico Network Add-on

Run **on the master node**:

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.1/manifests/calico.yaml

kubectl get pods -n kube-system
```

### 6. Join the Worker Nodes

Generate the join command **on the master node**:

```bash
kubeadm token create --print-join-command
```

Copy and run the printed `kubeadm join ...` command on **each worker node**, then verify from the master:

```bash
kubectl get nodes
```

---

## References

- [kubeadm Installation Guide](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Creating a Cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- [Docker Engine Installation (Ubuntu)](https://docs.docker.com/engine/install/ubuntu/)
- [containerd Getting Started](https://github.com/containerd/containerd/blob/main/docs/getting-started.md)
- [Kubernetes Package Repositories (pkgs.k8s.io)](https://kubernetes.io/blog/2023/08/15/pkgs-k8s-io-introduction/)
- [Calico Networking for Kubernetes](https://docs.tigera.io/calico/latest/getting-started/kubernetes/)
