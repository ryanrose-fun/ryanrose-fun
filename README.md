# Ryan Rose

**Freelance software engineer · Rust, Python & C++**

I’ve spent 10+ years building backend systems, desktop software and APIs. I’m especially interested in what happens when a request times out, two processes disagree or an AI agent needs a person to make the final call.

Based in Hampshire, UK. Available for remote contracts and hybrid work in London.

[Portfolio & résumé](https://underpin.cloud/) · [Engineering case studies](https://underpin.cloud/engineering) · [LinkedIn](https://www.linkedin.com/in/ryan-rose-1516a1243/) · [ryan@underpin.cloud](mailto:ryan@underpin.cloud)

## Featured AI case studies

### [Channel](https://github.com/ryanrose-fun/channel-multi-ai-engine) · One API for multiple models

How do you change the model that writes a report without changing the rest of the workflow?

I built and open-sourced a Rust gateway that lets an application choose a model for each step. One model can extract figures, another can draft the report and a third can check the numbers against the source. The repository includes tests for the API and multi-step workflows.

**Worth exploring** · Provider routing, failover and per-request costs on Cloudflare Workers with D1 and R2.

### [Parley](https://github.com/ryanrose-fun/parley) · Spending limits for AI agents

A purchasing agent loses its connection before it gets a receipt. A second agent retries the order. Should the same budget be charged twice?

I built a Rust escrow simulator that flags the second purchase for human review while the original funds are on hold. One test submits a release and a refund at the same time, then checks that only one succeeds and the balances agree. All funds are simulated.

**Worth exploring** · Delegated authority, approval rules and concurrent settlement.

## Explore the code

| Project | What to look for |
| --- | --- |
| [**Rust GPU Finance**](https://github.com/ryanrose-fun/rust-gpu-finance-public) | How a Rust reconciliation engine compares payment records on the GPU, flags discrepancies and recovers after a restart. [Engineering write-up](https://underpin.cloud/rust-engine) |
| [**Royal AI**](https://github.com/ryanrose-fun/royal-ai-open) | How a local model returns a claim alongside the original passage and line number so a reviewer can check it. |
| [**Call Companion**](https://github.com/ryanrose-fun/call-companion) | A Windows prototype that combines local speech transcription with streamed suggestions for practice and consented calls. |
| [**C++ worker lifecycle**](https://github.com/ryanrose-fun/cpp-worker-lifecycle) | A C++20 demo of queue limits, ownership and safe shutdown. [Trace a crash in WinDbg](https://github.com/ryanrose-fun/cpp-worker-lifecycle/blob/main/docs/debugging.md) |
| [**Work Orders**](https://github.com/ryanrose-fun/work-orders-api) | How a React console and FastAPI backend handle two people editing the same order. [Read the design decisions](https://github.com/ryanrose-fun/work-orders-api/blob/main/docs/decisions.md) |
| [**GPU rental tracker**](https://github.com/ryanrose-fun/crypto-gpu-arbitrage-case-study) | I tracked 2,958 bids to see how rental costs and token prices affected returns. [Try the simulator with sample data](https://ryanrose-fun.github.io/crypto-gpu-arbitrage-case-study/) |
| [**Python enquiry review**](https://github.com/ryanrose-fun/python-enquiry-review) | A small, deterministic review workflow with fictional data and unit tests. Runs without external services. |

## Engineering notes

- [Why a GPU rental experiment went from +28.57% to −4.74% estimated ROI](https://github.com/ryanrose-fun/crypto-gpu-arbitrage-case-study#where-did-the-gain-go)
- [Where to put human review in an AI workflow](https://underpin.cloud/guides-ai-workflow-human-review)
- [How to plan an API integration](https://underpin.cloud/guides-api-integration-project)

## Work with me

I take on backend and API projects, native Windows applications and AI integrations. For a contract enquiry, [email me](mailto:ryan@underpin.cloud) with the problem you’re solving, your current stack, the expected duration and where the team works.
