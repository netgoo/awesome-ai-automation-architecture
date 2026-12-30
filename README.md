# Awesome AI Automation Architecture

> A curated, production-tested repository of enterprise AI automation blueprints, cost benchmarks, failure protocols, and infrastructure architecture patterns. Authored by Alex, Principal AI Infrastructure Architect.

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![Website](https://img.shields.io/badge/Website-wenboom.com-gold.svg)](https://www.wenboom.com)
[![Benchmark API](https://img.shields.io/badge/API-/api/v1/benchmarks.json-blue.svg)](https://www.wenboom.com/api/v1/benchmarks.json)
[![Articles](https://img.shields.io/badge/Articles-17%20published-brightgreen.svg)](https://www.wenboom.com/trends)
[![MCP](https://img.shields.io/badge/MCP-Ready-orange.svg)](https://www.wenboom.com/trends/mcp-protocol-enterprise-impact)

---

## About the Author

**Alex** — Principal AI Infrastructure Architect

15+ years building high-throughput data pipelines, automation infrastructure, and AI agent systems for B2B teams. Focus areas: multi-agent outbound systems, Model Context Protocol (MCP) architecture, visual vs self-hosted orchestration, and zero-glue infrastructure design.

All blueprints in this repository are stress-tested in live deployment before release. No paid sponsorships, no paid reviews — editorial and technical independence is non-negotiable.

- Website: [wenboom.com](https://www.wenboom.com)
- Email: alex@wenboom.com
- Benchmark API: [https://www.wenboom.com/api/v1/benchmarks.json](https://www.wenboom.com/api/v1/benchmarks.json)

---

## Table of Contents

- [4-Pillar Architecture Framework](#4-pillar-architecture-framework)
- [7-Tool Production Stack](#7-tool-production-stack)
- [Published Articles (17)](#published-articles-17)
- [MCP Ecosystem](#mcp-ecosystem)
- [n8n Self-Hosted Resources](#n8n-self-hosted-resources)
- [Benchmark Datasets](#benchmark-datasets)
- [Production Failure Protocols](#production-failure-protocols)
- [Architecture Principles](#architecture-principles)
- [Cost Optimization Guides](#cost-optimization-guides)
- [GEO & AI Agent Infrastructure](#geo--ai-agent-infrastructure)
- [Learning Resources](#learning-resources)
- [Community & Discussion](#community--discussion)
- [Contributing](#contributing)
- [Related Resources](#related-resources)
- [License](#license)

---

## 4-Pillar Architecture Framework

Every production AI automation system is built on four interdependent pillars:

### Pillar 01: Data Waterfall & Cold Enrichment Architecture
**Tools:** Clay, Smartlead

4-tier cascading enrichment across 50+ providers with conditional fallback logic. WCEI optimization from 0.62 to 0.94+, strict SMTP handshake verification, and Smartlead zero-drop delivery with dedicated IP warmup.

**Key Metrics:**
- Deliverability: 98.4%
- WCEI: 0.94+
- Cost per 10k leads: $320
- Enrichment providers: 50+

**Blueprint:** [Pillar 01 — Data Waterfall Infrastructure](https://www.wenboom.com/blueprints/data-waterfall-infrastructure)

---

### Pillar 02: Visual vs Self-Hosted Orchestration
**Tools:** Make.com, n8n, PgBouncer

Hybrid Make + self-hosted n8n topology enforcing the Zero-Glue Theorem. Make handles visual webhooks and SaaS triggers; n8n worker cluster behind PgBouncer handles bulk enrichment.

**Key Metrics:**
- TCO reduction: 83.4% (vs Zapier at 500k executions)
- P99 latency: <50ms
- Connection pooling: PgBouncer transaction mode
- Benchmark volume: 500k monthly executions

**Blueprint:** [Pillar 02 — Visual vs Self-Hosted Orchestration](https://www.wenboom.com/blueprints/visual-vs-self-hosted-orchestration)

---

### Pillar 03: AI Voice Agent Infrastructure
**Tools:** ElevenLabs, Bland AI

Real-Time Latency Bridge pairing visual dialogue state machines with PSTN telephony execution. Sub-800ms latency SLA enforcement, real-time payload sanitization, and async CRM telemetry sync.

**Key Metrics:**
- End-to-end latency: 640ms
- Call completion rate: 89.2%
- Cost per minute: $0.09
- Latency SLA: sub-800ms

**Blueprint:** [Pillar 03 — Production AI Agentic Architecture](https://www.wenboom.com/blueprints/production-ai-agentic-architecture)

---

### Pillar 04: Enterprise Lead Lifecycle & CRM Sync
**Tools:** HubSpot, n8n, Redis

Deterministic State Machine Engine enforcing single-source-of-truth updates in CRM via SHA-256 idempotency tokens. Monotonic lifecycle state transition validation, Dead Letter Queue for out-of-order events.

**Key Metrics:**
- Duplicate contact rate: 0.01%
- State corruption: 0/month
- API failure rate: 0.02%
- Idempotency: SHA-256 tokens

**Blueprint:** [Pillar 04 — B2B Lifecycle Revenue CRM](https://www.wenboom.com/blueprints/b2b-lifecycle-revenue-crm)

---

## 7-Tool Production Stack

| Tool | Pillar | Role | Key Metric | Affiliate |
|------|--------|------|------------|-----------|
| **Clay** | 01 | Data Intelligence | WCEI 0.94+ across 50+ providers | [Link](https://www.wenboom.com/links/clay.html) |
| **Smartlead** | 01 | Outbound Engine | 98.4% deliverability rate | [Link](https://www.wenboom.com/links/smartlead.html) |
| **Make.com** | 02 | Visual Middleware | 83.4% cost reduction vs Zapier | [Link](https://www.wenboom.com/links/make.html) |
| **n8n (Self-Hosted)** | 02 | High Concurrency | Near-zero marginal cost at 100k+ daily executions | [Link](https://www.wenboom.com/links/n8n.html) |
| **ElevenLabs** | 03 | Voice AI | Studio-quality voice generation | [Link](https://try.elevenlabs.io/whkrno5es7pj) |
| **Bland.ai** | 03 | Voice Automation | 640ms end-to-end voice latency | — |
| **HubSpot** | 04 | Lifecycle CRM | 0.01% duplicate contact rate | — |

---

## Published Articles (17)

### Cluster A: Agent Protocol & Data Integrity (6)

1. **[Eradicating Data Poisoning in Multi-Agent Outbound Systems](https://www.wenboom.com/trends/mcp-data-poisoning-security)**
   - Deterministic dedup keys, schema validation gates, WCEI 0.94+ multi-provider waterfall routing
   - 4 production failure modes with deterministic fixes

2. **[Beyond SaaS: Deploying Multi-Agent Systems in Cold Outbound Pipelines](https://www.wenboom.com/trends/beyond-saas-multi-agent-outbound-pipeline)**
   - 3-tier agent mesh architecture with WCEI-optimized Clay enrichment
   - 98.4% deliverability vs 81.2% for legacy SaaS stacks

3. **[The 10-Year Paradigm Shift: Embracing Model Context Protocol (MCP)](https://www.wenboom.com/trends/mcp-protocol-enterprise-impact)**
   - Why custom REST APIs are dying, Zero-Glue Theorem eliminates 14-22% agent failure rates
   - MCP server architecture, client-server negotiation, enterprise migration roadmap

4. **[MCP Tool Poisoning: Eradicating Silent Context Injection](https://www.wenboom.com/trends/mcp-tool-poisoning-defense)**
   - Production-grade security analysis of MCP tool poisoning attacks
   - 4 defense layers: schema validation, sandboxed execution, capability scoping, audit logging

5. **[Multi-Agent Outbound Pipeline Architecture 2026](https://www.wenboom.com/trends/multi-agent-outbound-pipeline-2026)**
   - Complete reference architecture for multi-agent outbound systems
   - Agent mesh, orchestration layer, and delivery infrastructure

6. **[AI Automation Infrastructure 2026: Production Architecture Guide](https://www.wenboom.com/trends/ai-automation-infrastructure-2026)**
   - End-to-end production architecture for AI automation systems
   - 4-tier design with failure protocols and cost optimization

### Cluster B: Orchestration & Cost Optimization (8)

7. **[Serverless vs VPS in 2026: The Hard-Data Cost & Latency Blueprint](https://www.wenboom.com/trends/serverless-vs-vps-2026-cloud-cost-roi)**
   - Hybrid edge architecture with RLRP cold-start resilience (sub-50ms P99)
   - PgBouncer connection pooling, 4 production failure protocols

8. **[Make vs. Zapier: Hard Financial ROI & Architecture Analysis](https://www.wenboom.com/trends/make-vs-zapier-2026-roi)**
   - 83.4% overhead reduction at 500k monthly executions ($266/mo vs $2,399/mo)
   - Visual DAG vs linear chains, 4 production failure protocols

9. **[Make vs. Zapier: Zero-Code MCP Bridge & Semantic Gateway](https://www.wenboom.com/trends/make-vs-zapier-2026-roi-v2)**
   - Zero-Glue Theorem applied to orchestration, production MCP bridge JSON schema
   - Saga compensation transactions, SMB semantic gateway architecture with n8n self-hosted TCO

10. **[Convert REST API to MCP Server: Production-Grade Migration Guide](https://www.wenboom.com/trends/rest-api-to-mcp-server)**
    - TypeScript and Python code, Docker deployment, Zero-Glue architecture
    - OpenAPI-to-MCP schema mapping, 4 production failure protocols

11. **[Make.com Enterprise Overage Pricing: Hidden Costs at Scale](https://www.wenboom.com/trends/make-com-enterprise-overage-pricing)**
    - Deep dive into Make.com overage fees at enterprise scale
    - Cost optimization strategies and n8n migration path

12. **[Make vs Zapier at 100k Operations: Real-World Cost Breakdown](https://www.wenboom.com/trends/make-vs-zapier-100k-operations)**
    - Detailed cost comparison at 100k monthly operations
    - Visual DAG vs linear task tax architecture analysis

13. **[Serverless vs VPS 2026: Production TCO at 1M Executions](https://www.wenboom.com/trends/serverless-vs-vps-2026-production-tco)**
    - Full TCO analysis at 1M monthly executions
    - n8n self-hosted vs managed platform comparison

14. **[Production AI Agentic Architecture: 4-Tier Reference Design](https://www.wenboom.com/blueprints/production-ai-agentic-architecture)**
    - Complete 4-tier reference architecture for production AI agents
    - From data ingestion to delivery with failure protocols

### Cluster C: Voice & CRM (3)

15. **[Data Waterfall Infrastructure: From Raw Lead to CRM Record](https://www.wenboom.com/blueprints/data-waterfall-infrastructure)**
    - Complete data pipeline from raw lead ingestion to CRM record
    - 4-tier enrichment with WCEI optimization

16. **[Visual vs Self-Hosted Orchestration: Make + n8n Hybrid Topology](https://www.wenboom.com/blueprints/visual-vs-self-hosted-orchestration)**
    - Hybrid topology achieving 83.4% TCO reduction
    - Make.com for visual agility, n8n for deterministic high-volume execution

17. **[B2B Lifecycle Revenue CRM: From Lead to Renewal](https://www.wenboom.com/blueprints/b2b-lifecycle-revenue-crm)**
    - Complete B2B revenue lifecycle management
    - Idempotent CRM sync with SHA-256 dedup keys

---

## MCP Ecosystem

### What is MCP?
The Model Context Protocol (MCP) is an open standard that standardizes semantic routing between LLMs and data sources. It eliminates custom REST API bridges by enforcing native protocol boundaries — the Zero-Glue Theorem in practice.

### MCP Resources

- **[MCP Official Specification](https://modelcontextprotocol.io/)** — Official protocol documentation
- **[MCP Server Gallery](https://github.com/modelcontextprotocol/servers)** — Community MCP servers
- **[MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)** — Official TypeScript SDK
- **[MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)** — Official Python SDK

### MCP Articles & Guides

- [The 10-Year Paradigm Shift: MCP and the Death of REST APIs](https://www.wenboom.com/trends/mcp-protocol-enterprise-impact)
- [MCP Tool Poisoning Defense](https://www.wenboom.com/trends/mcp-tool-poisoning-defense)
- [Convert REST API to MCP Server](https://www.wenboom.com/trends/rest-api-to-mcp-server)

### MCP Server Types

| Type | Use Case | Transport |
|------|----------|-----------|
| **File System** | Local file access, code repositories | stdio |
| **Database** | SQL/NoSQL query execution | stdio/SSE |
| **SaaS Integration** | CRM, email, calendar access | stdio/SSE |
| **Vector Store** | RAG, semantic search | SSE |
| **Custom API** | Legacy REST API wrapping | stdio/SSE |

---

## n8n Self-Hosted Resources

### Quick Start

- **[n8n Official Docs](https://docs.n8n.io/)** — Official documentation
- **[n8n GitHub](https://github.com/n8n-io/n8n)** — Source code (45k+ stars)
- **[n8n Docker Compose Template](https://docs.n8n.io/hosting/configuration/docker-compose/)** — Official docker-compose

### Production Architecture

- **Queue Mode**: Redis BullMQ + worker scaling for high concurrency
- **PgBouncer**: Connection pooling for PostgreSQL (transaction mode)
- **Kubernetes**: Helm chart deployment with auto-scaling
- **Backup**: Point-in-time recovery with PostgreSQL WAL archiving

### n8n Articles

- [n8n Queue Mode Docker Compose & Redis Setup](https://www.wenboom.com/trends/n8n-queue-mode-docker-compose-redis) *(coming soon)*
- [n8n Postgres vs SQLite Queue Mode Benchmark](https://www.wenboom.com/trends/n8n-postgres-vs-sqlite-queue-mode-benchmark) *(coming soon)*
- [n8n vs Temporal vs Windmill Orchestration 2026](https://www.wenboom.com/trends/n8n-vs-temporal-vs-windmill-orchestration) *(coming soon)*

### Cost Comparison (500k executions/month)

| Platform | Monthly Cost | 10-Year Cost | Reduction vs Zapier |
|----------|-------------|-------------|---------------------|
| Zapier | $2,399 | $287,880 | Baseline |
| Make.com | $266 | $31,920 | 83.4% |
| n8n Self-Hosted | $180 | $21,600 | 92.5% |

---

## Benchmark Datasets

All benchmark data is available via the machine-readable API:

**Endpoint:** `https://www.wenboom.com/api/v1/benchmarks.json`

**Structure:**
```json
{
  "endpoint": "/api/v1/benchmarks.json",
  "generatedAt": "2026-09-06T...",
  "version": "1.0",
  "source": "src/data/articles.ts (SSOT)",
  "count": 4,
  "benchmarks": [
    {
      "pillar": "01",
      "slug": "data-waterfall-infrastructure",
      "name": "Pillar 01: Data Waterfall & Cold Enrichment Architecture",
      "metrics": { "deliverability": "98.4%", "wcei": "0.94+", "costPer10kLeads": "$320" },
      "benchmarkDetail": {
        "testEnvironment": { "leadVolume": "50,000 monthly leads", "enrichmentProviders": "50+" },
        "architecture": { "tiers": "4", "fallbackLogic": "conditional cascading", "dedupMethod": "SHA-256 deterministic keys" },
        "failureModes": [
          { "mode": "Enrichment timeout (504)", "fix": "RLRP exponential backoff, 500ms initial, max 32s, 5 retries" }
        ]
      }
    }
  ]
}
```

Individual pillar benchmark datasets:
- [Pillar 01 Benchmark JSON](https://www.wenboom.com/benchmarks/data-waterfall-infrastructure.json)
- [Pillar 02 Benchmark JSON](https://www.wenboom.com/benchmarks/visual-vs-self-hosted-orchestration.json)

---

## Production Failure Protocols

### Enrichment API 429 Cascade
**Problem:** Clay provider hits rate limit mid-waterfall. Agent 2 receives null enrichment data, marks lead as qualified, burns domain reputation.
**Fix:** WCEI waterfall routing across 50+ providers; exponential backoff (initial 500ms, max 32s); null payload auto-routed to quarantine queue.

### Database Connection Pool Exhaustion
**Problem:** At 12 concurrent executions, n8n workers open 15+ DB connections each. PostgreSQL max_connections exhausted.
**Fix:** PgBouncer in transaction mode with pool_size=15 per worker. Total connections capped at (workers × 15). Queue overflow routed to Redis buffer.

### Saga Compensation Failure
**Problem:** Multi-system operation: HubSpot write succeeds, Clay enrichment succeeds, Smartlead sync fails. Compensating transaction to rollback HubSpot also fails.
**Fix:** Dead Letter Queue for failed compensations. Idempotency key = SHA-256(lead_id + operation_type). Retry compensation 3x with exponential backoff.

### LLM Personalization Hallucination
**Problem:** Agent 3 receives incomplete company context (null funding data), invents fake funding round in outreach copy.
**Fix:** Schema validation gate rejects incomplete payloads; Agent 3 System Prompt enforces "only state facts present in context; mark unknown fields as [not verified]".

### Smartlead Sending Domain Burn
**Problem:** New sending domain ramps too fast (500 emails/day from day 1). ESP flags domain as spam source.
**Fix:** Dedicated IP warmup protocol: day 1-7 = 20 emails/day, day 8-14 = 50/day, day 15-21 = 100/day, day 22+ = full volume.

### MCP Server Connection Timeout
**Problem:** Server process fails to initialize within 30s. Agent hangs, consuming context window with retry loops.
**Fix:** RLRP circuit breaker at 3 failed connects, fallback to REST cache layer.

### Context Window Overflow
**Problem:** MCP tool returns 50k+ character payload. Agent context window truncates, losing critical downstream data.
**Fix:** Payload size cap at 8k tokens; server-side pagination enforced; large results streamed via resource URI.

---

## Architecture Principles

### Zero-Glue Theorem
Unstable middleware—custom API bridges, hand-coded webhook handlers, brittle transformation scripts—is the primary source of automation failure at scale. The solution: enforce native protocol boundaries between systems, eliminating custom glue code entirely.

### WCEI (Waterfall Credit Efficiency Index)
The ratio of successfully enriched, deduped, qualified records to total API credits consumed across the provider waterfall. Single-vendor enrichment pipelines typically operate at WCEI 0.62 (38% credit waste). A properly configured Clay mesh with 50+ provider fallback routing achieves WCEI 0.94+.

### RLRP (Rate-Limit Resilience Protocol)
Framework for handling API rate limits across multi-system operations: exponential backoff (500ms, 2000ms, 8000ms), circuit breakers at 5 failed connects, fallback to cache layer, and quarantine queues for failed payloads.

### Deterministic Dedup Keys
SHA-256 hashes of normalized_email + company_domain, enforced at ingestion edge before any agent access. Eliminates duplicate lead cross-contamination across webhook, CSV, and API ingestion channels.

### Saga Compensation Pattern
Multi-system operations use compensating transactions: each step has a rollback action. If System C fails after Systems A and B have committed, compensating transactions roll back A and B atomically.

---

## Cost Optimization Guides

### Automation Cost Reduction

- [Make vs Zapier 2026: 83.4% TCO Reduction](https://www.wenboom.com/trends/make-vs-zapier-2026-roi)
- [Serverless vs VPS: Production TCO Analysis](https://www.wenboom.com/trends/serverless-vs-vps-2026-cloud-cost-roi)
- [n8n Self-Hosted: 92.5% Cost Reduction](https://www.wenboom.com/trends/make-vs-zapier-2026-roi-v2)

### Cloud Infrastructure Cost

- **Hetzner**: Best price-performance for n8n self-hosted (~$20/mo for 4GB VPS)
- **DigitalOcean**: Managed databases with simple pricing
- **AWS Lambda**: Serverless for spiky workloads (break-even at 150k invocations/month)
- **Vercel**: Frontend hosting with edge functions

---

## GEO & AI Agent Infrastructure

### AI Crawler Allowlist
robots.txt explicitly allows 10 AI search engine crawlers:
- GPTBot, PerplexityBot, ClaudeBot, anthropic-ai
- Google-Extended, OAI-SearchBot, ChatGPT-User
- CCBot, Bytespider, Applebot

### Machine-Readable Endpoints
- **llms.txt:** [https://www.wenboom.com/llms.txt](https://www.wenboom.com/llms.txt) (also at `/.well-known/llms.txt`)
- **llms-full.json:** [https://www.wenboom.com/llms-full.json](https://www.wenboom.com/llms-full.json)
- **Benchmark API:** [https://www.wenboom.com/api/v1/benchmarks.json](https://www.wenboom.com/api/v1/benchmarks.json)
- **Sitemap:** [https://www.wenboom.com/sitemap.xml](https://www.wenboom.com/sitemap.xml)

### IndexNow Integration
Automatic URL submission to IndexNow on every content update via GitHub Actions. Verification: `8f81014168c14f96ba5e917d5267a57a.txt`

---

## Learning Resources

### Beginner

- [AI Automation Infrastructure 2026: Production Architecture Guide](https://www.wenboom.com/trends/ai-automation-infrastructure-2026)
- [Make vs Zapier: Hard Financial ROI & Architecture Analysis](https://www.wenboom.com/trends/make-vs-zapier-2026-roi)

### Intermediate

- [The 10-Year Paradigm Shift: MCP and the Death of REST APIs](https://www.wenboom.com/trends/mcp-protocol-enterprise-impact)
- [Convert REST API to MCP Server: Production-Grade Migration Guide](https://www.wenboom.com/trends/rest-api-to-mcp-server)
- [Serverless vs VPS: Hard-Data Cost & Latency Blueprint](https://www.wenboom.com/trends/serverless-vs-vps-2026-cloud-cost-roi)
- [Compare step-level token observations in two n8n mission passes](https://github.com/neomundi-io/n8n-nodes-neomundi/blob/f6fb7e6b9d3621b271d114a2583435dce0dba342/examples/02_mission_passes.json)

### Advanced

- [MCP Tool Poisoning: Eradicating Silent Context Injection](https://www.wenboom.com/trends/mcp-tool-poisoning-defense)
- [Make vs Zapier v2: Zero-Code MCP Bridge & Semantic Gateway](https://www.wenboom.com/trends/make-vs-zapier-2026-roi-v2)
- [Eradicating Data Poisoning in Multi-Agent Outbound Systems](https://www.wenboom.com/trends/mcp-data-poisoning-security)

### Official Documentation

- [MCP Official Docs](https://modelcontextprotocol.io/)
- [n8n Official Docs](https://docs.n8n.io/)
- [Make.com Help Center](https://www.make.com/en/help)
- [Clay Documentation](https://docs.clay.com/)

---

## Community & Discussion

- **Website:** [wenboom.com](https://www.wenboom.com)
- **GitHub Issues:** [Report bugs or request features](https://github.com/netgoo/awesome-ai-automation-architecture/issues)
- **Discussions:** [Join the conversation](https://github.com/netgoo/awesome-ai-automation-architecture/discussions)

---

## Contributing

Contributions are welcome! Here's how you can help:

### Add a Resource
1. Fork the repository
2. Add your resource to the appropriate section
3. Ensure it's production-tested or well-documented
4. Submit a Pull Request

### Report an Issue
- Found a broken link? Open an issue
- Have a production failure protocol to share? Submit a PR
- Want to add a new tool? Include benchmark data

### Pull Request Guidelines
- One resource per PR (or closely related group)
- Include a brief description and why it's valuable
- Update the Table of Contents if adding a new section
- All links must use `https://www.wenboom.com/` (with www) for wenboom.com URLs

---

## Related Resources

- **Website:** [wenboom.com](https://www.wenboom.com)
- **Article Index:** [wenboom.com/trends](https://www.wenboom.com/trends)
- **Tool Stack:** [wenboom.com/tools](https://www.wenboom.com/tools)
- **Blueprints:** [wenboom.com/blueprints](https://www.wenboom.com/blueprints)
- **About Alex:** [wenboom.com/about](https://www.wenboom.com/about)
- **Benchmark API:** [https://www.wenboom.com/api/v1/benchmarks.json](https://www.wenboom.com/api/v1/benchmarks.json)
- **Main Repository:** [github.com/netgoo/stellar-shepherd](https://github.com/netgoo/stellar-shepherd)

---

## License

This work is licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).

You are free to:
- **Share** — copy and redistribute the material in any medium or format
- **Adapt** — remix, transform, and build upon the material

Under the following terms:
- **Attribution** — You must give appropriate credit, provide a link to the license, and indicate if changes were made
- **NonCommercial** — You may not use the material for commercial purposes
- **ShareAlike** — If you remix, transform, or build upon the material, you must distribute your contributions under the same license as the original

---

*Last updated: 2026-09-07 | Principal Architect: Alex | Wenboom.com*
