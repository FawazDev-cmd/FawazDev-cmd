# Fawaz Sobowale

**AI/ML Engineer | Software Engineer**

I'm a software engineer focused on AI/ML and backend development. Python is my main language, and I've also built applications with JavaScript.

I like the engineering work behind AI products: making retrieval useful, putting models behind reliable APIs, and testing whether the results actually hold up.

[Portfolio](https://fawazdev-cmd.github.io/) · [Try LoreForge](https://loreforge-jade.vercel.app/) · [Get in touch](mailto:fawazsobowale.dev@gmail.com)

## Selected work

### LoreForge — answers you can trace to the source

LoreForge lets you ask questions about indexed PDFs and check the sources behind an answer. I combined keyword and vector search with Reciprocal Rank Fusion, added citation checks, and built a React interface around the FastAPI backend.

I ran a controlled 32-query evaluation to see whether CrossEncoder reranking actually improved LoreForge's retrieval quality. It didn't in this setup. Hybrid retrieval achieved 0.943 Recall@5, 0.940 MRR@5, and 0.914 nDCG@5, while reranking slightly reduced all three metrics and increased median retrieval latency from 212 ms to 13.18 seconds.

I kept reranking disabled by default and documented the experiment, limitations, and decision. The results cover retrieval quality, not the full RAG application.

[Live application](https://loreforge-jade.vercel.app/) · [Source & architecture](https://github.com/FawazDev-cmd/loreforge) · [Video walkthrough](https://youtu.be/Rc5Mw40AP90)

Demo access: `loreforge-demo-2026`

### Fraud Detection API — reliable inference and careful ML evaluation

I built a fraud prediction API with FastAPI and scikit-learn, then worked on making both its predictions and its evaluation easier to trust. The service validates transaction inputs, checks the model artifact before loading it, and provides clear errors, readiness checks, and structured logs.

I also built a separate, reproducible chronological benchmark to examine class imbalance, possible leakage, and threshold selection. That offline model reached **0.982 ROC-AUC, 0.743 average precision, and 85.3% fraud recall** on the internal test split. It's a useful benchmark, not a claim about the model currently served by the API or real-world performance.

The repository includes Docker setup, CI, and **112 automated tests**.

[Source, API examples & evaluation](https://github.com/FawazDev-cmd/Fraud-Detection-API)

### SentinelStream — from application logs to explainable incidents

SentinelStream processes application logs and groups related anomalies into incidents. I built the asynchronous ingestion and worker pipeline, PostgreSQL persistence, deterministic incident grouping, and paginated APIs. A Streamlit dashboard makes the results easier to inspect.

I also evaluated correctness and performance against an isolated PostgreSQL database. Across three workloads, 1,600/1,600 accepted events were observed persisted, with a highest measured acceptance rate of 85.84 requests/second. HTTP p95 latency stayed below 190 ms, but database-observed persistence p95 increased from 11.60 to 146.80 seconds as workload size grew.

That distinction matters: accepting an event is not the same as durably processing it. The evaluation documents the downstream latency, the system's non-durable queue, and the limits of what was measured.

[Source, architecture & evaluation](https://github.com/FawazDev-cmd/sentinelstream) · [Video walkthrough](https://youtu.be/AFZiWXwH5mg)

### Community Intelligence Agent — structured research inside Slack

This JavaScript/Node.js agent responds to Slack events, gathers public member information, and drafts structured onboarding reports with Gemini. It validates the output, saves results in PostgreSQL, and separates source evidence from AI interpretation so a person can review the report.

[Source & implementation](https://github.com/FawazDev-cmd/community-intelligence-agent) · [Video walkthrough](https://youtu.be/hVzIMP2UxzA)

## Engineering toolkit

| Focus | Tools and techniques |
| --- | --- |
| Applied AI | RAG, hybrid retrieval, reranking, citation validation, structured LLM outputs |
| Machine learning | Python, pandas, scikit-learn pipelines, inference APIs, decision thresholds |
| Backend systems | Python, JavaScript, FastAPI, Node.js, PostgreSQL, asynchronous processing |
| Quality and delivery | pytest, Node tests, Ruff, mypy, Docker, GitHub Actions |

Each repository includes implementation details and setup notes; evaluation results are documented where available.

## Product and business perspective

Before focusing on engineering, I worked in sales, customer success, and marketing at Paal AI and Gambit Markets. That experience still shapes how I think about software: who needs it, what problem it solves, and whether people can actually use it.

**Caleb University | B.Sc. Computer Science**  
Academic requirements completed · Current classification: Second Class Upper (2:1) · Final results pending · Convocation expected 2027.

**APTECH Computer Education | Smart Professional - Artificial Intelligence and Machine Learning**  
Certificate obtained · Grade: Credit. Training covered Python, data science, machine learning, deep learning, NLP, and applied projects.

## Let's connect

I'm open to international remote AI/ML and software engineering roles, including backend and applied AI work. I'm also happy to connect with people building useful products.

**Email:** [fawazsobowale.dev@gmail.com](mailto:fawazsobowale.dev@gmail.com)  
**Secondary email:** [fawazsobo.developer@gmail.com](mailto:fawazsobo.developer@gmail.com)  
**Elsewhere:** [Portfolio](https://fawazdev-cmd.github.io/) · [X](https://x.com/korexxxxxx)
