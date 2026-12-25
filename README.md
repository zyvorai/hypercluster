<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="HyperCluster: Kubernetes on your own metal. Cluster lifecycle over SSH, with Kubespray underneath.">

<p align="center"><b>From bare Linux nodes to a Kubernetes cluster you can scale and upgrade, driven by one file.</b></p>

[![Release](https://img.shields.io/github/v/release/zyvorai/hypercluster?label=release&color=0071e3)](https://github.com/zyvorai/hypercluster/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Download](https://github.com/zyvorai/hypercluster/releases/latest) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/hypercluster/) &nbsp;·&nbsp; [Customer manual](docs/customer/README.md) &nbsp;·&nbsp; [Pricing](https://zyvor.dev/hypercluster/pricing)

</div>

> **Closed source.** This repository holds the customer documentation for HyperCluster; the source is private. The notarized Desktop app for Apple Silicon is a 30-day trial on the [releases page](https://github.com/zyvorai/hypercluster/releases/latest).

<a id="get-it"></a>

## Quickstart

You need an Apple Silicon Mac with macOS 11 or later, the tooling in [Requirements](docs/guide.md#requirements), and Linux nodes you can reach over SSH without a password.

1. Download the DMG and its `.sha256` file from the [latest release](https://github.com/zyvorai/hypercluster/releases/latest), and compare `shasum -a 256` of the DMG with it.
2. Drag **Hypercluster** into **Applications**, open it and accept the Zyvor licence. The 30-day trial starts on this Mac.
3. Click **New Cluster**, choose Quick Deploy or Cluster Studio, run preflight, deploy, then fetch the kubeconfig to `~/.kube/`.

The same steps as commands. The DMG installs the app only and does not put a `hypercluster` command on your `PATH`:

```bash
hypercluster wizard           # write cluster.conf interactively
hypercluster preflight        # verify local tools and SSH to every node
hypercluster deploy           # preflight + init + Kubespray cluster.yml
hypercluster fetch-kubeconfig # copy admin.conf from the first control-plane node
```

**Hypercluster never locks you out.** When the trial ends, or a licence key expires, every feature keeps working; the app only shows that it is unlicensed. Keys are checked on your Mac; nothing is sent to Zyvor.

## What you get

<table>
<tr>
<td width="50%" valign="top">

**One file**<br>
Nodes, SSH access, Kubernetes version, container manager and CNI live in `cluster.conf`.

</td>
<td width="50%" valign="top">

**Every lifecycle step is a command**<br>
Preflight, deploy, scale, upgrade, remove-node, kubeconfig, destroy, status and health. `-n` is a dry run.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Kubespray or k3s**<br>
Kubespray is the default; `K8S_DISTRO="k3s"` gives a lightweight lab cluster.

</td>
<td width="50%" valign="top">

**Storage with guardrails**<br>
Disks that hold data are reported ineligible, and `apply` refuses them unless you name each with `--confirm-destroy`.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**KubeVirt and discovery**<br>
Install KubeVirt and CDI; find hosts and VMs from libvirt, Proxmox, VMware, an SSH scan or CSV.

</td>
<td width="50%" valign="top">

**Optional AI help**<br>
Off until you enable it; it calls the provider you configure.

</td>
</tr>
</table>

## How it works

```mermaid
flowchart LR
  C["cluster.conf"] --> H["hypercluster"]
  H --> K["pinned Kubespray release<br/>inventory + group_vars"]
  K -- SSH --> N["your nodes<br/>cluster.yml, scale.yml, upgrade, reset"]
  N -- fetch-kubeconfig --> CFG["admin.conf"]
```

## Documentation

| Topic | Pages |
|---|---|
| Use | [Customer manual](docs/customer/README.md) · [Guide](docs/guide.md) |
| Configure | [cluster.conf](docs/guide.md#configuration) · [CNI options](docs/guide.md#cni-options) |
| Operate | [Security](docs/guide.md#security) · [Uninstall](docs/guide.md#uninstall) |
| Product | [zyvor.dev/hypercluster](https://zyvor.dev/hypercluster) · [sales@zyvor.dev](mailto:sales@zyvor.dev) |

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

HyperCluster is closed source; this repository holds the customer documentation. The Desktop app starts a built-in 30-day trial when you accept the licence.
