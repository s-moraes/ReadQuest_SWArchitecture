# Introduction to Software Architecture

Ask a developer to describe the architecture of a project and you will
often hear one label: *"It's Clean Architecture"* or *"It's
microservices."* Each label may be true, yet neither explains the system.

This lesson builds the vocabulary to give a better answer: what
architecture is, why it involves trade-offs, and why one system must be
described from several angles.

---

## What is software architecture?

A widely used definition, from Bass, Clements and Kazman, says that the
architecture of a system is the set of structures needed to reason about
it. Those structures are made of three things:

| Ingredient | Question | Example |
|---|---|---|
| Elements | What are the parts? | Modules, services, databases |
| Relations | How are they connected? | Calls, dependencies, events |
| Properties | What can each one promise? | Latency, ownership, contract |

A shorter view, popularized by Ralph Johnson and Martin Fowler, is that
architecture is about **the important stuff**: the decisions that are
expensive to get wrong and hard to change later.

### Architecture vs. design

There is no sharp line between them. A useful test is to ask what it
would cost to reverse a decision.

| Decision | Cost to reverse | Usually seen as |
|---|---|---|
| Splitting the system into services | High | Architecture |
| Which module owns the customer data | High | Architecture |
| Direction of dependencies in a module | Medium to high | Architecture |
| Using Strategy to calculate a discount | Low | Design |
| Renaming a private method | Very low | Implementation |

Scope and context matter. A choice that is local in a small app may be
architectural in a large platform.

### Every system has an architecture

Even a project where nobody drew a diagram has parts, relations and
properties. The architecture may be accidental, undocumented or
inconsistent, but it exists. This is why we separate:

- **The architecture:** what the system actually is.
- **The architecture description:** documents and diagrams about it.

When the two disagree, the running code and infrastructure show what the
system really does. The documents show what someone intended.

---

## Quality attributes: why architecture matters

Two systems can offer exactly the same features and behave very
differently when traffic grows, a server fails or a rule changes. Those
differences are **quality attributes**.

The ISO/IEC 25010:2023 product quality model names nine characteristics:

| Characteristic | Question it answers |
|---|---|
| Functional suitability | Does it do what is needed? |
| Performance efficiency | Is it fast and economical enough? |
| Compatibility | Can it coexist and exchange data? |
| Interaction capability | Can people use it well? |
| Reliability | Does it keep working? |
| Security | Is it protected against misuse? |
| Maintainability | Can it be changed safely? |
| Flexibility | Can it adapt to new contexts? |
| Safety | Does it avoid causing harm? |

### Make requirements measurable

"The system must be fast" cannot guide a decision. A **quality scenario**
states a situation and a measurable response:

```text
Source:      a customer
Stimulus:    searches the product catalog
Environment: 500 concurrent users
Response:    results are returned
Measure:     95% of requests in under 300 ms
```

Now there is something to design for, and something to test.

---

## Every decision is a trade-off

Architectural decisions rarely improve everything at once.

| Decision | You may gain | You may pay with |
|---|---|---|
| Microservices | Independent deployment | Network failures, operations |
| Caching | Lower latency | Stale data, invalidation |
| Extra layers and ports | Isolation and testability | More code and indirection |
| Asynchronous events | Loose coupling | Harder tracing, delays |
| Replication | Availability | Cost, consistency handling |

So the useful question is not *"Which architecture is best?"* but
*"Best for which goals, under which constraints?"*

Constraints include team size and skills, deadline, budget, regulation
and systems that already exist.

### Record the reasons

An **Architecture Decision Record (ADR)** is a short note that keeps the
reasoning behind a choice:

```text
Title:    Keep a modular monolith
Status:   Accepted
Context:  One small team, one release cycle
Decision: One deployable unit with explicit modules
Consequences:
  + Simple deployment and local transactions
  - Modules cannot be scaled independently
```

Months later, the team can tell whether the context still holds.

---

## Why one label is not enough

Consider this description:

