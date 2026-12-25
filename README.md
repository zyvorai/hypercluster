<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/hypercluster-banner-dark.png">
  <img src="docs/social/hypercluster-banner-light.png" width="840" alt="HyperCluster: Kubernetes on your own metal. Cluster lifecycle over SSH, with Kubespray underneath.">
</picture>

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

The same steps on the command line:

```bash
hypercluster wizard           # write cluster.conf interactively
hypercluster preflight        # verify local tools and SSH to every node
hypercluster deploy           # preflight + init + Kubespray cluster.yml
hypercluster fetch-kubeconfig # copy admin.conf from the first control-plane node
```

**Hypercluster never locks you out.** When the trial ends, or a licence key expires, every feature keeps working; the app only shows that it is unlicensed. Keys are checked on your Mac; nothing is sent to Zyvor.

## What you get

| Feature | What it does |
|---|---|
| **One file** | Nodes, SSH access, Kubernetes version, container manager and CNI live in `cluster.conf`. |
| **Every lifecycle step is a command** | Preflight, deploy, scale, upgrade, remove-node, kubeconfig, destroy, status and health. `-n` is a dry run. |
| **Kubespray or k3s** | Kubespray is the default; `K8S_DISTRO="k3s"` gives a lightweight lab cluster. |
| **Storage with guardrails** | Disks that hold data are reported ineligible, and `apply` refuses them unless you name each with `--confirm-destroy`. |
| **KubeVirt and discovery** | Install KubeVirt and CDI; find hosts and VMs from libvirt, Proxmox, VMware, an SSH scan or CSV. |
| **Optional AI help** | Off until you enable it; it calls the provider you configure. |

## How it works

```
cluster.conf  ->  hypercluster  ->  Kubespray (Ansible)  ->  your nodes, over SSH
                                    |
                                    |- clones the pinned Kubespray release (KUBESPRAY_VERSION)
                                    |- generates the inventory and group_vars
                                    |- cluster.yml | scale.yml | upgrade | reset
                                    '- fetch-kubeconfig copies admin.conf from the first control-plane node
```


## Documentation

| Topic | Pages |
|---|---|
| Use | [Customer manual](docs/customer/README.md) · [Guide](docs/guide.md) |
| Configure | [cluster.conf](docs/guide.md#configuration) · [CNI options](docs/guide.md#cni-options) |
| Operate | [Security](docs/guide.md#security) · [Uninstall](docs/guide.md#uninstall) |
| Product | [zyvor.dev/hypercluster](https://zyvor.dev/hypercluster) · [sales@zyvor.dev](mailto:sales@zyvor.dev) |

## Licence and pricing

**Free, with no order** ([Hypercluster Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.

HyperCluster is closed source under the [Zyvor Production Licence v2.0](LICENSE): a paid licence is needed to run it beyond the free grants of the [Free Use Addendum](FREE-USE-ADDENDUM.md) from Zyvor AI Labs Private Limited: USD 151 per node per year worldwide (excl. tax), or INR 14,999 per node per year in India (incl. 18% GST). The Desktop app for Mac is USD 101 / INR 9,999 per seat per year (clusters up to 5 nodes), and a team licence for up to 5 seats and 25 nodes is USD 504 / INR 49,999 per year, by invoice. The Desktop app starts a built-in 30-day trial on acceptance; for other trials, Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed. Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking where a buy page exists; international cards work (charged in rupees). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Custom pricing: contact [sales@zyvor.dev](mailto:sales@zyvor.dev). Buy or get a quote: [zyvor.dev/buy](https://zyvor.dev/buy#hypercluster). Plans and prices are also on the [pricing page](https://zyvor.dev/hypercluster/pricing).
