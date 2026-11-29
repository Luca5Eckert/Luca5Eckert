# Lucas Eckert

**Software Engineer · Backend · Java & Spring Boot · Distributed Systems**

I build **Java, Spring Boot and PostgreSQL** backend systems that connect applications and data. My work spans distributed systems, shared identity platforms and observability, from understanding the problem to delivery and verification.

[Portfolio & writing](https://lucas-eckert.vercel.app) · [LinkedIn](https://www.linkedin.com/in/lucas-ismael-eckert) · [Email](mailto:lucasismaeleckert@gmail.com)

## Engineering work

At **WEG**, I helped architect and deliver a shared **Java/Spring identity and authorization platform to production** with PostgreSQL, a web frontend and Kubernetes. Its initial data load populated 51 tables with nearly one million records. I own a staged transition of legacy identity and organizational capabilities to shared contracts; migration across all consumers and interfaces is **still in progress**.

I also created and evolved backend CI/CD validation with PostgreSQL integration tests, ArchUnit architecture rules, static analysis and minimum coverage gates, turning design constraints into repeatable checks.

Separately, I built an **observability platform**: a Kubernetes/OpenTelemetry pipeline deployed in staging for a Java/Spring pilot, plus a Go backend and investigation interface that bring logs, metrics and traces together for service-level diagnosis.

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

