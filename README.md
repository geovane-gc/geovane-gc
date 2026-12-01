# Hi, I'm Geovane Gallotti Cazal 👋

**Senior Software Engineer.** I build crypto and payments infrastructure: custody, tokenization,
cross-chain swaps and on-chain security.

🇧🇷 Santa Catarina, Brazil · Remote · Backend Engineering · Distributed Systems · Blockchain

## What I work on

At **Trace Finance** I work on the digital-asset platform behind the company's stablecoin settlement
rails, in Kotlin, across Ethereum, Base, Polygon, Solana and TRON:

- **Cross-chain swaps and bridges:** provider strategies for two cross-chain aggregators, with
  parallel quoting, slippage and value-loss guards, ERC-20 allowance handling and route validation,
  extended from EVM-only to Solana and TRON (network fee estimation, transaction encoding, contract
  reads, raw broadcasting).
- **Token governance:** a TimelockController upgrade pipeline, event-driven schedule/execute/cancel
  with the on-chain delay read at runtime, plus role grant/revoke/renounce, multi-chain
  pause/unpause, and a job that continuously reconciles on-chain roles against the expected state.
- **Reserve and compliance controls:** supply-vs-reserve reconciliation (proof of reserves), wallet
  freeze and address blacklist automation driven by real-time threat-monitoring webhooks, and an
  approval-policy engine for privileged transactions.
- **Security and incident readiness:** log data classification with sink-level masking, secrets
  handling, CVE remediation, and the on-call runbook library for custody incidents.

Before Trace I spent two years at **Liqi Digital Assets**, on the crypto-as-a-service platform that
lets Itaú, one of the largest banks in Latin America, offer crypto trading to its clients. Later I
helped build the Liqi v3 platform from scratch (NestJS, DrizzleORM, Ethers.js, Solidity), defining
architecture standards and technology choices.

Working with software since 2020.

## How I think about engineering

Systems fail. The useful question is whether they fail *predictably*: whether the flow is
observable, whether the operation is idempotent, and whether the recovery path was designed before
the incident instead of during it.

I care about understanding the problem before designing the solution, and about keeping systems
simple enough to evolve after the person who wrote them moved on. Most of what I know came from code
reviews, architecture discussions and real production incidents, not from courses.

## Tech stack

| | |
|---|---|
| **Languages** | Kotlin, Go, TypeScript, JavaScript, Solidity, PHP |
| **Backend** | Ktor, Node.js, NestJS, Spring Boot, REST, GraphQL, gRPC, coroutines |
| **Blockchain** | EVM, Solana, TRON, MPC custody, smart contract integration and upgrade governance |
| **Data** | MongoDB, PostgreSQL, MySQL, DynamoDB, Redis |
| **Cloud and infra** | AWS (SQS/SNS, Lambda, ECS, SSM), Terraform, Docker, Kubernetes, GitHub Actions, Linux |
| **Messaging** | SNS/SQS, Kafka, RabbitMQ |
| **Frontend** | React, Next.js |
| **AI** | OpenAI API, AI agents, Model Context Protocol (MCP), RAG |

## Writing

I write about backend engineering, software architecture, distributed systems, AI and career growth:

- ✍️ Medium: https://medium.com/@geovanegallotticazal
- 💼 LinkedIn: https://www.linkedin.com/in/geovane-gallotti-cazal/

## Let's connect

- 💼 LinkedIn: https://www.linkedin.com/in/geovane-gallotti-cazal/
- 📫 Email: geovanegallotticazal@hotmail.com
