# Lucas Saldanha Werneck

**AI Solutions Engineer · LLM agents, integrations, production automation**

I build LLM agents and the integrations around them, and I run them in production. A hybrid-search RAG agent was measured on a 50-question golden set before launch (Portuguese Recall@10 0.10 → 0.78). Open-source CI eval gates fail the build on agent regressions and tool-call loops. I have built the systems of the companies I ran since 2006, so I scope with the user and ship the code myself, in TypeScript/Node and Python.

I build AI systems that run real companies, and I open-source the tools I make along the way.

Rio de Janeiro (UTC−3), remote · open to AI solutions, forward-deployed and AI engineering roles, full-time or contract, and to freelance work

[LinkedIn](https://www.linkedin.com/in/lucassaldanhawerneck/) · lucas@2olhares.com · [Book a 20-min call](https://lucas.calsinc.app/pessoal/reuniao)

## Selected work: problem → solution → result

| Project | Problem | Solution | Result |
|---|---|---|---|
| **AI voice agent** — [live ops dashboard](https://voice.luxvolt.com.br) | A solar / EV-charger installer's phone line had to qualify jobs, book site visits and open support tickets. | Retell AI agent with a Node tool backend. It books on the company's real calendar; every tool call is journaled before the agent speaks; bookings are idempotent under retries. | In production on the company line; 44 automated tests; the public dashboard masks caller data. |
| **Hybrid search for a citing knowledge agent** | Keyword search missed most Portuguese questions: Recall@10 was 0.10 on a 50-question golden set. | BM25 + pgvector embeddings fused with RRF, a cross-encoder reranker and LLM query rewriting, behind a feature flag that falls back to BM25. | Measured on a 50-question golden set before switching: Portuguese Recall@10 0.10 → 0.78, English 0.72 → 0.82. Answers cite channel, author, date and link. |
| **Sync engine that replaced Make.com** | Four production Make.com scenarios ran the finance sync of a rental company. | Node/TypeScript engine (Hono, BullMQ, Postgres) over an append-only action journal, with idempotent replay. | Cut over on 2026-08-03 with zero data loss; a daily check emails finance only when the two systems disagree. |
| **LensReport** — [lensreport.2olhares.com](https://lensreport.2olhares.com) | Lens-test reports depend on readings taken from instrument displays on the bench. | A vision model reads the displays from photos; a human confirms each value before it is saved. | Used by 12 other lens-service companies. |
| **Eval loops for LLM agents** — [agent-eval-gate](https://github.com/lucas-saldanha-werneck/agent-eval-gate), [eval-gate](https://github.com/lucas-saldanha-werneck/eval-gate) | Agent changes can regress without anyone noticing. | Every change runs against recorded cases in CI. | The build fails on regressions, lost cases, tool-call loops and new flakiness. Open source. |

**More proof**

- 30 open-source Claude Code tools, MIT, CI on every repo → [lucas-tools](https://github.com/lucas-saldanha-werneck/lucas-tools)
- Merged fix in NVIDIA's SkillEvaluator → [PR #494](https://github.com/NVIDIA/SkillEvaluator/pull/494)
- 25+ services in production on a VPS I run myself
- One small, tested demo per job application, built on the company's public data → [demo catalog](https://github.com/lucas-saldanha-werneck?tab=repositories&q=topic%3Ajob-application-demo)
- From physics research: co-author of a Physical Review D paper on dark energy (2005)

Built with Claude Code. I design, review and test every change; CI runs on each repo.

Most of my repositories are private because they run real businesses — a cinema-equipment rental company, a certified lens-service lab, and a solar / EV-charger installer that I own. Below is what is in them. Live links open the running system.


## Open source: AI tools for Claude Code

**[lucas-tools](https://github.com/lucas-saldanha-werneck/lucas-tools)** — the 30 AI tools I use every day with Claude Code: skills, hooks, mods (side panes and notes inside Claude Code) and commands, in one catalog. MIT, one repo each. To install, run this in Claude Code:

```
/plugin marketplace add lucas-saldanha-werneck/lucas-tools
```

- **Claude checks its own work:** [give-up-guard](https://github.com/lucas-saldanha-werneck/give-up-guard) sends it back when it stops with "didn't check"; [side-notes](https://github.com/lucas-saldanha-werneck/side-notes) shows the one thing you may have missed; [self-improve](https://github.com/lucas-saldanha-werneck/self-improve) turns repeated corrections into fixes; [wait-loop-guard](https://github.com/lucas-saldanha-werneck/wait-loop-guard) blocks wait loops with no deadline; [polish](https://github.com/lucas-saldanha-werneck/polish) is a simplicity review; [plugin-dev-guard](https://github.com/lucas-saldanha-werneck/plugin-dev-guard) keeps edits in the source repo.
- **Sessions that survive:** [save-clear](https://github.com/lucas-saldanha-werneck/save-clear) clears its own context and resumes from a summary; [session-keeper](https://github.com/lucas-saldanha-werneck/session-keeper), [remote-sessions](https://github.com/lucas-saldanha-werneck/remote-sessions), [session-archive](https://github.com/lucas-saldanha-werneck/session-archive), [rc-auto](https://github.com/lucas-saldanha-werneck/rc-auto).
- **Side panes:** [assumptions-pane](https://github.com/lucas-saldanha-werneck/assumptions-pane), [idea-shelf](https://github.com/lucas-saldanha-werneck/idea-shelf), [plan-checklist](https://github.com/lucas-saldanha-werneck/plan-checklist) and [clean-view](https://github.com/lucas-saldanha-werneck/clean-view), stacked in one [side-stack](https://github.com/lucas-saldanha-werneck/side-stack).
- **Web, secrets and the Mac:** [web-unlock](https://github.com/lucas-saldanha-werneck/web-unlock), [web-unlock-guard](https://github.com/lucas-saldanha-werneck/web-unlock-guard), [chrome-focus-guard](https://github.com/lucas-saldanha-werneck/chrome-focus-guard), [op-secrets](https://github.com/lucas-saldanha-werneck/op-secrets), [handoff-terminal](https://github.com/lucas-saldanha-werneck/handoff-terminal), [mac-remote](https://github.com/lucas-saldanha-werneck/mac-remote), [launchd-agenda](https://github.com/lucas-saldanha-werneck/launchd-agenda).
- **More:** [llm-council](https://github.com/lucas-saldanha-werneck/llm-council) asks several LLMs and lets them rank each other; [api-credit](https://github.com/lucas-saldanha-werneck/api-credit); command-line tools [stable-sync](https://github.com/lucas-saldanha-werneck/stable-sync) and [meeting-copilot](https://github.com/lucas-saldanha-werneck/meeting-copilot).


---

## Production systems in detail (private code, live URLs)

| Project | What it is | Stack |
|---|---|---|
| **LuxVolt voice receptionist** — [voice.luxvolt.com.br](https://voice.luxvolt.com.br) | Retell AI phone agent for a solar / EV-charger installer. Identifies the caller from caller ID, qualifies the job, books a site visit on the company's real calendar (self-hosted Cal.com), opens support tickets, transfers emergencies to a human. Every tool call is journaled before the agent speaks; bookings are idempotent under retries; webhooks are signature-verified; the public dashboard masks PII. Agent and LLM provisioned from versioned code through the Retell API. | Retell AI · Node 24 · Hono · `node:sqlite` · Cal.com · Docker · Traefik |
| **Booqable ↔ ContaAzul sync engine** | Replaced four production Make.com scenarios (cutover 2026-08-03, zero data loss). Idempotent decision engine over an append-only journal, daily invariant checker that emails finance when the books disagree, typed alerts with de-duplication, write guards for missing tax IDs. | Node · Hono · BullMQ + Redis · Postgres / Drizzle · Docker |
| **School management panel** | Billing, contracts and enrollment for a 60-child school: Pix webhooks (Asaas) and e-signature (Autentique), both idempotent; 1,000+ unit and 50 end-to-end tests, all green in CI. | SvelteKit · Cloudflare Workers · D1 · R2 · Durable Objects |
| **LensReport** — [lensreport.2olhares.com](https://lensreport.2olhares.com) | SaaS: turns a cinema-lens inspection — instrument readings, cross-check, diagnosis — into a branded PDF report in the client's language. Free trial. | Next.js |
| **Creative AI demos** — [arquivo.2olhares.com](https://arquivo.2olhares.com) · [look.2olhares.com](https://look.2olhares.com) | Searchable documentary archive (scenes + Whisper + vision tags) and a lens-look finder: reference image in, matching cinema lenses out. | Whisper · Claude vision · Docker |
| **Tupã** — [tupa.vc](https://tupa.vc) | EV-charger station aggregator (Voltbras, Tupimob, movE…) with an extraction pipeline and public API. App in review. | Node · Redis · Postgres · Docker |

<details><summary>More systems</summary>

| Project | What it is | Stack |
|---|---|---|
| **Smart Cart** | Multi-channel ordering agent: voice or text in, real items in a real supermarket cart out. Whisper STT → Claude structured outputs → live catalogue resolution with brand and price preferences. | Bun · Hono · Turso · grammY · Claude API |
| **Zona Sul MCP server** | Model Context Protocol server exposing a private VTEX GraphQL API as typed agent tools. Replaced brittle browser automation with direct authenticated calls. | TypeScript · MCP SDK · GraphQL |
| **LensTechs knowledge agent** — [lenstech-discord.2olhares.com](https://lenstech-discord.2olhares.com) | RAG over a technical Discord. Incremental export → SQLite FTS5 → grounded answers with channel, author, date and permalink. Instructed to never answer from memory. | Python · SQLite FTS5 · Docker |
| **BenchBigBrother** | Multi-camera capture and review for lens disassembly, with LLM-vision part identification. Motion-triggered ring buffer, hardware HEVC encode. | Node · ffmpeg / VAAPI · Anthropic SDK |
| **calsinc** — [calsinc.app](https://calsinc.app) | Calendar sync and booking bridge across Google Calendar accounts. | Node · Google Calendar API · Docker |
| **AutoPost** — [autopost.luxvolt.com.br](https://autopost.luxvolt.com.br) | SaaS for a franchise network: connects the franchisor's marketing hub (Sults) to each franchisee's Instagram and publishes automatically through the official Graph API. Free trial, no card. Automation as a product, not a scenario. | Node · Instagram Graph API · Docker |
| **Make.com / Zapier / n8n** | Years of production scenarios before the custom engine: webhooks, HTTP modules, Google Apps Script bridges, sheet-to-CRM flows. The blueprints are archived alongside the engine that replaced them. | — |
| **ImportRadar** — [importradar.shop](https://importradar.shop) | Import-viability SaaS: scrapes marketplace and supplier pricing, computes landed cost, margin and ROI, flags products needing ANATEL certification. Payments, email, SSL, backups, health monitoring — all mine. | Python / Flask · Playwright · SQLite · Mercado Pago · Traefik · Cloudflare R2 |
| **Leasing simulator** — [leaseing.luxvolt.com.br](https://leaseing.luxvolt.com.br) | Financial model for photovoltaic leasing in condominiums (Rio tariff structure, Lei 14.300 "Fio B"), as an interactive simulator. | Vanilla JS |
| **EletricParts** — parts.luxvolt.com.br | Headless e-commerce storefront for EV-charging parts. | Medusa · Next.js · Postgres · Redis |
| **LensSys** — lenssys.2olhares.com | Multi-tenant service management for cinema equipment repair. Replaces RepairShopr. | Next.js · Supabase |
| **Collimator VCurve** — [colimador-releases](https://github.com/lucas-saldanha-werneck/colimador-releases) | V-curve FFD metrology app for lens collimation (public releases only). | — |
| **Zeiss service manuals** | Two-stage authoring pipeline: training audio → transcript-faithful narrative → professional service manual, cross-referenced against OEM sources. | Whisper · LLM pipeline |

</details>

25+ services on a self-managed VPS: Docker Compose, Traefik v2 with automatic Let's Encrypt (DNS-01 via Cloudflare), off-site backups, self-hosted health monitoring, and a dead-man's-switch pattern for silent-failure detection.

---

### Background

From physics research: co-author of a Physical Review D paper on dark energy ([Phys. Rev. D 71, 043515, 2005](https://arxiv.org/abs/astro-ph/0501643)). Twenty years running production companies. Apple Certified Trainer. I have spent more of my life explaining technical systems to non-technical people than writing code — which turns out to be most of the job.
