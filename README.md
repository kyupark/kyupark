### Hi, I'm Kyu Park

**ITSM Operations Lead & Technical Account/Support Manager** based in **Geneva, Switzerland**, building governed AI tooling in Python.

I work in enterprise technical support and Atlassian Service Management (**JSM / Confluence**) operations. My independent open-source projects explore deterministic AI control planes, allowlisted runbook retrieval with clean refusal, and approval-gated **MCP** servers—guided by **"Why I Give AI Less Work"**.

- **Portfolio & Case Studies:** [kyu.co](https://kyu.co)
- **AI Lab & Benchmarks:** [kyu.co/experiments](https://kyu.co/experiments/)
- **LinkedIn:** [linkedin.com/in/kyupark](https://www.linkedin.com/in/kyupark)
- **Contact:** [park@kyu.co](mailto:park@kyu.co)

---

### Independent Reference Architectures & Open Source

| Repository | Focus | Highlights |
|---|---|---|
| [**`jira-ops-mcp-guard`**](https://github.com/kyupark/jira-ops-mcp-guard) | Enterprise MCP · JSON-RPC 2.0 | MCP `2025-06-18` stdio server separating 5 read-only RBAC tools (`untrusted_data` framing, SLA risk, stale-KB audit, Jira Assets CIs) from 2 write tools gated by single-use `jti` HMAC approvals, separation of duties (`approver ≠ requester`), Approved change-ticket checks, and trigger-protected hash-chained SQLite audit logs (synthetic store + standalone `/rest/api/3/search/jql` adapter). |
| [**`itsm-ai-triage-governed`**](https://github.com/kyupark/itsm-ai-triage-governed) | JSM Control Plane · Evals | Deterministic control plane in front of a pluggable drafter (`TemplateDrafter` offline = `0` LLM calls; optional Claude adapter): CH/LI IBAN & secret redaction, content-derived JSM isolation policy, archive-excluding BM25 retrieval (`>= 2` original concepts), `kb_gaps.md`, and golden + held-out adversarial evaluations with documented limitations. |
| [**`data-platform-support-runbook`**](https://github.com/kyupark/data-platform-support-runbook) | L1/L2 Support · SQL | Runnable synthetic data-platform incident demo with SQL freshness/reconciliation checks, Grafana-style dashboard spec, and structured Jira escalation packets. |
| [**`session-vault`**](https://github.com/kyupark/session-vault) & [**`search-fusion`**](https://github.com/kyupark/search-fusion) | Personal AI Lab (MIT) | Utilities extracted from my personal Hermes setup (50+ active scheduled jobs): SQLite FTS5 archiving across agent transcripts and multi-provider search budget tracking. |
| [**`geneva-bench-results`**](https://github.com/kyupark/geneva-bench-results) | Model–Harness Evals | Single-run model–harness visual/cost evaluations from the same brief in fresh VMs (interactive at [kyu.co/experiments](https://kyu.co/experiments/)). |

---

### Experience & Credentials

- **Aura Consortium** (Dec 2026 – Present · Geneva) — Technical Account & Support Manager: investigate platform and integration incidents, operate JSM service delivery workflows and SLA monitoring, and apply AI-assisted operational workflows across Jira, Confluence, Slack, and Microsoft 365.
- **SOPHiA GENETICS** (Jun 2018 – Nov 2025 · Boston → Rolle) — *Support Specialist (Jun 2018) → Support Specialist Lead (Sep 2019), Services team (IT Operations & Customer Services) → Customer Services Operations Lead (Jan 2023)*: shared Jira & Confluence admin (~500 users initially, then Customer Services focus), JSM & Jira Assets configuration, Python/Jira REST API reporting (~80% manual effort reduction), automated follow-up workflows (~40% coordination effort reduction), 4+ years supporting ISO 13485 & ISO 27001 external audits, and Atlassian Rovo AI evaluation + practical AI usage guidance.
- **Boston Children's Hospital** (May 2017 – May 2018 · Boston) — Bioinformatician: built genomic data processing pipelines in C++ and Python.
- **Akamai Technologies** (Feb–Dec 2012 co-op · Cambridge, MA | Sep 2013–Mar 2014 · Seoul) — Technical Support Engineer: troubleshooting across enterprise logs, HTTP, DNS, and SSL/TLS.
- **Credentials:** PeopleCert **ITIL 4 Foundation** · **B.S. Computer Science** (Wentworth Institute of Technology, 2016).
