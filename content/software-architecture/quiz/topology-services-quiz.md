## Q1
In a microservices architecture, what is the risk of writing directly to the database and publishing an event to Kafka as two separate operations inside `place(Order order)`?

### Option A
Kafka automatically merges both writes into a single JDBC transaction.

### Option B [CORRECT]
It creates a dual-write problem: if one write succeeds and the other fails, the database and the event stream disagree.

### Option C
The Quarkus scheduler stops running until both databases are recreated.

### Option D
It violates the requirement that all microservices share one database schema.

### Explanation
Persisting to a database and publishing to a broker like Kafka are two separate writes with no shared local transaction. If one fails after the other succeeds, the services become inconsistent. The **transactional outbox** pattern avoids this by storing the event in the same database transaction as the business entity.

===

## Q2
A relay reads pending `OutboxEvent` rows, sends each payload to Kafka, and calls `e.markSent()`. If the process crashes **after** sending the message but **before** committing `markSent()`, what happens when it restarts?

### Option A
The event is permanently deleted from Kafka.

### Option B
The outbox automatically rolls back the message already sent to Kafka.

### Option C [CORRECT]
The event is sent again (at-least-once delivery), so consumers must be **idempotent**.

### Option D
The database locks the table forever until a manual migration runs.

### Explanation
Because sending to the broker and committing `markSent()` are not atomic, a crash between them causes duplicate publication on retry. Therefore, consumers of outbox-relayed events must be **idempotent** (safe to process the same event more than once).

===

## Q3
Which set of symptoms best identifies a **distributed monolith**?

### Option A
Services stored in a monorepo, each with its own database and independent release pipeline.

### Option B
A modular monolith that uses Spring Modulith and Maven `-api` artifacts.

### Option C
A Quarkus REST client configured with `@Timeout` and `@Retry` on an idempotent GET call.

### Option D [CORRECT]
Services that must be released together, share database tables, or depend on long synchronous call chains.

### Explanation
A **distributed monolith** combines the operational cost of distribution with the tight coupling of a monolith: shared tables, lockstep releases, and long synchronous chains. Storing independent services in a monorepo, by contrast, is just a repository choice and does not make a system a distributed monolith.

===

## Q4
How do **SOA** and **microservices** typically differ in scope, integration, and data ownership?

### Option A [CORRECT]
SOA tends toward enterprise-wide reuse, often with a central bus and shared data; microservices focus on one product/domain with smart endpoints, simple pipes, and service-owned data.

### Option B
SOA prohibits messaging queues, whereas microservices require JMS and WSDL contracts.

### Option C
Microservices always share one canonical database across the entire organization.

### Option D
SOA only applies to single-process desktop applications.

### Explanation
As tendencies (not rigid laws), SOA emphasizes enterprise integration and reuse across applications (often using WSDL/XSD, a central bus, or canonical models), while microservices optimize for independent change within a domain with each service owning its own data.

===

## Q5
Which statement correctly describes the relationship between **distributed systems**, **microservices**, and **serverless**?

### Option A
Any system with more than one process is automatically a microservices architecture.

### Option B
Serverless can only execute a single tiny function and cannot host a whole application.

### Option C [CORRECT]
Any system whose parts cooperate over a network (such as a monolith with a separate worker or cache) is distributed; serverless is primarily an execution and operating model.

### Option D
Adding a JMS queue to a Jakarta EE application automatically turns it into SOA.

### Explanation
**Distributed** simply means components cooperate over a network—a replicated monolith or a web app plus a background worker is already distributed without being microservices. Likewise, **serverless** is mainly an execution/operating model (with trade-offs like cold starts and duplicate events), and using JMS alone does not define SOA.

===

## Q6
In the **Strangler Fig** migration pattern, what is the recommended sequence for moving a capability out of a monolith into a new service?

### Option A
Rewrite the entire monolith in one release, switch DNS immediately, and drop the old database.

### Option B [CORRECT]
Pick a clear boundary, separate its data ownership, build the service behind a routing facade, shift traffic gradually while comparing behavior, and then delete the old code.

### Option C
Copy the monolith's database tables into the new service and let both apps write to the same schema permanently.

### Option D
Delete the old code before routing any traffic to verify the new service fails fast.

### Explanation
The Strangler Fig pattern lowers risk by migrating **one capability at a time** behind a routing facade. Separating data ownership, gradually shifting traffic, comparing behavior, and keeping a rollback path (with compatible data) lets you verify the new service before deleting the old code.
