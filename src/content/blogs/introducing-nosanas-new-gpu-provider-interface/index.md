---
category: "blog"
title: "Introducing Nosana’s New GPU Provider Interface: A Better Hosting Experience"
description: "The new GPU provider interface, now in beta, simplifies hosting on Nosana: GPU onboarding, remote host management, automatic updates, and earnings in one place."
thumbnail: "./assets/host-ui-beta.png"
createdAt: "2026-12-21"
tags:
  - "news"
---

GPU providers are at the heart of Nosana’s decentralized compute network. As the network grows, we want to make it easier for independent GPU owners to onboard their hardware, manage their infrastructure, and provide computing power to AI developers worldwide.

Today, we're introducing the beta release of our new GPU provider interface, designed to simplify the entire hosting experience - from connecting your first GPU to managing multiple machines, monitoring workloads, and tracking earnings.

With improved onboarding, remote host management, automated maintenance, and greater operational visibility, GPU providers can spend less time managing their infrastructure and more time putting their hardware to work.

[Explore the new GPU provider interface](https://host.nosana.com/signin?next=%2Fhosts)

## Get started with your AI agent

Prefer an AI-assisted setup? Copy and paste the following prompt into your AI agent to guide you through the onboarding process:

```text
Help me set up my machine as a GPU provider on Nosana using host.nosana.com.
Check my system compatibility, guide me through installing the Nosana Host Service,
help resolve any configuration issues, and verify that my GPU is ready to process workloads.
```

## What's new for GPU providers?

The new interface introduces a range of capabilities designed to make hosting on Nosana more accessible and efficient:

- Simplified GPU onboarding and installation.
- Centralized management of multiple GPU hosts.
- Access to earnings and eligible uptime rewards.
- Monitoring of node status and workload activity.
- Remote node management and troubleshooting.
- Automated health checks and software updates.
- Container and storage management.

Let's take a closer look at how it works.

### 1. Getting started: Connect your GPU

Getting your GPU connected to the Nosana network is now simpler.

Visit the [Nosana GPU provider interface](https://host.nosana.com/signin?next=%2Fhosts), sign in with your Nosana account, and select Add a host.

The interface generates a unique installation command that connects your machine to your account. Copy the command and run it in your machine's terminal to install the Nosana Host Service.

![Prepare your machine: the requirements checklist in the Add a host flow](./assets/prepare-your-machine.png)

Once connected, the interface displays hardware and software health checks, helping you identify and resolve configuration issues before your node starts automatically. The Host Service also includes its own container runtime, eliminating the need to install Podman separately.

If you're operating multiple GPU machines, you can repeat this process for each machine and manage them through the same account.

### 2. Monitor all your GPU hosts in one place

Whether you're an individual GPU owner or an experienced provider operating multiple machines, having visibility into your infrastructure is essential. The Hosts section gives you an overview of your connected machines, allowing you to monitor their operational status and understand what is happening across your infrastructure.

You can see whether your node is:

- Starting up.
- Undergoing benchmarking.
- Available and waiting for jobs.
- Processing a workload.
- Stopped or experiencing operational issues.

The Host Service reports its status every 15 seconds, giving providers near-real-time visibility into their connected machines.

### 3. Manage your GPU infrastructure remotely

Managing GPU infrastructure no longer requires accessing each machine individually for every routine operation.

From the interface, providers can:

- Start, stop, and restart nodes.
- Run health checks remotely.
- Automatically resolve supported configuration issues.
- Review the results of executed commands.
- Schedule Host uptime.

The ability to reboot machines when they are idle is particularly useful for providers who need to perform maintenance without interrupting active customer workloads.

### 4. Simplify ongoing maintenance with automatic updates

Keeping GPU infrastructure up to date is an important part of maintaining a reliable compute network. The new Nosana Host Service supports automatic software updates, reducing the amount of manual maintenance required from providers. With automatic updates enabled, the service checks for new releases and updates the node image and container runtime when the node is idle.

Providers who prefer greater control over their infrastructure can disable automatic updates and install new releases manually.

### 5. Manage containers and storage

The Runtime section simplifies storage management by allowing GPU providers to remove unused images and stopped containers to free up disk space or perform a full runtime reset for troubleshooting.

### 6. Track your GPU earnings

GPU providers can monitor their earnings directly through the new interface, connect existing node wallets, and claim eligible uptime rewards. This brings earnings and host management together in one place, making it easier to manage your GPU infrastructure and track the revenue it generates.

## Making GPU hosting more accessible

Building an open compute network means making it easier for GPU owners to participate and operate their infrastructure. With simplified onboarding, remote host management, and automated maintenance, the new interface reduces the technical and operational barriers to becoming a GPU provider on Nosana.

Whether you're connecting your first GPU or managing a growing fleet of machines, our goal is to make hosting on Nosana a simpler, more accessible, and scalable experience.

## Start hosting on Nosana

The new GPU provider interface is now available in beta, and we welcome feedback from both new and existing providers as we continue improving the hosting experience.

We're particularly interested in welcoming providers operating NVIDIA RTX 4090, RTX 5090, and RTX PRO 6000 GPUs.

Ready to put your GPUs to work?

- [Access the new GPU provider interface](https://host.nosana.com/signin?next=%2Fhosts)
- [Learn more about becoming a GPU provider](https://nosana.com/gpu-providers/)
- [Explore the hosting documentation](https://host.nosana.com/help)
