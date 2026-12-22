# The Seven Architecture Dimensions

Each dimension is a question you can ask about a system. This lesson
walks through all seven: what to look at, the common options and the
evidence to search for in a repository.

---

## 1. Topology and decomposition

**How is the system divided into architectural units?**

This is the high-level structure: applications, modules, services,
processes and deployment boundaries.

| Style | Characteristic |
|---|---|
| Monolith | One application built and deployed as a whole |
| Modular monolith | One deployable with explicit module boundaries |
| Microservices | Autonomous, independently deployable services |
| SOA | Services exposing business capabilities to integrate |
| Distributed system | Processes or machines cooperating |

![Modular monolith compared with microservices](../assets/topology.svg)

Two common confusions:

- **Monolith is not the opposite of distributed.** A monolith that uses
  external queues and services is part of a distributed system.
- **Modular is not distributed.** Modules can have strong boundaries and
  still run in the same process.

**In the repository, check:**

- How many applications or executables are there?
- What is deployed separately?
- Are module boundaries explicit and enforced?
- Which external services does the system need?

---

## 2. Internal organization and dependencies

**How is the code structured, and which way do dependencies point?**

| Approach | Main idea |
|---|---|
| Layered | Responsibilities grouped in layers |
| Clean | Dependencies point toward the core |
| Hexagonal | Core isolated by ports and adapters |
| Onion | Concentric layers around the domain |
| Vertical slice | Code grouped by feature or use case |

In traditional layering, presentation depends on business logic, which
depends on data access. Clean Architecture changes the direction at the
boundary: details depend on the core.

![Outer layers depend on inner layers](../assets/dependency-rule.svg)

These approaches are not mutually exclusive. A Clean Architecture project
still has layers, and can also group code by feature.

### Ports and adapters

The core declares a contract (the **port**). Code outside the core
implements it (the **adapter**).

```kotlin
// Core: knows nothing about the database
interface OrderRepository {
    fun save(order: Order)
}

// Infrastructure: depends on the core
class SqlOrderRepository(
    private val db: Database
) : OrderRepository {
    override fun save(order: Order) = db.insert(order)
}
```

**In the repository, check:**

- Where do business rules live?
- Does the domain import frameworks or database libraries?
- Are interfaces declared in the core and implemented outside it?
- Is code grouped by technical layer or by feature?

---

## 3. Communication and integration

**How do components interact?**

| Style or mechanism | Characteristic |
|---|---|
| Request/response | Caller sends a request and expects a reply |
| RPC | Caller invokes a remote operation |
| Message-driven | Components exchange messages, often via a broker |
| Publish/subscribe | Producer publishes, subscribers receive |
| Event-driven | Components react to facts that happened |

These categories overlap. Event-driven systems often use
publish/subscribe, and RPC is usually request/response.

![A broker delivers one event to three services](../assets/publish-subscribe.svg)

With events, the producer does not need to know its consumers. The price
is that the full flow is harder to follow.

| Synchronous | Asynchronous |
|---|---|
| Caller waits for the result | Caller continues working |
| Simple to follow | Tolerates a slow or offline consumer |
| Failures spread to the caller | Needs handling of duplicates |

A system often uses both, such as REST for queries and events for
background work.

**In the repository, check:**

- Are there HTTP or RPC calls between components?
- Are queues or brokers configured?
- Where are contracts and message schemas defined?
- How are timeouts, retries and duplicate messages handled?

---

## 4. Data and persistence

**How is data organized, accessed, shared and kept consistent?**

Knowing the database is only the start.

| Aspect | Examples |
|---|---|
| Data model | Relational, document, key-value, graph |
| Persistence | SQL, ORM, files, object storage |
| Data access | Repository, Data Mapper, Active Record |
| Ownership | Shared database, database per service |
| Consistency | Strong, eventual |
| Schema evolution | Migrations, schema versioning |

![Shared database compared with service-owned data](../assets/data-ownership.svg)

With service-owned data, other services do not read a service's tables
directly. They ask through its API or consume its events.

This does not require one database server per service. Separate schemas
with access control can also enforce ownership.

**In the repository, check:**

- Which databases and ORM are used?
- Who writes to each set of data?
- Are there migration files?
- Where do transactions begin and end?
- Is there caching or replication?

---

## 5. Processing and control flow

**How are operations and business processes executed?**

| Pattern or approach | Characteristic |
|---|---|
| Transaction Script | One procedure per business operation |
| Domain Model | Rules live in domain objects |
| Pipeline | Processing in chained stages |
| CQRS | Separate models for reads and writes |
| Saga | Local transactions with compensation |
| Workflow | Explicit steps, states and transitions |

### CQRS

![Commands and queries follow separate paths](../assets/cqrs.svg)

CQRS does not require separate databases, microservices or events. It
pays off when reads and writes have very different needs, and adds
needless code when they do not.

### Saga

A saga replaces one large transaction across services with a sequence of
local ones. If a step fails, **compensating actions** undo the effect of
the earlier steps.

![A failed payment triggers compensating actions](../assets/saga.svg)

A compensation is not a database rollback. Other parts of the system may
already have seen the intermediate state.

**In the repository, check:**

- Are commands and queries separated?
- Are there handlers, mediators or state machines?
- Which operations run in the background?
- What happens when a long process fails halfway?

---

## 6. Presentation and interaction

**How is the interface organized, and how do consumers use the system?**

There are two separate questions here.

### Organizing a graphical interface

| Approach | Parts |
|---|---|
| MVC | Model, View, Controller |
| MVP | Model, View, Presenter |
| MVVM | Model, View, ViewModel |
| MVI | Model, View, Intent |
| Component-based | Reusable UI components |

### Exposing capabilities

| Technology or style | Characteristic |
|---|---|
| REST | Resources manipulated through HTTP conventions |
| GraphQL | Client queries a typed schema |
| gRPC | Remote calls, commonly with Protobuf |
| WebSocket | Persistent two-way channel |

REST is not an alternative to MVC. An Android app can use MVVM and call
a REST API whose backend uses Hexagonal Architecture.

**In the repository, check:**

- Is there a UI, and which framework builds it?
- How are state and navigation managed?
- Which APIs and contracts are exposed?

---

## 7. Deployment and infrastructure

**How is the system run, scaled and operated?**

| Aspect | Examples |
|---|---|
| Execution | Processes, managed functions |
| Packaging | JAR, binary, container, function |
| Infrastructure | On-premises, cloud, hybrid |
| Orchestration | Kubernetes, ECS, Nomad |
| Scalability | Vertical, horizontal |
| Availability | Instances, availability zones |

![A load balancer in front of two containers](../assets/deployment.svg)

A monolith can run as several containers. Copying instances changes how
it scales, not how it is divided. In this example, the single database
can still be a point of failure.

Serverless describes how code is executed and operated. It does not, by
itself, define the system's architecture.

**In the repository, check:**

- Are there Dockerfiles or cloud configuration files?
- How are environments and secrets configured?
- What does the CI/CD pipeline deploy, and how is it rolled back?
- Which logs, metrics and traces are available?

---

## Putting it together

| Dimension | Example decision for an online store |
|---|---|
| Topology | Microservices |
| Internal organization | Clean Architecture per service |
| Communication | REST and events |
| Data | Database per service |
| Processing | CQRS and saga |
| Presentation | MVC |
| Deployment | Containers on a cloud provider |

When analyzing a real repository, go dimension by dimension and record:

```text
Dimension:  Data and persistence
Observed:   one PostgreSQL URL shared by two applications
Hypothesis: both write to the same tables
To verify:  compare mappings and migration files
```

The result is a description that others can check, instead of a single
label.
