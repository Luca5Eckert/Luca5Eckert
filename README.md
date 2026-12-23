# Lucas Eckert

**Software Engineer · Backend · Java & Spring Boot · Distributed Systems**

I build **Java, Spring Boot and PostgreSQL** backend systems that connect applications and data. My work spans distributed systems, shared identity platforms and observability, from understanding the problem to delivery and verification.

[Portfolio & writing](https://lucas-eckert.vercel.app) · [LinkedIn](https://www.linkedin.com/in/lucas-ismael-eckert) · [Email](mailto:lucasismaeleckert@gmail.com)

## Engineering work

At **WEG**, I led the design and production delivery of a shared identity and access platform built with **Java, Spring Boot and PostgreSQL**. Its initial load covered nearly one million records. I migrated authentication and authorization for all applications using the legacy service, preserving their existing APIs through a compatibility layer.

I built an **observability platform** on Kubernetes with OpenTelemetry and a Go backend. It correlates metrics, logs and traces across **six production services**. During the IAM migration, I used its dependency map to verify live traffic between the legacy service and the new platform.

I also consolidated Prometheus reads in Go. In a benchmark covering 63 operations, the console’s operations view went from **21 to 9 queries per request** while preserving results for shared fields.

I use PostgreSQL integration tests, ArchUnit rules and mutation testing to catch regressions in backend contracts and architecture.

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

