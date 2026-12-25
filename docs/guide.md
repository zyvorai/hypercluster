# HyperCluster guide

What HyperCluster does, what it needs, and how to configure and remove it.

[Back to the README](../README.md)

## What is HyperCluster?

Kubernetes bring-up with Kubespray is powerful but raw: inventory files, `group_vars`, Ansible configuration and kubeconfig retrieval all need manual wiring. HyperCluster wraps the full Kubespray lifecycle behind a single `cluster.conf`.

**HyperCluster Desktop**, a native macOS app for Apple Silicon, adds a visual Cluster Studio on top of the same engine: a create wizard, a node topology canvas and health views. Everything runs over SSH. There is no cloud provider requirement.

## Highlights

- **One file.** Nodes, SSH access, Kubernetes version, container manager and CNI live in `cluster.conf`. `hypercluster wizard` writes it interactively.
- **Every lifecycle step is a command.** `preflight`, `deploy`, `scale`, `upgrade`, `remove-node`, `fetch-kubeconfig`, `merge-kubeconfig`, `destroy`, `status`, `health`. Add `-n` for a dry run; several commands accept `--json`.
- **Kubespray or k3s.** The Kubespray path is the default; set `K8S_DISTRO="k3s"` for a lightweight lab cluster with Cilium, cert-manager, MetalLB and KubeVirt with CDI.
- **Storage with guardrails.** `storage inventory`, `plan`, `apply` and `teardown` for local-path, lvm-raw and rook-ceph. Disks that hold data are reported ineligible, and `apply` refuses them unless you name each one with `--confirm-destroy`.
- **KubeVirt when you want VMs.** Install the operator and CDI, list VMs and templates, preview a VM create.
- **Discovery.** Find hosts and VMs from libvirt, Proxmox, VMware, an SSH scan or a CSV.
- **Optional AI help.** Ask Zyra in the desktop app is off until you enable it. It calls the provider you configure (an OpenAI-compatible API, Anthropic or a local Ollama); the key is kept in the macOS keychain.

## How it works

```
cluster.conf  ->  hypercluster  ->  Kubespray (Ansible)  ->  your nodes, over SSH
                                    |
                                    |- clones the pinned Kubespray release (KUBESPRAY_VERSION)
                                    |- generates the inventory and group_vars
                                    |- cluster.yml | scale.yml | upgrade | reset
                                    '- fetch-kubeconfig copies admin.conf from the first control-plane node
```

## At a glance

| Area | Detail |
|------|--------|
| **Engine** | Kubespray v2.32.0 (Ansible), pinned by `KUBESPRAY_VERSION` |
| **Kubernetes** | v1.36.4 by default, set with `KUBE_VERSION` |
| **Container manager** | Podman (default), containerd or Docker |
| **CNI** | Cilium (default), Calico, Flannel or kube-ovn |
| **Distribution** | Kubespray (default) or k3s, set with `K8S_DISTRO` |
| **Desktop** | Apple Silicon, macOS 11 or later (tested on macOS 27), 30-day trial |

Values above are the defaults in the `cluster.conf` example shipped with HyperCluster 0.2.0.

## Requirements

| Requirement | Details |
|-------------|---------|
| **Your Mac (Desktop)** | Apple Silicon (arm64), macOS 11 or later |
| **Mac tooling** | bash 5, Python 3.11+, Ansible, `kubectl`, `helm`, `ssh` and `git`, typically installed with Homebrew. The installer's documentation describes a setup script. |
| **Cluster nodes** | Linux nodes reachable over SSH (bare metal, VMs or cloud instances) |
| **SSH key** | Passwordless SSH from your Mac to each node |
| **Internet** | Needed during deploy, to pull Kubernetes images onto the nodes |

## Configuration

All settings live in a single `cluster.conf`. An abridged example:

```bash
KUBESPRAY_VERSION="v2.32.0"
K8S_DISTRO="kubespray"              # kubespray | k3s

KUBE_VERSION="v1.36.4"
CONTAINER_MANAGER="podman"          # podman | containerd | docker
CNI_PLUGIN="cilium"                 # cilium | calico | flannel | kube-ovn

# Pod / service CIDRs (must not overlap with the node network)
KUBE_PODS_SUBNET="10.233.64.0/18"
KUBE_SERVICE_ADDRESSES="10.233.0.0/18"

SSH_USER="root"
SSH_KEY="$HOME/.ssh/id_rsa"

# Nodes (space-separated IPv4 addresses)
CONTROL_PLANE_IPS="192.168.1.100"
WORKER_IPS="192.168.1.101 192.168.1.102"
```

The Desktop app generates and edits the cluster configuration visually; manual editing is optional.

## CNI options

| CNI | When to choose |
|-----|---------------|
| **Cilium** | eBPF-native networking; recommended with PacketWolf for policy-heavy KubeVirt workloads |
| **Calico** | Proven BGP-capable option for production bare metal |
| **Flannel** | Simple overlay; good for lab and single-site clusters |
| **kube-ovn** | SDN overlay for multi-tenant or OpenStack-adjacent deployments |

## Suite integration

HyperCluster is the cluster substrate for the full Zyvor product suite:

```
Export → Convert → Inspect → HyperCluster (K8s) → Deploy VMs → Manage → Observe
```

| Product | Role after HyperCluster |
|---------|------------------------|
| [Zyvor Zyrion](https://zyvor.dev/zyrion) | KubeVirt control plane on the cluster |
| [Veyron](https://zyvor.dev/veyron) | KubeVirt VM command center |
| [PacketWolf](https://zyvor.dev/packetwolf) | Kernel-native network intelligence |
| [Forge](https://zyvor.dev/forge) | AI infrastructure on Kubernetes |
| [IronWolf](https://zyvor.dev/ironwolf) | Metal3 bare-metal automation |

## Security

| Property | Detail |
|----------|--------|
| Node access | Over SSH, using Kubespray and Ansible |
| Credentials | SSH key paths are set in `cluster.conf` and stay on your Mac; the optional AI provider key is stored in the macOS keychain |
| kubeconfig | Copied from the first control-plane node over SSH |
| AI assistant | Off by default. When you enable it, requests go to the provider you configure |

## Uninstall

Quit Hypercluster and delete it from Applications. This does not touch any cluster you deployed.

Deleting the app leaves your data on the Mac. To remove it, delete:

- `~/Library/Application Support/Hypercluster/` (the cluster list, your saved `cluster.conf` files and history)
- `~/Library/WebKit/dev.hypercluster.desktop/` and `~/Library/Caches/dev.hypercluster.desktop/`
- `~/.hypercluster/license-acceptance.json`, and `~/.hypercluster/licence.key` if you entered a licence key

The trial record (`~/.hypercluster/trial.json` and a Keychain item) is meant to stay, so reinstalling does not start a new trial.

## Version history

| Version | Date | Changes |
|---------|------|---------|
| **0.2.1** | 2026-12 | Cluster edits are no longer lost when the app is relaunched; fixed a crash when opening Instruments; removed clusters no longer come back; trailing comments in cluster.conf are kept |
| **0.2.0** | 2026-11 | First public notarized DMG (trial). Offline licence keys that never disable features, no default web-console password, web console binds to localhost by default, Kubespray v2.32.0, Kubernetes v1.36.4 default |
| **0.1.0** | 2026-06 | Initial release: Desktop app, CLI, Kubespray v2.31.0, Kubernetes v1.35.4 default, four CNIs, k3s path, storage commands |
