## Q1
According to the Bass, Clements, and Kazman definition, which three ingredients make up the structures of a software architecture?

### Option A
Controllers, services, and repositories.

### Option B [CORRECT]
Elements, relations, and properties.

### Option C
Docker, Kubernetes, and PostgreSQL.

### Option D
Styles, sprints, and user stories.

### Explanation
The architecture of a system is the set of structures needed to reason about it, made of **elements** (what the parts are), **relations** (how they are connected), and **properties** (what each part can promise, such as latency or ownership).

===

## Q2
What practical test helps distinguish an **architectural decision** from a local design or implementation decision?

### Option A
Whether it uses a third-party framework.

### Option B
Whether it is written in a diagram before coding starts.

### Option C [CORRECT]
How costly it would be to reverse the decision later.

### Option D
Whether it requires at least three classes in the same package.

### Explanation
As popularized by Ralph Johnson and Martin Fowler, architecture focuses on the decisions that are **expensive to get wrong and hard to change later**—such as splitting into services or deciding which module owns customer data—unlike low-cost choices such as renaming a private method.

===

## Q3
Why is the statement *"The system must be fast"* insufficient to guide architectural decisions?

### Option A
Because performance efficiency is not part of ISO/IEC 25010:2023.

### Option B [CORRECT]
Because it lacks a measurable quality scenario (source, stimulus, environment, response, and measure) to design and test against.

### Option C
Because speed can only be improved by moving to microservices.

### Option D
Because quality attributes only matter after deployment to production.

### Explanation
A **quality scenario** turns a vague goal into something concrete and testable—for example, *"500 concurrent users search the catalog and 95% of requests return in under 300 ms."* That gives the team clear criteria to guide trade-offs and validate the result.

===

## Q4
What is the primary purpose of an **Architecture Decision Record (ADR)**?

### Option A
To replace automated unit and integration tests.

### Option B
To list every dependency version in the repository.

### Option C
To force the team to keep the same architecture forever.

### Option D [CORRECT]
To capture the context, decision, and consequences (trade-offs) so the team can later tell whether the reasoning still holds.

### Explanation
An **ADR** is a short note recording the title, status, context, decision, and positive/negative consequences of a choice. Months later, it helps the team understand *why* a trade-off was accepted and whether changed constraints justify revisiting it.

===

## Q5
A developer asks: *"Should our team choose Microservices or MVC?"* Why is that question a **category mistake**?

### Option A [CORRECT]
Because Microservices and MVC answer different architectural dimensions (decomposition vs. presentation) and do not compete as mutually exclusive alternatives.

### Option B
Because MVC can only be used in monolithic databases.

### Option C
Because Microservices forbid any form of user interface or API.

### Option D
Because both are simply names for container runtimes.

### Explanation
A single system combines choices from multiple dimensions. **Microservices** concerns *topology and decomposition*, whereas **MVC** concerns *presentation and interaction*. Comparing them as if you must pick one mixes unrelated perspectives.

===

## Q6
While inspecting an unfamiliar Android repository, you find this file:

```kotlin
// File: domain/Order.kt
import androidx.room.Entity

@Entity
data class Order(val id: Long, val total: Long)
```

What is the best conclusion?

### Option A
The project strictly follows Clean Architecture because the file is inside the `domain` folder.

### Option B
Using Room proves the app is a distributed microservice system.

### Option C [CORRECT]
The import is concrete evidence that `domain` depends on a persistence library, which is a violation or deliberate exception to record—not proof of an isolated domain.

### Option D
The project has no architecture because it lacks a diagram.

### Explanation
Always **look for evidence, not names**. The `domain/` folder name suggests isolation, but importing `androidx.room.Entity` shows a dependency on Room (persistence). In a strict Clean Architecture, that should be flagged as a violation or documented as an intentional exception.
