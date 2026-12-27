# Ryan Rose
### Freelance Software Engineer · Rust, Python & C++

I’m a freelance software engineer with 10+ years of experience building backend systems, desktop applications and APIs. I work mainly in Rust, Python and C++, with a focus on how systems handle failures, recover data and track costs.

Based in **Hampshire, UK** · Available for **remote contracts and London hybrid work**.

[Portfolio & résumé](https://underpin.cloud/) · [Engineering case studies](https://underpin.cloud/engineering) · [Email me](mailto:ryan@underpin.cloud) · [LinkedIn](https://www.linkedin.com/in/ryan-rose-1516a1243/)

## Featured AI case studies

### Channel

I built [**Channel**](https://github.com/ryanrose-fun/channel-multi-ai-engine) to route requests to different AI models through one API. A reporting workflow can use one model to extract figures, another to draft the report and a third to check the numbers against the source.

Channel handles provider failover and records the cost of each request. It runs on Cloudflare Workers with D1 and R2.

### Parley

I built [**Parley**](https://github.com/ryanrose-fun/parley) in Rust to explore how much spending authority to give an AI agent. In one scenario, a second agent retries a purchase while the first still has funds on hold. Parley flags the possible duplicate for human review.

The tests use simulated funds to show what happens when a release and a refund arrive at the same time. Only one can succeed.

## Start with the code

| Repository | What to inspect |
| --- | --- |
| [**GPU rental tracker**](https://github.com/ryanrose-fun/crypto-gpu-arbitrage-case-study) | I tracked 2,958 bids to see how rental costs and token prices affected returns. [Try the browser demo](https://ryanrose-fun.github.io/crypto-gpu-arbitrage-case-study/) with sample data. |
| [**C++ worker lifecycle**](https://github.com/ryanrose-fun/cpp-worker-lifecycle) | A focused C++20 demonstration of ownership, backpressure, safe shutdown, concurrent producers and Windows debugging. |
| [**Work Orders API + React console**](https://github.com/ryanrose-fun/work-orders-api) | A TypeScript interface backed by FastAPI: create orders, change status, validate input and recover safely from concurrent edits. |

The C++ and FastAPI projects are standalone demonstrations. The tracker includes the archived bot code and an offline simulator.

## Commercial experience. Engineering focus.

| **10+** | **2,000+** | **$200M+** | **$50M+** |
| --- | --- | --- | --- |
| Years of experience | Clients supported | Growth driven | Career portfolio fundraising |


## Who I’ve worked with

Experience and collaborations featured on my résumé website include **Ethereum, Mythical, Swift, NinjaTrader, Pall Corporation, Lakeside North Harbour, Etsy, AI Acquisition, ToyZone, Flare, Wintermute and Karate Combat**.

[Explore my experience and collaborations →](https://underpin.cloud/)

## Selected engineering work

| Project | Engineering focus | Explore |
| --- | --- | --- |
| **Rust GPU Finance** | Rust and GPU payment reconciliation across internal and provider events; Kafka streaming, discrepancy reporting, durable recovery and measured million-payment workloads. | [Case study](https://underpin.cloud/rust-engine) |
| **Mural AI Radar Studio** | Native Windows C++ radar simulation with maritime scenarios, geospatial data and recorded exercises. | [Case study](https://underpin.cloud/projects-mural-radar-studio) |
| **AI Acquisition** | Python and C++ integrations connecting collaboration tools, call activity and reporting workflows across a 200-person sales team. | [Case study](https://underpin.cloud/projects-ai-acquisition) |
| **Toyzone** | Operational software linking product sourcing, inventory, shipping and delivery. | [Case study](https://underpin.cloud/projects-toyzone) |
| **Telecom operations** | Engineer workflows, photo evidence, AI-assisted checks and completion reporting. | [Case study](https://underpin.cloud/projects-telecom-operations) |

These links describe portfolio projects. They do not imply that client source code is publicly available; implementation status and evidence are documented in each case study.

## Technical toolkit

| Area | Technologies |
| --- | --- |
| Languages | Rust, Python, C++, TypeScript, JavaScript, SQL, C#, Java, Go |
| Applications & integration | React, FastAPI, REST APIs, webhooks, backend and full-stack development |
| Data | PostgreSQL, MySQL, DynamoDB, SQLite, ETL and data pipelines |
| Cloud & delivery | AWS, Microsoft Azure, Docker, Kubernetes, Terraform, Git, GitHub Actions, CI/CD |
| AI & automation | LLM workflows, agents, context retrieval, prompt design, n8n, Make, CRM integrations |

## How I work

- Clarify requirements, constraints and acceptance criteria before implementation.
- Trace failures to their root cause; make focused changes and verify regressions.
- Build validation, observable failure paths and appropriate human review into integrations.
- Deliver documentation and a handover that another engineer can follow.

## Engineering notes & public example

- [How a GPU rental experiment went from +28.57% to -4.74% estimated ROI](https://github.com/ryanrose-fun/crypto-gpu-arbitrage-case-study#where-did-the-gain-go) — separating the rental shortfall from the effect of a falling token price.

- [React interface and concurrency decisions](https://github.com/ryanrose-fun/work-orders-api/blob/main/docs/decisions.md) — why stale edits require a reload, and why uncertain creates are not automatically retried.
- [Reproducible Windows crash-dump walkthrough](https://github.com/ryanrose-fun/cpp-worker-lifecycle/blob/main/docs/debugging.md) — generate a synthetic access violation, preserve matching symbols, inspect it in WinDbg and test the shutdown fix.

- [Planning an API integration](https://underpin.cloud/guides-api-integration-project)
- [Designing an AI workflow with human review](https://underpin.cloud/guides-ai-workflow-human-review)
- [Python enquiry-review example](https://github.com/ryanrose-fun/python-enquiry-review) — a deterministic educational example using fictional data, with unit tests and no external services.

## Contract enquiries

For a software engineering contract, send the **scope, stack, expected duration and working arrangement** to **[ryan@underpin.cloud](mailto:ryan@underpin.cloud)**.

[View my full portfolio and résumé →](https://underpin.cloud/)
