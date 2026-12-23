### Gustavo Tinti

Senior Product / AI Engineer · Tech Lead · Curitiba, Brazil (UTC-3, overlaps U.S. business hours)

I build products end to end and own them in production: Flutter on the client, TypeScript and Node on the server, Firebase and Google Cloud underneath, real payments and LLM features on top. Since 2018. I work every day with AI coding agents (Claude Code) under written specs, tests and CI gates.

**What I focus on**

- **AI in production, measured.** RAG and agents with eval sets, verified citations, refusal guardrails, cost and latency per run.
- **Money that has to be right.** Payment webhooks that survive retries and replays, double-entry ledgers in integer cents, reconciliation.
- **Agent tooling.** MCP servers with typed, read-only-by-default, idempotent tools.
- **Customer integrations.** Turning a customer's messy export into clean data, with a human review gate instead of silent guesses.

**Reference implementations** (small, tested, CI on every push)

| Repo | What it shows |
|---|---|
| [llm-rag-evals](https://github.com/gustavotinti/llm-rag-evals) | RAG with an eval harness that fails the build when answers get worse |
| [payments-webhook-ledger](https://github.com/gustavotinti/payments-webhook-ledger) | Idempotent payment webhooks, double-entry ledger, reconciliation |
| [mcp-issue-triage-server](https://github.com/gustavotinti/mcp-issue-triage-server) | MCP server with safe, explained tools for AI agents |
| [customer-data-mapping-agent](https://github.com/gustavotinti/customer-data-mapping-agent) | CSV to schema mapping with confidence, quarantine and review |
| [quant-lab](https://github.com/gustavotinti/quant-lab) | Pure Dart quant engine with a Flutter app |

**Products I built and run**

- **[Desafio Pago](https://desafiopago.com.br)**: paid-challenge platform with Pix deposits, prize splits and withdrawals in atomic transactions, AI content moderation, and server-rendered pages for SEO. Flutter web, Firebase, Cloud Functions.
- **[HireBrazilDevs](https://hirebrazildevs.com)**: nearshore engineering studio. Astro marketing site, Flutter client portal and admin, Cloud Functions for leads, invoices with PayPal, and an AI-assisted content pipeline.

**Stack:** TypeScript · Node.js · Dart · Flutter · Firebase · Google Cloud · Gemini and OpenAI APIs · MCP · Astro · GitHub Actions

[LinkedIn](https://www.linkedin.com/in/gustavo-tinti-a61066a2) · [Profile on HireBrazilDevs](https://hirebrazildevs.com/engineers/gustavo-tinti)
