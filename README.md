# Peter Tasca

**I'm a software engineer who turns messy, sprawling software systems into unified data architectures.**

Recently I consolidated $400M+ in transactions across an ERP, CRM, website, and payments processor into a single data platform I built and maintain. By starting with the business process as the foundational unit, I design data models that serve as the backbone for reporting, artificial intelligence, and custom software applications.

```mermaid
flowchart LR
  ERP[ERP]            --> DP[(Unified Data Platform)]
  CRM[CRM]            --> DP
  WEB[Website]        --> DP
  PAY[Payments]       --> DP
  DP --> REP[Reporting]
  DP --> AI[AI / ML]
  DP --> APP[Custom Apps]

Most of my effort goes into what's behind the dashboard: idempotent pipelines so nothing double-counts, reconciliation tests that catch discrepancies before they reach a report, and query optimization from fine-tuned SQL to Next.js server components. Powered by agentic tooling (Claude Code) and self-hosted stacks on AWS (Metabase, Dagster, dbt), I save companies money with open-source tools instead of SaaS.

Before engineering, I taught English literature at UCLA, where my love of close reading came in handy when I took up coding. Outside of work, you can find me reading, writing, cooking, running or swimming.

What I build with

- Data and pipelines: Python, SQL, Pandas, DuckDB, dbt, Dagster
- Platform and cloud: PostgreSQL, AWS (S3, EC2, Aurora), Docker, Metabase, GitHub Actions CI/CD
- Product-facing: TypeScript, React, Next.js, Node.js, Django
- AI engineering: LLM API integration, prompt and evaluation workflows, spec-driven agentic development

About the pinned repositories

My production data-platform work lives in private repositories, so the public pins below show my
full-stack range: a solo-built, full-stack social reading platform and a team-built clinic scheduler
where I led the backend. Happy to walk through the private data-platform work on a call.

Reach me

- Email: tascapeter@gmail.com
- LinkedIn: linkedin.com/in/peter-tasca
