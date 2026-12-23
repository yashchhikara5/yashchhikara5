# Yash Chhikara

Backend engineer building reliable distributed systems with **C#/.NET, AWS, and Kubernetes**.

I work on **Cappitech at S&P Global Market Intelligence**, a regulatory-reporting platform with 650+ capital-markets clients and >10% of EU trading volume. Our reconciliation platform processes large regulatory-reporting files across EU, US, Singapore, and Japan environments. My work focuses on performance at scale, effectively-once processing, and production reliability.

### Highlights

- Performance at production scale: production consolidated archives reach **~8 GB zipped**. On a **1.4 GB test archive**, diagnosed the write path with per-phase timing logs (320–336s per 25,000-item batch vs ~2s database phase) and cut end-to-end processing from **7h 21m to 2h 11m (~70%)** with streaming, buffered writes, and bounded batching; fixed zip handling above 2 GB.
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

- **[strava-sync](https://github.com/yashchhikara5/strava-sync)** — .NET 10 Lambda service that syncs Strava activity totals to my portfolio, using SQS with DLQ handling, DynamoDB, SSM, S3, and Terraform.
- **[fraud-risk-project](https://github.com/yashchhikara5/fraud-risk-project)** — End-to-end card-fraud scoring with 40+ device, velocity, and email-domain features, LightGBM, Isolation Forest, SHAP explanations, and a FastAPI service.
- **[graph-fraud-project](https://github.com/yashchhikara5/graph-fraud-project)** — Entity-graph fraud detection that surfaces fraud rings; graph features raised AUC from 0.911 to 0.937.
- **[yash-portfolio](https://github.com/yashchhikara5/yash-portfolio)** — My portfolio site.

### Connect

[Website](https://yashchhikara.com) · [LinkedIn](https://www.linkedin.com/in/yashchhikara) · [work@yashchhikara.com](mailto:work@yashchhikara.com)
