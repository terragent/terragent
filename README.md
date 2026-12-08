<p align="center">
  <img src="./assets/terragent-banner.png" alt="Terragent: Finance for the Age of AI Agents" width="720">
</p>

<p align="center">
  <strong>Agentic Financial Infrastructure</strong><br>
  The user sets the mandate. AI agents propose inside it. Code, not a model, decides.
</p>

<p align="center">
  <a href="https://terragent.tech">terragent.tech</a>
</p>

> [!IMPORTANT]
> **Testnet preview, under active development.** The only supported network is the Base Sepolia testnet, with test assets that have no value. Nothing runs on mainnet, real-money features are disabled, and no third-party security audit has been done.

## Finance for the Age of AI Agents

Terragent is a financial operating system in which users define enforceable mandates and AI agents can only propose actions inside them. A mandate is a structured set of limits on what an agent may do: which assets, what amounts, which destinations, and until when. An agent cannot approve or sign anything. Whether a proposal is allowed is decided by code, not by a model, and the user's own wallet signs.

Terragent is part of the Terra ecosystem.

## The core idea

**Models propose. They never decide.**

Authority is defined by the user and enforced deterministically. The platform is being built around five rules:

1. **The user defines authority.** A mandate sets the limits, and an agent has no authority outside it.
2. **Code enforces it.** A deterministic policy engine sits outside any language model and decides whether a proposed action is inside the mandate.
3. **The second check is independent.** A separate risk layer assesses the same action with its own rules and can stop it.
4. **An approval covers one exact transaction.** It is bound to the hash of the transaction payload.
5. **The user's own wallet signs.** Each step is recorded in a hash-chained, tamper-evident audit trail. We do not describe that trail as immutable.

## The control plane

Every proposed action is designed to take the same path:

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

## Status

| Item                       | Today                                                                                     |
| -------------------------- | ----------------------------------------------------------------------------------------- |
| Stage                      | Testnet preview, under active development                                                 |
| Website                    | [terragent.tech](https://terragent.tech), live as a testnet preview since 8 December 2026 |
| Supported network          | Base Sepolia testnet only. Its test assets have no value.                                 |
| Mainnet                    | Not supported. Nothing runs on mainnet.                                                   |
| Real-money features        | Disabled                                                                                  |
| Third-party security audit | None has been done                                                                        |
| TypeScript SDK             | In development. Planned for npm as `@terragent/sdk`. Not published yet.                   |

Every product capability described on this page is in development. None is presented as finished.

## Architecture

| Layer      | Technology                             |
| ---------- | -------------------------------------- |
| Repository | TypeScript monorepo on pnpm workspaces |
| Web app    | React                                  |
| API        | Cloudflare Workers                     |
| Database   | Neon serverless PostgreSQL             |

## Source code

The platform source code is private while Terragent is in preview.
