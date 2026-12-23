# Lucas Eckert

**Software Engineer · Backend · Java & Spring Boot · Distributed Systems**

I build **Java, Spring Boot and PostgreSQL** backend systems that connect applications and data. My work spans distributed systems, shared identity platforms and observability, from understanding the problem to delivery and verification.

[Portfolio & writing](https://lucas-eckert.vercel.app) · [LinkedIn](https://www.linkedin.com/in/lucas-ismael-eckert) · [Email](mailto:lucasismaeleckert@gmail.com)

## Engineering work

### Shared identity and access

At **WEG**, I led the design and production delivery of a shared identity and access platform built with **Java, Spring Boot and PostgreSQL**. Its initial load covered nearly one million records. I migrated authentication and authorization for all applications using the legacy service, preserving their existing APIs through a compatibility layer.

### Observability infrastructure and platform

Our applications lacked shared telemetry standards and a central way to collect and store signals. I designed and built the **observability platform from scratch**, starting with instrumentation conventions and trace context propagation.

I deployed the OpenTelemetry Collector on **Kubernetes** and configured storage and retention for logs in Loki, metrics in Prometheus and traces in Tempo. I built the **Go backend and investigation console** that bring all three signals together across **six production services**.

During the identity migration, I used the dependency map to verify traffic, latency and errors between services. Consolidating Prometheus reads in Go reduced the operations view from **21 to 9 queries per request** in a benchmark covering 63 operations.

[Read the engineering case studies](https://lucas-eckert.vercel.app/en/experience)

## Selected projects

### [VellumHub](https://github.com/Luca5Eckert/VellumHub)
**Event-driven reading and recommendation platform**

VellumHub explores how a reading product can use reading activity and preferences to recommend books without making every read depend on upstream services. Kafka-fed local projections preserve read autonomy in controlled tests; transactional Outbox and idempotent consumers address delivery in selected flows. The repository explains the consistency trade-offs and distributed verification.

### [Kairos](https://github.com/Luca5Eckert/Kairos)
**Hybrid knowledge retrieval backend**

Kairos investigates when relationships between concepts improve retrieval beyond vector similarity. Its Java backend combines PostgreSQL/pgvector, Neo4j graph propagation and local ONNX embeddings; reproducible offline evaluations compare ranking quality and query cost.

## How I work

I start with the problem and the people using the system, turn requirements into specifications and acceptance criteria, and review architectural trade-offs before implementation. I use Orca to orchestrate coding agents in Git worktrees, with versioned context and human review. CI quality gates provide feedback on changes; I remain responsible for reviewing the evidence and accepting the result.

Explore the project repositories for architecture and tests, or the [portfolio](https://lucas-eckert.vercel.app) for longer case studies and technical articles.

