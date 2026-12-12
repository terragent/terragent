<p align="center">
  <img src="./assets/terragent-banner.png" alt="Terragent: Finance for the Age of AI Agents" width="720">
</p>

<p align="center">
  <strong>Agentic Financial Infrastructure</strong><br>
  The user sets the mandate. AI agents propose inside it. Code, not a model, decides.
</p>

<p align="center">
  <a href="https://terragent.tech">Website</a> ·
  <a href="https://terragent.tech/app/">App</a> ·
  <a href="https://terragent.tech/developers">Developers</a> ·
  <a href="https://terragent.tech/pricing">Pricing</a> ·
  <a href="https://status.terragent.tech">Status</a> ·
  <a href="https://www.npmjs.com/package/@terragent/sdk">npm</a> ·
  <a href="https://pypi.org/project/terragent/">PyPI</a> ·
  <a href="https://x.com/terragentreal">X</a>
</p>

> [!IMPORTANT]
> **Live on mainnet.** Terragent runs on seven EVM mainnets. An approved and signed action moves real funds, and blockchain transactions cannot be reversed. No third-party security audit has been done. Start on a test network, then with small amounts.

## Finance for the Age of AI Agents

Terragent is a control layer between AI agents and a crypto wallet. Users define enforceable mandates, and AI agents can only propose actions inside them. A mandate is a structured set of limits on what an agent may do: which assets, what amounts, which destinations, and until when. An agent cannot approve or sign anything. Whether a proposal is allowed is decided by code, not by a model, and the user's own wallet signs.

It is not a wallet, an exchange or a trading bot. It never holds funds or keys.

Terragent is part of the Terra ecosystem.

## The problem it solves

An AI agent that can act on money needs access to it, and today that usually means giving the agent a private key or an unlimited approval. From then on the agent is the authority: one wrong instruction, one manipulated prompt or one bug can move everything in the wallet, and nothing records why. Terragent keeps the authority with the user and gives the agent only the right to propose.

## The core idea

**Models propose. They never decide.**

1. **The user defines authority.** A mandate sets the limits, and an agent has no authority outside it.
2. **Code enforces it.** A deterministic policy engine sits outside any language model and decides whether a proposed action is inside the mandate.
3. **The second check is independent.** A separate risk layer assesses the same action with its own rules and can stop it.
4. **An approval covers one exact transaction.** It is bound to the hash of the transaction payload.
5. **The user's own wallet signs.** Each step is recorded in a hash-chained, tamper-evident audit trail. We do not describe that trail as immutable.

## The control plane

Every proposed action takes the same path:

```text
  Mandate          The user defines what an agent may do.
     │
  Proposal         An agent proposes an action. It cannot approve or sign.
     │
  Policy engine    Deterministic code, outside any language model, checks it.
     │
  Simulation       The exact transaction is simulated.
     │
  Risk Guardian    An independent rule set checks the action and the simulation.
     │
  Approval         Bound to the hash of that exact transaction payload.
     │
  Signature        Everything is checked again, then the user's own wallet signs.
     │
  Confirmation     The result is read back from the chain and compared.
     │
  Audit trail      Hash-chained and tamper-evident. Every step above is recorded.
```

The policy engine and the Risk Guardian can each stop an action, and neither can overrule the other. If a check cannot be completed, the action does not go ahead.

## What is live

