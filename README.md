# Lucas Eckert

**Backend Software Engineer · Java and Spring Boot · Distributed Systems · Platform Engineering**

I build the backend platforms other applications run on.

[Portfolio](https://lucas-eckert.vercel.app/en) · [LinkedIn](https://www.linkedin.com/in/lucas-ismael-eckert) · [Email](mailto:lucasismaeleckert@gmail.com)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Luca5Eckert/Luca5Eckert/main/assets/convergence-dark.svg">
  <img src="https://raw.githubusercontent.com/Luca5Eckert/Luca5Eckert/main/assets/convergence-light.svg" alt="" width="100%">
</picture>

## Platforms at WEG

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Luca5Eckert/Luca5Eckert/main/assets/platforms-narrow-dark.svg">
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/Luca5Eckert/Luca5Eckert/main/assets/platforms-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Luca5Eckert/Luca5Eckert/main/assets/platforms-dark.svg">
  <img src="https://raw.githubusercontent.com/Luca5Eckert/Luca5Eckert/main/assets/platforms-light.svg" alt="New applications enter the identity platform directly, and legacy ones through a facade. The platform handles identity, access and organization. Logs, metrics and traces go through a central collector to the observability platform, which covers six production services and has a dedicated front end." width="100%">
</picture>

- **[Identity and access platform](https://lucas-eckert.vercel.app/en/experience#identity-platform-case).** I led its design and delivery, with nearly **one million records** in the initial load. A compatibility layer moved every legacy consumer over while preserving the existing APIs.
- **[Observability platform](https://lucas-eckert.vercel.app/en/experience#reliability-case).** I built it from scratch: OpenTelemetry collection on Kubernetes, a Go backend and a dedicated front end with its own design system. It brings together logs, metrics and traces from **six production services**.
- **[The two working together](https://lucas-eckert.vercel.app/en/experience#identity-migration-case).** I used the observability platform's dependency map to verify traffic during the identity migration.

## Projects

### [VellumHub](https://github.com/Luca5Eckert/VellumHub)

Book recommendations that keep working when other services stop.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Luca5Eckert/Luca5Eckert/main/assets/vellumhub-dark.svg">
  <img src="https://raw.githubusercontent.com/Luca5Eckert/Luca5Eckert/main/assets/vellumhub-light.svg" alt="Three services are down, and recommendations still leave from the local copy." width="100%">
</picture>

- **Problem:** if every recommendation asks three services for data, a single outage is enough to stop them.
- **Decision:** Kafka events keep a local copy, using transactional outboxes and idempotent consumers. The trade-off is data that can be slightly behind.
- **Result:** **30 of 30 authenticated reads succeeded** in a controlled test with three upstream services stopped.

[See the system design](https://lucas-eckert.vercel.app/en/projects/vellumhub)

### [Kairos](https://github.com/Luca5Eckert/Kairos)

A search engine that uses the links between texts to rank better evidence.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Luca5Eckert/Luca5Eckert/main/assets/kairos-dark.svg">
  <img src="https://raw.githubusercontent.com/Luca5Eckert/Luca5Eckert/main/assets/kairos-light.svg" alt="A path through a graph lifts three pieces of evidence to the top of the ranking." width="100%">
</picture>

- **Problem:** the text most similar to a question is not always the one that connects the answer.
- **Decision:** ONNX embeddings inside the JVM and pgvector find candidates, then Neo4j spreads relevance through the graph.
- **Result:** ranking quality on multi-hop questions (nDCG@10) rose from **0.65 to 0.96** in an offline evaluation. The cost is p95 latency, from 24 to 479 ms.

[See the experiments](https://lucas-eckert.vercel.app/en/projects/kairos)

## How I check my work

PostgreSQL integration tests, ArchUnit rules and mutation testing. When I work with coding agents, each one gets an isolated Git worktree, and I review the code and the test results before accepting a change.
