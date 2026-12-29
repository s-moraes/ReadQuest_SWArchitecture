# The Seven Architecture Dimensions

Each dimension is a question you can ask about a system. This lesson
walks through all seven: what to look at, the common options and the
evidence to search for in a repository.

---

## 1. Topology and decomposition

**How is the application logically structured?**

This is the logical structure: applications, modules, and services. It
describes how an application or system is divided into architectural
units, not where those units run at runtime.

| Style | Characteristic |
|---|---|
| Monolith | One application whose functionality is built and released as a unit; its runtime may still have multiple instances or supporting processes |
| Modular monolith | One application released as a unit, with explicit internal module boundaries |
| Microservices | Autonomous services designed to be independently deployable around business capabilities |
| SOA | Services exposing business capabilities for integration and reuse across applications or an organization |

SOA and microservices are not always cleanly separable by a single
technical property; their scope, governance, integration approach and
goals are typical distinctions rather than universal rules.

![Modular monolith compared with microservices](../assets/topology.svg)

Two common confusions:

- **Monolith is not the opposite of distributed.** A monolithic
  application can be one part of a distributed system when it interacts
  with remote workers, databases, caches, brokers or external services.
- **Modular is not distributed.** Modules can have strong boundaries and
  still run in the same process.

The key distinction: **decomposition** describes logical structure;
**distribution** describes physical and runtime arrangement. Be precise
about whether a statement describes the **application** or the
**overall system**.

**In the repository, check:**

- How many applications or executable entry points are there?
- Are there separate build artifacts and independent release pipelines?
- Are module boundaries explicit and enforced?

---

## 2. Deployment and distribution topology

**How are application components packaged, executed, distributed and operated?**

This dimension describes runtime and operational characteristics as a
set of **classification axes**, not as a flat list of competing
architecture styles.

| Axis | Typical options | What it describes |
|---|---|---|
| Process topology | Single-process, multi-process | Whether runtime components execute in one OS process or in separate processes |
| Distribution | Co-located, network-distributed | Whether cooperating components communicate across a network boundary; co-located processes may still communicate through IPC |
| Node topology | Single-node, multi-node | Whether runtime instances or components run on one host or multiple hosts |
| Instance topology | Single instance, replicated instances | Whether one or multiple copies of an application or service are running |
| Packaging | Native executable, JAR/WAR, container image, function package | How software is packaged for execution |
| Execution / operating model | Self-managed process, orchestrated container, managed platform, serverless function | Who or what manages runtime provisioning, scaling and execution |
| Orchestration / platform | Kubernetes, ECS, Nomad, none | Tooling that schedules, deploys and supervises workloads |
| Infrastructure location | On-premises, cloud, hybrid | Where infrastructure and managed dependencies run |
| Scaling | Vertical, horizontal | Whether capacity is increased within a node or by adding instances/nodes |
| Availability arrangement | Single instance, redundant instances, multi-zone, multi-region | How the deployment handles instance, node or location failures |

These axes are not mutually exclusive and are not an exhaustive list of
deployment technologies. A service can run as multiple containerized
processes across several nodes, with horizontal replication across
availability zones. These are simultaneous characteristics of one
deployment, not competing architecture styles.

### Decomposition and deployment examples

| Decomposition style | Possible deployment arrangements |
|---|---|
| Monolith | One process on one node; replicated application instances behind a load balancer; application plus separate worker processes |
| Modular monolith | One process containing all modules; replicated application instances, each containing the same module set |
| Microservices | Independently deployable services running as separate processes, containers or managed workloads across one or more nodes |
| SOA | Cooperating services deployed on shared or separate infrastructure, often integrated across organizational systems |

These are examples, not mandatory mappings. A decomposition style does
not prescribe a unique process, node, packaging or infrastructure
arrangement.

A modular monolith can have multiple deployed instances behind a load
balancer without splitting its internal modules into independently
deployable services. Similarly, a multi-process application on one host
is not necessarily network-distributed; it may use local IPC. Whether
the **overall system** is distributed depends on its runtime components
and network boundaries, not merely on the application's decomposition
label.

![A load balancer in front of two containers](../assets/deployment.svg)

In this example, replicated containers handle traffic behind a load
balancer, while the single database can still be a point of failure.
Containerization is a packaging and runtime choice, not evidence that an
application is a microservice.

**Serverless** is an execution and operating model, not a decomposition
style. It can host functions, services or parts of an application.

**In the repository, check:**

- Application modules and executable entry points indicate application decomposition.
- Separate build artifacts and independent release pipelines may indicate independent deployability.
- Dockerfiles and container manifests indicate packaging.
- Kubernetes, ECS or Nomad manifests indicate orchestration and platform configuration.
- Replica counts, load balancers and autoscaling configuration indicate instance and scaling arrangements.
- Host, network, service-discovery and infrastructure configuration indicate runtime distribution.
- External databases, brokers, caches and APIs indicate dependencies; check whether they are local or network-accessed before claiming network distribution.

Repository files alone do not always prove the running production
topology. Deployment configuration, operational documentation and
runtime evidence may be needed.

---

## 3. Internal organization and dependencies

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

## 4. Communication and integration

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

## 5. Data and persistence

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

## 6. Processing and control flow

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

## 7. Presentation and interaction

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

## Putting it together

| Dimension | Example decision for an online store |
|---|---|
| Topology and decomposition | Microservices |
| Deployment and distribution topology | Containerized, replicated across multiple nodes in the cloud |
| Internal organization | Clean Architecture per service |
| Communication | REST and events |
| Data | Database per service |
| Processing | CQRS and saga |
| Presentation | MVC |

When analyzing a real repository, go dimension by dimension and record:

```text
Dimension:  Data and persistence
Observed:   one PostgreSQL URL shared by two applications
Hypothesis: both write to the same tables
To verify:  compare mappings and migration files
```

The result is a description that others can check, instead of a single
label.
