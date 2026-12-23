# Lucas Eckert

**Backend Software Engineer · Java & Spring Boot · Distributed Systems · Platform Engineering**

I build backend systems with Java, Spring Boot and PostgreSQL. My work focuses on shared services, reliable integrations and the tools engineers use to understand production behavior.

[Portfolio & writing](https://lucas-eckert.vercel.app) · [LinkedIn](https://www.linkedin.com/in/lucas-ismael-eckert) · [Email](mailto:lucasismaeleckert@gmail.com)

## Platforms at WEG

**[Identity and access](https://lucas-eckert.vercel.app/en/experience#identity-platform-case)** — I led the design and delivery of a shared identity platform with nearly one million records in its initial load. A compatibility layer let me migrate authentication and authorization for all legacy consumers while preserving existing APIs.

**[Observability](https://lucas-eckert.vercel.app/en/experience#reliability-case)** — I built the platform from scratch, from telemetry standards and OpenTelemetry collection on Kubernetes to storage in Loki, Prometheus and Tempo. My Go backend and investigation console correlate logs, metrics and traces across **six production services**.

I used the dependency map to verify traffic during the identity migration. [See how I tested the cutover](https://lucas-eckert.vercel.app/en/experience#identity-migration-case).

## Selected projects

### [VellumHub](https://github.com/Luca5Eckert/VellumHub) · Event-driven recommendations

How can readers get recommendations when upstream services are unavailable? I built Kafka-fed read models so the recommendation service can serve requests from its own data. In a controlled outage test, **30 of 30 authenticated reads succeeded** with three upstream services stopped.

The interesting trade-off is freshness. The project explores how transactional outboxes, idempotent consumers and local projections affect delivery and read availability.

[Explore the system design](https://lucas-eckert.vercel.app/en/projects/vellumhub)

### [Kairos](https://github.com/Luca5Eckert/Kairos) · Hybrid knowledge retrieval

When does graph traversal improve vector search enough to justify the extra work? I built a Java retrieval pipeline combining local ONNX embeddings, PostgreSQL with pgvector and graph propagation in Neo4j.

I compare retrieval strategies offline, looking at both ranking quality and query latency. The evaluation makes the cost of each extra retrieval stage visible.

[Explore the retrieval experiments](https://lucas-eckert.vercel.app/en/projects/kairos)

## Engineering practice

I use PostgreSQL integration tests, ArchUnit rules and mutation testing to check backend changes. I also work with coding agents in isolated Git worktrees and review the implementation and test results before accepting changes.