| Item           | Today                                                                                                                                                                                    |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Website        | [terragent.tech](https://terragent.tech)                                                                                                                                                 |
| App            | [terragent.tech/app](https://terragent.tech/app/): wallet connection, agents, mandates, approval inbox, activity and billing                                                             |
| Networks       | Ethereum, Base, BNB Smart Chain, Arbitrum One, Polygon PoS, OP Mainnet and Avalanche C-Chain, each with its test network                                                                 |
| Developer API  | Projects, scoped API keys, agent registration and proposals. See [terragent.tech/developers](https://terragent.tech/developers)                                                          |
| TypeScript SDK | [`@terragent/sdk`](https://www.npmjs.com/package/@terragent/sdk) on npm, source in [terragent/sdk](https://github.com/terragent/sdk) (Apache-2.0)                                        |
| Python SDK     | [`terragent`](https://pypi.org/project/terragent/) on PyPI, source in [terragent/sdk-python](https://github.com/terragent/sdk-python) (Apache-2.0)                                       |
| MCP server     | [`@terragent/mcp`](https://www.npmjs.com/package/@terragent/mcp) on npm, source in [terragent/mcp](https://github.com/terragent/mcp) (Apache-2.0). Start it with `npx -y @terragent/mcp` |
| Plans          | Free, Pro at US$29 a month and Business at US$199 a month. See [terragent.tech/pricing](https://terragent.tech/pricing)                                                                  |
| Paying         | In USDT on TRON, BNB Smart Chain or Solana, or in bitcoin, from your own wallet                                                                                                          |
| Service status | [status.terragent.tech](https://status.terragent.tech), measured                                                                                                                         |
| Security audit | No third-party audit has been done. The limits of every control are stated at [terragent.tech/security](https://terragent.tech/security)                                                 |

What is planned and what has shipped is kept at [terragent.tech/roadmap](https://terragent.tech/roadmap) and [terragent.tech/changelog](https://terragent.tech/changelog).

## Use it online

Nothing to install or host. Everything runs at [terragent.tech/app](https://terragent.tech/app/).

1. **Sign in** with your wallet, Google or GitHub.
2. **Link your wallet** under Wallets. Your keys stay in it; Terragent records only the address and the network.
3. **Create an agent** under Agents: a Research Agent that gathers and summarises, or a Trading Agent that can only propose.
4. **Write its mandate**: limits per action, per day and per week, the assets and addresses it may use, and an expiry. Until you confirm a mandate, the agent has no authority.
5. **Approve what it proposes** under Approvals. You see the exact transaction and every check, then you sign it in your own wallet.
6. **Follow the result** under Activity, with the reason whenever something was blocked.

The Free plan covers 1 agent and 50 actions a month. Start on a test network such as Base Sepolia, then use small amounts on a mainnet.

## Build your own agent

About five minutes, with Node 20 or later. In the app, open Developer, create a project and an API key, and copy your wallet id from the Get started sample on that page. Then, in an empty folder:

```sh
npm install @terragent/sdk
curl -O https://raw.githubusercontent.com/terragent/sdk/main/examples/quickstart.mjs
TERRAGENT_API_KEY=your-key TERRAGENT_WALLET_ID=your-wallet-id node quickstart.mjs
```

The script checks the connection, lists the networks you can use and registers your first agent. In Python it is the same three lines with `pip install terragent` and [`quickstart.py`](https://github.com/terragent/sdk-python/blob/main/examples/quickstart.py). A key identifies your project; it can never approve or sign. The full guides, with proposals, errors and retries, are at [terragent.tech/developers](https://terragent.tech/developers) and in the [TypeScript](https://github.com/terragent/sdk#readme) and [Python](https://github.com/terragent/sdk-python#readme) READMEs.

## Repositories

| Repository                                                      | What it is                                                                                                             |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| [terragent/sdk](https://github.com/terragent/sdk)               | Source of the official TypeScript SDK, as published to npm. Apache-2.0.                                                |
| [terragent/sdk-python](https://github.com/terragent/sdk-python) | Source of the official Python SDK, as published to PyPI. Apache-2.0.                                                   |
| [terragent/mcp](https://github.com/terragent/mcp)               | Source of the official MCP server, as published to npm. It gives an AI assistant tools to propose actions. Apache-2.0. |
| terragent/platform                                              | The platform: web app, API on Cloudflare Workers and the deterministic control plane. Private.                         |

## Architecture

| Layer      | Technology                             |
| ---------- | -------------------------------------- |
| Repository | TypeScript monorepo on pnpm workspaces |
| Web app    | React                                  |
| API        | Cloudflare Workers                     |
| Database   | Neon serverless PostgreSQL             |

## Company

Terragent is operated by Eclivionex LLC, a limited liability company registered in the United States. Support: [terragent.tech/support](https://terragent.tech/support). To report a security issue, follow [terragent.tech/legal/security-disclosure](https://terragent.tech/legal/security-disclosure).
