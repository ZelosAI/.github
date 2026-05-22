# ZelosAI

> **Sits between your IDE and its subscription LLM. Cuts the tokens that
> subscription is billed for, and routes work it doesn't need a frontier
> model for to compute you already own.**

ZelosAI is a suite of components that sits between developer IDEs (Cursor,
VSCode, and the like — talking to **subscription LLMs** such as Claude or
GPT) and a fleet of **local + datacenter-hosted models** you control. It
exists for two reasons:

1. **Reduce subscription token spend.** Tool catalogs, repetitive context,
   and tasks that don't need a frontier model all waste budget. Zelos
   intercepts and reshapes that traffic — compressing tool descriptions,
   pushing reusable IDE assets centrally, and only spending subscription
   tokens on the synthesis step that genuinely needs them.
2. **Offload work to compute you already own.** Many tasks run fine on
   smaller local models or larger datacenter-hosted ones, and never need
   to touch the subscription LLM. Zelos exposes those models as resources
   the IDE can route work to, then feeds results back as pre-digested
   **assets** the subscription LLM can synthesize over cheaply.

## How it fits together

```mermaid
flowchart TB
  subgraph customer["Customer side"]
    ide["<b>IDE</b><br/>Cursor / VSCode<br/>+ subscription LLM"]
  end

  subgraph suite["Zelos suite"]
    direction TB
    gw["<b>zelosgateway</b><br/><i>HTTP front door</i>"]
    broker["<b>zelosbroker</b><br/><i>sync channel + workspace<br/>share coordinator</i>"]
    mcp["<b>zelosmcp</b><br/><i>MCP aggregator<br/>+ tool compression<br/>+ asset push</i>"]
    bp[["<b>zelosbackplane</b><br/><i>message bus (async)</i>"]]
    client["<b>zelosclient(s)</b><br/><i>host-resident<br/>vLLM / Ollama</i>"]
    models[("local + DGX<br/>LLM models")]
  end

  subgraph provision["Provisioning"]
    dgx["<b>zelos.dgx</b><br/>+ future<br/><i>zelos.&lt;hosttype&gt;</i>"]
  end

  ide -- "async HTTP" --> gw
  ide -- "sync (secure tunnel)" --> broker
  gw -- "MCP traffic" --> mcp
  gw -- "publish request" --> bp
  bp -- "claim message" --> client
  client -- "publish response" --> bp
  bp -. "asset" .-> gw
  gw -. "asset" .-> ide
  broker -- "stream tokens" --> client
  client --> models
  dgx -. "provisions + delivers container" .-> client
```

## Components

| Component | Source | Docs | Role |
| --- | --- | --- | --- |
| **zelosai** | [public](https://github.com/ZelosAI/zelosai) | [overview](https://github.com/ZelosAI/zelosai/blob/main/docs/architecture/00-overview.md) | Architecture hub + Kubernetes operator + suite-wide templates. |
| **zelosmcp** | [public](https://github.com/ZelosAI/zelosmcp) | [docs](https://github.com/ZelosAI/zelosai/blob/main/docs/architecture/04-components/zelosmcp.md) | MCP aggregator + reverse proxy + tool-description compression + IDE asset push. |
| **zelos.dgx** | [public](https://github.com/ZelosAI/zelos.dgx) | [docs](https://github.com/ZelosAI/zelosai/blob/main/docs/architecture/04-components/zelos.dgx.md) | Ansible collection — provisions DGX-class hosts and delivers the worker container onto them. |
| **zelosgateway** | private | [docs](https://github.com/ZelosAI/zelosai/blob/main/docs/architecture/04-components/zelosgateway.md) | HTTP front door — auth termination, rate-limit, sync/async dispatch. |
| **zelosbackplane** | private | [docs](https://github.com/ZelosAI/zelosai/blob/main/docs/architecture/04-components/zelosbackplane.md) | Message bus / event stream — async path, substrate-agnostic (NATS default). |
| **zelosbroker** | private | [docs](https://github.com/ZelosAI/zelosai/blob/main/docs/architecture/04-components/zelosbroker.md) | Sync-conversation channel + ephemeral workspace-share coordinator. Used by both the sync and async flows. |
| **zelosclient** | private | [docs](https://github.com/ZelosAI/zelosai/blob/main/docs/architecture/04-components/zelosclient.md) | Host-resident LLM worker (vLLM / Ollama). Runs on provisioned hosts, **not** in Kubernetes. |
| **zelos-vscode** | private | [docs](https://github.com/ZelosAI/zelosai/blob/main/docs/architecture/04-components/zelos-vscode.md) | VS Code extension — IDE-side initiator: endpoint configuration, OAuth, workspace-share lifecycle. |
| **zelosserver** | private | [docs](https://github.com/ZelosAI/zelosai/blob/main/docs/architecture/04-components/zelosserver.md) | Scope TBD — UI / monitoring / doc-config candidate. |

Private repos will open up as they reach release quality. Their architecture
and contracts are already documented publicly above so the suite story is
legible end-to-end.

## Where to start

- **[Architecture overview](https://github.com/ZelosAI/zelosai/blob/main/docs/architecture/00-overview.md)** — start here.
- **[Async path](https://github.com/ZelosAI/zelosai/blob/main/docs/architecture/01-async-path.md)** — IDE → gateway → backplane → client → asset.
- **[Sync path](https://github.com/ZelosAI/zelosai/blob/main/docs/architecture/02-sync-path.md)** — IDE → broker → LLM host (workspace mounted, never persisted on disk).
- **[Provisioning](https://github.com/ZelosAI/zelosai/blob/main/docs/architecture/03-provisioning.md)** — bringing hosts online via Ansible.
- **[Per-component pages](https://github.com/ZelosAI/zelosai/tree/main/docs/architecture/04-components)** — one page per component.

## Try the proxy

The fastest way to see a piece of the suite running: spin up the MCP
aggregator and point your IDE at it. See
[zelosmcp's Quickstart](https://github.com/ZelosAI/zelosmcp#quickstart).

## Project tracking

Cross-repo features, bugs, and roadmap live in the
[**Zelos Platform Tracker**](https://github.com/orgs/ZelosAI/projects/2).
Issues filed in any ZelosAI repo auto-land there.

## License

All ZelosAI components are MIT licensed.

---

*"Zelos" — the Greek personification of zeal, rivalry, and dedication.*
