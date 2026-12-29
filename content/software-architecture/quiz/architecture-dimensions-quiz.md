## Q1
Consider a Java project with a single Spring Boot application, packages named `domain`, `application`, `infrastructure`, and `presentation`, repository interfaces in `domain` with implementations in `infrastructure`, REST controllers, Hibernate with PostgreSQL, separated Commands and Queries, and deployment in a single Docker container.

What is the **system topology**?

### Option A
Microservices

### Option B [CORRECT]
Monolithic

### Option C
Serverless

### Option D
Service-Oriented Architecture (SOA)

### Explanation
There is a single main Spring Boot application built and deployed as one unit, which characterizes a **monolithic** topology. Packaging the application in a Docker container does not turn a monolith into microservices.

===

## Q2
Consider a Java project with a single Spring Boot application, packages named `domain`, `application`, `infrastructure`, and `presentation`, repository interfaces in `domain` with implementations in `infrastructure`, REST controllers, Hibernate with PostgreSQL, separated Commands and Queries, and deployment in a single Docker container.

What is the most likely **internal organization**?

### Option A
Event-driven architecture

### Option B
Microkernel (plugin) architecture

### Option C [CORRECT]
Clean Architecture-inspired

### Option D
Pipe-and-filter architecture

### Explanation
The package layout (`domain`, `application`, `infrastructure`, `presentation`) and, especially, placing repository interfaces in `domain` while implementing them in `infrastructure` (inverting the dependency direction) suggest a **Clean Architecture-inspired** organization—provided the actual code dependencies confirm it.

===

## Q3
Consider a Java project with a single Spring Boot application, packages named `domain`, `application`, `infrastructure`, and `presentation`, repository interfaces in `domain` with implementations in `infrastructure`, REST controllers, Hibernate with PostgreSQL, separated Commands and Queries, and deployment in a single Docker container.

What is the **interface interaction style**?

### Option A [CORRECT]
REST

### Option B
gRPC

### Option C
Publish-subscribe messaging

### Option D
GraphQL

### Explanation
The application exposes **REST** controllers, which define an interface interaction style based on HTTP requests and resources. Hibernate/PostgreSQL describes persistence, and separated Commands and Queries describe processing, not the external API style.

===

## Q4
Consider a Java project with a single Spring Boot application, packages named `domain`, `application`, `infrastructure`, and `presentation`, repository interfaces in `domain` with implementations in `infrastructure`, REST controllers, Hibernate with PostgreSQL, separated Commands and Queries, and deployment in a single Docker container.

Which **processing pattern** is present?

### Option A
Saga

### Option B
Batch processing

### Option C
Event sourcing

### Option D [CORRECT]
CQRS

### Explanation
The explicit separation between **Commands** (writes/state changes) and **Queries** (reads) characterizes **CQRS** (Command Query Responsibility Segregation). It does not require event sourcing or separate databases to be applied.

===

## Q5
Consider a Java project with a single Spring Boot application, packages named `domain`, `application`, `infrastructure`, and `presentation`, repository interfaces in `domain` with implementations in `infrastructure`, REST controllers, Hibernate with PostgreSQL, separated Commands and Queries, and deployment in a single Docker container.

What is the **deployment model**?

### Option A
Serverless

### Option B [CORRECT]
Containerized

### Option C
Bare-metal cluster

### Option D
Kubernetes-orchestrated microservices

### Explanation
The application is packaged and run in a single Docker container, so its deployment model is **containerized**. Using Docker alone does not imply Kubernetes orchestration, Serverless functions, or microservices.

===

## Q6
In the same Java project, you see packages named `domain`, `application`, `infrastructure`, and `presentation`. Why should you **not** immediately conclude that the system strictly follows Clean Architecture?

### Option A
Because Clean Architecture is only possible in microservices topologies.

### Option B
Because using Hibernate and PostgreSQL violates Clean Architecture by definition.

### Option C [CORRECT]
Because package names only suggest an organization; confirming Clean Architecture requires verifying the actual dependency directions in the code.

### Option D
Because Clean Architecture forbids separating Commands and Queries.

### Explanation
Package names are a useful clue, not proof. To confirm a Clean Architecture-inspired organization, you must verify actual code dependencies—for example, ensuring `domain` does not directly depend on `infrastructure`, frameworks, or `presentation`.

===

## Q7
A teammate argues: "Our single Spring Boot app runs inside a Docker container, so it is a Kubernetes-based microservice." Based on the architecture dimensions classification, which statement is accurate?

### Option A [CORRECT]
Running a single application in Docker makes its deployment model containerized, while its topology remains monolithic.

### Option B
Docker automatically splits packages into independently deployable services at runtime.

### Option C
Any containerized application is automatically classified as Serverless.

### Option D
Using PostgreSQL and Hibernate requires Kubernetes orchestration.

### Explanation
Topology and deployment are separate dimensions. A single Spring Boot app in a Docker container is still a **monolith** (topology) with a **containerized** deployment model—Docker does not imply microservices, Kubernetes, or Serverless.

===

## Q8
A monolithic Java application runs three replicated instances behind a load balancer. The instances are deployed on separate nodes and use a remote database and message broker. The application is still built and released as one application.

How should this system be classified?

### Option A [CORRECT]
Monolithic application topology, multi-instance and multi-node deployment, network-distributed runtime.

### Option B
Microservices, because it runs on multiple nodes.

### Option C
Modular monolith, because it uses a load balancer.

### Option D
Serverless, because the instances are replicated.

### Explanation
The application remains monolithic because its functionality is built and released as one application. Replication, multiple nodes, a load balancer, and remote infrastructure describe deployment and distribution characteristics; they do not independently change the application's decomposition style.
