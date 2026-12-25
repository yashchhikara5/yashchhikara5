# Yash Chhikara

Backend engineer building reliable distributed systems with **C#/.NET, AWS, and Kubernetes**.

I work on **Cappitech at S&P Global Market Intelligence**, where our reconciliation platform processes large regulatory-reporting files for global financial institutions across EU, US, Singapore, and Japan environments. My work focuses on performance at scale, effectively-once processing, and production reliability.

### Highlights

- Cut processing of a **1.4 GB consolidated reconciliation file from 7h 21m to 2h 11m (~70%)** by diagnosing the write path with per-phase timing and fixing it with streaming, buffered writes, and bounded batching.
- Built a **MySQL/Dapper distributed lock** — insert-based acquire, heartbeat with conditional takeover, and instance-scoped release — to provide effectively-once processing over SQS at-least-once delivery.
- Led an **event-driven Notification Service** as primary author, covering data-driven subscriptions, event/delivery ledgers, lease-based dispatch, outbox relay, DLQ handling, Helm deployment, and runbooks.
- Contribute across Scheduler, Delivery, API, and Notification services, with GitHub Actions CI/CD, SonarQube/Mend/Fortify quality gates, and Kubernetes/Helm releases.

### Stack

**Backend:** C#, .NET 8/.NET 10, ASP.NET Core, REST APIs, async/await, concurrency, LINQ, MediatR, Dapper, Polly, JWT, FluentValidation

**Distributed systems:** Event-driven architecture, idempotency, distributed locking, retries, DLQs, outbox pattern, state machines, batch processing

**Data:** MySQL, PostgreSQL, schema design, query optimisation, partition pruning, streaming / buffered I/O

**Cloud & platform:** AWS (S3, SQS FIFO, Lambda, EventBridge, Amazon MQ, CloudWatch), Docker, Kubernetes, Helm, GitHub Actions

**Quality:** NUnit, MSTest, Moq, SonarQube, NLog, health probes, runbooks

### Featured work

- **[hisab](https://github.com/yashchhikara5/hisab)** — Payment matching for Indian businesses: gateway settlements, bank credits and orders, with every exception surfaced. C#/.NET 10, PostgreSQL, lease-locked worker, transactional outbox alerts with DLQ replay. 99.58% matched by value on seeded data; 100k rows with exact counts; kill-9/dual-worker chaos tests converge to identical state.
- **[strava-sync](https://github.com/yashchhikara5/strava-sync)** — .NET 10 Lambda service that syncs Strava activity totals to my portfolio, using SQS with DLQ handling, DynamoDB, SSM, S3, and Terraform.
- **[fraud-risk-project](https://github.com/yashchhikara5/fraud-risk-project)** — End-to-end card-fraud scoring with 40+ device, velocity, and email-domain features, LightGBM, Isolation Forest, SHAP explanations, and a FastAPI service.

### Connect

[Website](https://yashchhikara.com) · [LinkedIn](https://www.linkedin.com/in/yashchhikara) · [work@yashchhikara.com](mailto:work@yashchhikara.com)