> A modular monolith, organized with Clean Architecture, that exposes
> REST APIs, uses CQRS, stores data in PostgreSQL and runs in containers.

None of these choices contradicts the others, because each one answers a
different question.

![One system seen through seven dimensions](../assets/seven-dimensions.svg)

An **architectural dimension** is a perspective for examining one group
of structural decisions.

| Dimension | Central question |
|---|---|
| Topology and decomposition | How is the application logically structured? |
| Deployment and distribution topology | How are application components packaged, executed, distributed, and operated? |
| Internal organization | How is code structured and dependent? |
| Communication and integration | How do components interact? |
| Data and persistence | How is data owned and kept consistent? |
| Processing and control flow | How are operations executed? |
| Presentation and interaction | How do users and consumers use it? |

Dimension 1 covers **logical decomposition** (how the application is
divided), while Dimension 2 covers its **runtime and deployment
arrangement**. The next lesson explores each of these in turn.

### Lenses, not boxes

These seven dimensions are a study model, not an official taxonomy. They
overlap. CQRS is mainly about processing, but it also affects data
models. Event-driven communication also changes the processing flow.

Comparing **Microservices** with **MVC** as if you had to choose one is a
category mistake: one is about decomposition, the other about
presentation.

---

## Not every concept is the same kind of thing

Besides *which question* a concept answers, ask *what kind* of concept it
is.

| Category | Meaning | Examples |
|---|---|---|
| Style | Recurring way to organize a system | Layered, Microservices |
| Approach | Set of guiding principles | Clean Architecture, DDD |
| Architectural pattern | Solution to a system-level problem | CQRS, Saga |
| Design pattern | Solution to a local design problem | Strategy, Mediator |
| Principle | Guideline that informs decisions | Dependency Inversion |
| Tactic | Decision aimed at a quality attribute | Retry, Caching |

Authors do not all draw these borders in the same place. The goal is not
to memorize labels, but to avoid treating them as synonyms.

Technologies are another thing entirely. Spring Boot, Hibernate,
PostgreSQL, Docker and Kubernetes are tools and platforms. Listing them
does not describe an architecture.

---

## Reading an architecture in practice

When you open an unfamiliar repository:

1. **Look for evidence, not names.** A folder called `domain` does not
   prove that dependencies point toward the domain.
2. **Separate facts from hypotheses.** Write down what you saw and what
   you still need to confirm.
3. **Define the scope.** A rule may hold for one module only.
4. **Allow combinations.** Do not force a single classification.
5. **Note exceptions.** Real projects rarely follow a style everywhere.

### Example: evidence vs. assumption

```kotlin
// File: domain/Order.kt
import androidx.room.Entity

@Entity
data class Order(val id: Long, val total: Long)
```

The folder name suggests an isolated domain. The import shows that this
class depends on Room, a persistence library. In a strict Clean
Architecture, that would be a violation or a deliberate exception worth
recording.

---

## Key takeaways

- Architecture is about elements, relations, properties and the decisions
  that are costly to change.
- Quality attributes and constraints drive those decisions.
- Every decision is a trade-off, so record why it was made.
- One system combines choices from several dimensions.
- Styles, patterns, principles, tactics and technologies differ.
- Conclusions about a codebase need evidence.

---

## References

- **Bass, Clements and Kazman** — *Software Architecture in Practice* (Addison-Wesley, 4th ed., 2021). [SEI / Book page](https://www.sei.cmu.edu/library/software-architecture-in-practice-4th-edition/)
- **Ralph Johnson and Martin Fowler** — Martin Fowler, [Who Needs an Architect?](https://martinfowler.com/ieeeSoftware/whoNeedsArchitect.pdf) (*IEEE Software*, 2003) and [Software Architecture Guide](https://martinfowler.com/architecture/).
- **ISO/IEC 25010:2023** — *Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model*. [ISO standard](https://www.iso.org/standard/78176.html)
- **Architecture Decision Records (ADR)** — Michael Nygard, [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (2011).
