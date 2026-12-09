---
category: "blog"
title: "Nosana Grantee Update: Voight Brings 250 AI Agents to the Nosana Network"
description: "Voight has completed all three Nosana grant milestones, bringing 250 AI agents and over 900 GPU hours onto the Nosana network."
thumbnail: "./assets/voight-update-cover.png"
createdAt: "2026-12-09"
tags:
  - "news"
---

Earlier this year, we [welcomed Voight to the Nosana Grants Program](https://nosana.com/blog/voight-receives-a-nosana-grant/) to support its vision of building a more accessible and transparent ecosystem for AI agents. Since then, the team has completed all three grant milestones, exceeded its initial adoption targets, and brought hundreds of AI agents onto the Nosana network.

Voight is a platform for creating, deploying, and observing AI agents. By combining agent observability, onchain identity, and decentralized GPU compute, the platform enables users to understand how their agents operate, interact with tools, and utilize the infrastructure behind them. Its integration with Nosana takes this vision further, allowing anyone to launch an AI agent with its own GPU without the complexity of managing compute infrastructure.

With over 900 GPU hours already recorded on our network, let's explore how Voight has progressed since receiving the grant and what its developments mean for the wider AI ecosystem.

## Making AI Agents and Their Compute Verifiable

As AI agents become increasingly autonomous, understanding the infrastructure behind their operations becomes just as important as monitoring their behavior. Voight addressed this challenge during its first grant milestone by developing an open-source SDK that connects AI agent activity directly to Nosana GPU jobs recorded on Solana.

The SDK automatically detects when an agent is running on Nosana and retrieves information about its GPU market, compute provider, pricing, and execution times. This information is reflected in the Voight Explorer, where agents running on our network carry a Nosana-Powered badge, providing a publicly verifiable connection between an agent and its underlying compute resources.

Successfully tested on mainnet in July, the integration laid the groundwork for Voight's subsequent developments. The team also made its [SDK available as an open-source resource](https://github.com/Voightxyz/Nosana-SDK), enabling other developers to incorporate verifiable GPU compute into their own AI agent applications, regardless of the agent framework they use.

## Bringing One-Click AI Agent Deployments to Life

With the observability layer in place, Voight turned its attention to making decentralized GPU compute more accessible. Within just five days of its initial experiments with the Nosana Deployments API in August, the team successfully launched its first AI agent directly from its production dashboard, completing its second grant milestone.

Rather than relying on external model providers, Voight enables agents to run AI models directly on dedicated Nosana GPUs. Users simply select their preferred GPU market during the agent creation process, and Voight handles everything from deployment and configuration to health monitoring and compute management.

One of the most compelling developments is how Voight manages the lifecycle of its agents. Instead of keeping GPUs running continuously, the platform automatically extends compute jobs while agents are active and stops them when they are no longer needed. Agent memory, identity, and communication channels are preserved between deployments, meaning that even a Telegram message or a scheduled task can bring an agent back online.

By combining Nosana's flexible compute infrastructure with automated deployment management, Voight makes running dedicated AI agents a practical option for a much broader audience, including users without technical expertise.

## From Technical Milestones to Real Network Adoption

Building a working integration is one thing; getting it into the hands of users is another. For its third and final grant milestone, Voight focused on driving adoption, expanding its GPU offering, and demonstrating the capabilities of its platform through real workloads on Nosana.

As of December 2026, the team has achieved:

- 912 GPU hours on Nosana, exceeding its initial target by 14%.
- 382 GPU jobs recorded on the network.
- 250 AI agents deployed with dedicated GPU compute.
- 230 verifiable onchain agent identities, surpassing its original target by 15%.
- Four integrated GPU markets: RTX 3060, RTX 5070, RTX 3090, and RTX 4090.

The RTX 3090 has emerged as the most widely used GPU within Voight's platform, accounting for 505 GPU hours, followed by the RTX 5070 with 284 hours. Users can access these GPU markets directly through the Voight dashboard, with pricing and availability displayed during deployment.

## What Does It Cost to Run an AI Agent on Nosana?

Beyond adoption, Voight's progress offers an interesting look at the economics of running AI agents on decentralized infrastructure. During November, the team measured 1,212 agent requests involving practical tasks such as web searches, data extraction, summarization, and mathematical operations, achieving a 99.8% request success rate and median generation speeds of 125 tokens per second on the RTX 3090.

The team estimated an average compute cost of approximately $0.16 per GPU hour based on November pricing. One deployment illustrates these economics particularly well: a Voight agent running on an RTX 3090 hosted in Norway operated for three hours, automatically extending its GPU job twice while in use, at a total cost of just $0.57, including network fees.

The entire deployment is publicly accessible through the [Nosana Explorer](https://explore.nosana.com/jobs/FmZTkxWDgCdwnUAawfa54icT69fiXQ6Z6soQ7ubY8d5x), offering a transparent look at the GPU market, compute provider, duration, and associated costs. It's a tangible example of how consumer-grade GPUs can power practical AI applications at accessible prices.

## Building Beyond the Grant

With its final milestone approved on November 26, Voight has successfully delivered on all three objectives of its Nosana grant. What began as an effort to connect AI agent observability with decentralized compute has evolved into a production-ready platform that simplifies GPU deployments, generates real network usage, and contributes open-source infrastructure to the wider ecosystem.

For Nosana, Voight represents an important type of integration: a product that embeds decentralized GPU compute directly into the user experience, creating opportunities for ongoing compute demand while introducing new audiences to the network. Its open-source SDK and deployment tooling also provide a foundation for other builders looking to integrate similar capabilities into their applications.

Congratulations to the entire Voight team on completing all three grant milestones. We're excited to see how the platform continues to evolve and what the team builds next.

Explore Voight:

- [Visit the Voight platform](https://voight.xyz)
- [Deploy your own AI agent on Nosana](https://agent.voight.xyz)
- [Read the Voight × Nosana case study](https://voight.xyz/guides/nosana-gpu-ai-agents-case-study)
- [Explore the open-source deployment tools](https://github.com/Voightxyz/nosana-agents)
