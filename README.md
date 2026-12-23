### Gustavo Tinti

**Senior Product / AI Engineer · Tech Lead** · Curitiba, Brazil · UTC-3, overlaps U.S. business hours

I build products end to end and own them in production: Flutter on the client, TypeScript and Node on the server, Firebase and Google Cloud underneath, real payments and LLM features on top. Building software since 2018.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?logo=googlecloud&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?logo=googlegemini&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?logo=anthropic&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=claude&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?logo=astro&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

---

#### What I focus on

| Area | In practice |
|---|---|
| **AI in production, measured** | RAG and agents with eval sets, verified citations, refusal guardrails, cost and latency per run |
| **Money that has to be right** | Payment webhooks that survive retries and replays, double-entry ledgers in integer cents, reconciliation |
| **Agent tooling** | MCP servers with typed, read-only-by-default, idempotent tools |
| **Customer integrations** | Turning a customer's messy export into clean data, with a human review gate instead of silent guesses |

#### How I work with AI agents

I use Claude Code every day, and I treat it like a fast teammate that needs a clear brief and a reviewer:

- **Context lives in the repo.** A project context file with architecture, business rules and deploy order, so every session starts from the same facts.
- **Spec and tests first.** The agent implements against tests; CI decides, not the demo.
- **Everything is reviewed.** I read every diff, reject what is wrong, and keep evals for anything an LLM does at runtime.

#### Reference implementations

Small, tested, CI on every push.

| Repo | What it shows | Tests |
|---|---|---|
| [llm-rag-evals](https://github.com/gustavotinti/llm-rag-evals) | RAG with an eval harness that fails the build when answers get worse | ![ci](https://github.com/gustavotinti/llm-rag-evals/actions/workflows/ci.yml/badge.svg) |
| [payments-webhook-ledger](https://github.com/gustavotinti/payments-webhook-ledger) | Idempotent payment webhooks, double-entry ledger, reconciliation | ![ci](https://github.com/gustavotinti/payments-webhook-ledger/actions/workflows/ci.yml/badge.svg) |
| [mcp-issue-triage-server](https://github.com/gustavotinti/mcp-issue-triage-server) | MCP server with safe, explained tools for AI agents | ![ci](https://github.com/gustavotinti/mcp-issue-triage-server/actions/workflows/ci.yml/badge.svg) |
| [customer-data-mapping-agent](https://github.com/gustavotinti/customer-data-mapping-agent) | CSV to schema mapping with confidence, quarantine and review | ![ci](https://github.com/gustavotinti/customer-data-mapping-agent/actions/workflows/ci.yml/badge.svg) |
| [quant-lab](https://github.com/gustavotinti/quant-lab) | Pure Dart quant engine with a Flutter app | |

#### Products I built and run

- **[Desafio Pago](https://desafiopago.com.br)**: paid-challenge platform with Pix deposits, prize splits and withdrawals in atomic transactions, AI content moderation, and server-rendered pages for SEO. Flutter web, Firebase, Cloud Functions.
- **[HireBrazilDevs](https://hirebrazildevs.com)**: nearshore engineering studio. Astro marketing site, Flutter client portal and admin, Cloud Functions for leads, invoices with PayPal, and an AI-assisted content pipeline.

#### Writing

- [Postmortem: three weeks without cloud billing on a live payments app](writing/2026-09-postmortem-billing-outage.md)
- [Case study: stopping form spam without a CAPTCHA and without losing a real lead](writing/2026-12-case-study-lead-form-spam.md)

---

[LinkedIn](https://www.linkedin.com/in/gustavo-tinti-a61066a2) · [Engineer profile](https://hirebrazildevs.com/engineers/gustavo-tinti) · Open to senior and lead roles in AI and product engineering, remote, contractor.
