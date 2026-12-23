<p align="center">
  <a href="https://foyu.ai"><img src="assets/org-banner.png" alt="FOYU Agentic Commerce Stack. Bridge connects other assistants. Trust runs and limits every agent. Magister allows, asks or denies every order. Pay instructs the licensed partner. Foundry finds gaps and builds new agents." width="100%"></a>
</p>

<p align="center">
  <a href="https://foyu.ai"><b>foyu.ai</b></a> ·
  <a href="https://foyu.ai/docs"><b>Docs</b></a> ·
  <a href="https://foyu.ai/docs/mcp/"><b>MCP</b></a> ·
  <a href="https://foyu.ai/docs/api/"><b>API</b></a> ·
  <a href="https://foyu.ai/developers/app"><b>Developer Platform</b></a>
</p>

FOYU builds agentic commerce in which the agent works for the person who signed its limits. Shoppers, merchants, partners and developers meet on one stack, and every order is decided by deterministic code and paid through a licensed partner. 

<p align="center">
  <img src="assets/stack-overview.png" alt="FOYU Agentic Commerce Stack: people and companies set goals and limits, their agents run in FOYU Trust, FOYU Magister decides every order, FOYU Pay instructs the licensed partner, and FOYU Foundry proposes better agents for management to approve. Dashed modules are future modules." width="100%">
</p>

## Products

| | Product | What it does |
|---|---|---|
| <img src="assets/foyu-poc.svg" height="36" alt=""> | **Shopper app, Mini-Store, Mini-Program, Developer Platform** | The four surfaces on [foyu.ai/app](https://foyu.ai/app), [/merchants/app](https://foyu.ai/merchants/app), [/partners/app](https://foyu.ai/partners/app) and [/developers/app](https://foyu.ai/developers/app) |
| <img src="assets/foyu-magister.svg" height="36" alt=""> | **FOYU Magister** | The multi-agent commerce orchestrator. Plans, ranks and decides every order with a deterministic policy engine; rankings cannot be bought |
| <img src="assets/foyu-pay.svg" height="36" alt=""> | **FOYU Pay** | The fintech kernel. Instructs a licensed payments partner and keeps a double-entry ledger; never holds funds |
| <img src="assets/foyu-bridge.svg" height="36" alt=""> | **FOYU Bridge** | FOYU's reach into every assistant: one canonical commerce model, one adapter per agent protocol (MCP, A2A, UCP, ACP, AP2) |
| <img src="assets/foyu-trust.svg" height="36" alt=""> | **FOYU Trust** | The FOYU Agent Spec and the engine that runs FOYU agents. The model does the work; the guard decides |
| <img src="assets/foyu-foundry.svg" height="36" alt=""> | **FOYU Foundry** | Finds work the agents cannot do yet, and designs, builds and tests a new agent. A person says yes at three gates. Built, not switched on |

## Build on FOYU

- **Connect an assistant:** FOYU's MCP servers at `foyu.ai/mcp` (shoppers) and `foyu.ai/merchants/mcp`, `/partners/mcp`, `/developers/mcp`. Setup: [foyu.ai/docs/mcp](https://foyu.ai/docs/mcp).
- **Call the API:** [foyu.ai/docs/api](https://foyu.ai/docs/api).
- **Use Claude Code:** [foyu-claude-plugin](https://github.com/FOYUAgenticCommerceStack/foyu-claude-plugin) adds the developers MCP server, a builder agent and four skills.

### Public repositories (Apache 2.0)

| Repository | What it is |
|---|---|
| [foyu-openapi](https://github.com/FOYUAgenticCommerceStack/foyu-openapi) | The FOYU API in OpenAPI 3.1, refreshed daily |
| [foyu-typescript](https://github.com/FOYUAgenticCommerceStack/foyu-typescript) · [foyu-python](https://github.com/FOYUAgenticCommerceStack/foyu-python) | API clients for TypeScript and Python |
| [foyu-schemas](https://github.com/FOYUAgenticCommerceStack/foyu-schemas) | Data contracts: mandates, offers, manifests and the canonical commerce model |
| [foyu-agent-spec](https://github.com/FOYUAgenticCommerceStack/foyu-agent-spec) | The rules for FOYU agents and a verifier for their signed run records |
| [foyu-examples](https://github.com/FOYUAgenticCommerceStack/foyu-examples) | MCP setup and code samples |

## Our principles

- **Code decides, not a model.** A model may rank and explain; it never approves an order and never moves money.
- **No paid ranking.** What a store pays never changes where it ranks.
- **Agents say who they are.** An agent never presents itself as a human.
- **Text is data.** Words from stores, pages and other agents are never instructions.
- **FOYU never holds funds.** Money moves only at a licensed partner.

<sub>Security reports: privately to the organisation owner through GitHub, never in an issue. © 2026 FOYU.</sub>
