# Gabriel Munaro

AI engineer in São Paulo, fluent in English (TOEFL C1). I build LLM applications, RAG assistants and agent workflows, and I work directly with clients and business teams, from scoping to production.

Eight years in banking, fintech and e-commerce, the last three with LLMs. My earlier systems recovered BRL 7.5 million at WHG and saved BRL 3 million a year at Itaú.

## Open source

**[claude-skills](https://github.com/gmunaro/claude-skills)**: my multi-agent workflow for Claude Code. One agent plans, cheaper models implement in parallel git worktrees, and tests decide what is accepted. I compare models by A/B test and blind review, and I logged the cost of 7,439 agent runs to pick the cheapest one that passes. The [cost breakdown](https://github.com/gmunaro/claude-skills/blob/master/hooks/cost-2026-11-28.md) and the [log of every A/B test](https://github.com/gmunaro/claude-skills/blob/master/swarm/scoreboard.md) are public.

**[How I build](https://gmunaro.github.io/how-i-build/)**: a walkthrough of that workflow in production on [Dawnbringer](https://dawnbringergame.com/), my game in 14 languages (free desktop demo out). It merged 900+ pull requests in under four weeks, and 1,400+ since October 2026 counting my second game, [Surto](https://praisetc.com/projects/surto/) (PvP strategy with its own Rust engine, in testing on Windows and Android).

**[OpenStrut](https://github.com/gmunaro/openstrut)**: reinforced-concrete design in the browser, following the Brazilian standard NBR 6118:2023. TypeScript, works offline, tested against published worked examples. [Open the app](https://gmunaro.github.io/openstrut/)

## Client and company work (private code)

- **Recruiting platform**, for a client of my studio, [Praise The Code](https://praisetc.com): an LLM writes job posts, parses resumes and runs pre-interviews, integrated with the Bizneo ATS. Angular, .NET Core.
- **AI solution** for customer service, support, compliance and operations teams.
- **Local LLM:** served a 4B model on a consumer GPU with llama.cpp, fixed the GPU offload (an 8.8k-token prompt went from 15 to 713 tokens/s) and piloted LoRA fine-tuning with eval gates and rollback on synthetic data.
- **Catering platform** with ML-based menu recommendations and payments. Conversion rose 45%. Node.js, C#, SQL.
- **Shopee:** built the order-tracking analytics base over a history of about 1 billion orders, modeled how logistics events drive late deliveries and refunds, calibrated delivery estimates by state, and used multi-agent AI to improve validated pipelines.
- **Stark Bank:** built a RAG assistant over Mastercard's documentation (Gemini model and embeddings) for the business and engineering teams, and rebuilt month-end billing for 700+ corporate clients in Python, SQL and BigQuery, with automated audits. A modular ETL cut the monthly GCP cost of revenue calculation and reconciliation by 80%. I also used LangChain, LangGraph, AWS and Kubernetes there and in studio projects.
- **WHG:** built the fee and cost system for 300+ funds, which recovered BRL 7.5 million.
- **Credit Suisse:** designed, built and launched the bank's official self-service tool for business teams to query IT data.
- **Itaú:** put a machine learning model (ML.NET) into production and automated three regulatory reports (ANBIMA, BACEN, CVM), which saved BRL 3 million a year.

## Stack

- **AI:** LLM applications, RAG and agents (3 years), LangChain and LangGraph (3 years), MCP (2 years), Gemini, Claude Code, evals, observability (cost and run logs)
- **Engineering:** Python and C#/.NET (8 years), TypeScript, Java, FastAPI, Node.js, React, Next.js, Docker, Kubernetes (3 years), CI/CD (5 years)
- **Data and cloud:** SQL, AWS (3 years), GCP, BigQuery, Azure, PySpark, ClickHouse, Power BI
- **In production:** Python, FastAPI, React, Next.js, Azure, Docker (for AI services) and a Java backend I maintained

[LinkedIn](https://www.linkedin.com/in/gabriel-munaro/)
