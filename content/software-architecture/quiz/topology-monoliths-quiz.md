## Q1
What primarily defines a **monolith** in software architecture?

### Option A
Poor code organization with no separation of concerns.

### Option B [CORRECT]
Its deployment unit: one application built, packaged, and released as a whole.

### Option C
Running strictly on Jakarta EE with a WAR file.

### Option D
Having no external network dependencies or databases.

### Explanation
A monolith is defined by its **deployment unit**, not by code quality or framework choice. Jakarta EE, Spring Boot, Quarkus, and Helidon can all build monoliths—and a monolith can be either poorly layered or cleanly modularized.

===

## Q2
In a layered monolith, `OrderService.place()` is annotated with `@Transactional`. It reserves inventory in the database, calls an external payment provider via `payments.charge(order)`, and saves the order. If saving the order throws an exception, what happens?

### Option A
The database rolls back and the external payment provider automatically reverses the charge.

### Option B
Neither the database nor the payment provider changes state.

### Option C [CORRECT]
The local database transaction rolls back, but the external payment charge is **not** undone by that rollback.

### Option D
Spring or Jakarta EE converts the call into a distributed Saga automatically.

### Explanation
A local `@Transactional` boundary only covers resources participating in that database transaction. External side effects—such as charging a payment provider over HTTP—are **not** rolled back automatically when the database transaction fails.

===

## Q3
In Spring Modulith, how are module boundaries organized and verified?

### Option A
Every class in the entire project is automatically public to all other packages at compile time.

### Option B
Modules must be deployed as separate Docker containers before verification can run.

### Option C
Boundaries are enforced solely by naming packages `resource`, `service`, and `repository`.

### Option D [CORRECT]
Direct subpackages of the application package are modules (subpackages like `internal` are hidden), and `ApplicationModules.of(...).verify()` fails the build on cycles or illegal access.

### Explanation
Spring Modulith treats each direct subpackage of the main application package as a module, exposing types in its base package as the API and hiding subpackages such as `internal`. Running `ApplicationModules.of(StoreApplication.class).verify()` in a test catches dependency cycles and access to module internals.

===

## Q4
In a Spring Modulith modular monolith, `InventoryListener` uses `@ApplicationModuleListener` to handle `OrderPlaced` published inside `OrderService.place()`. What consistency behavior does this introduce?

### Option A [CORRECT]
Eventual consistency inside one process, because the listener runs asynchronously after commit in a new transaction.

### Option B
Strict linearizable consistency inside the same database transaction as `orders.save()`.

### Option C
Zero consistency guarantees because events are always sent over Kafka.

### Option D
Immediate synchronous rollback of the order if inventory reservation fails.

### Explanation
`@ApplicationModuleListener` runs asynchronously, **after** the publishing transaction commits, in a new transaction. That means inventory becomes **eventually consistent** with the order even inside a single process. Pairing it with the Event Publication Registry avoids losing pending events on a crash.

===

## Q5
When building a modular monolith **without Spring** (for example with Quarkus, Helidon, or Jakarta EE) using Maven modules, how should dependencies be structured?

### Option A
`orders` depends directly on `inventory` and `inventory` depends on `orders`.

### Option B
Every module depends on `app` so all classes can share entities.

### Option C [CORRECT]
`orders` depends on `inventory-api`, never on `inventory`, and a single `app` module assembles the deployable.

### Option D
Each Maven module must be deployed to a separate server to enforce boundaries.

### Explanation
Separating `-api` artifacts prevents modules from seeing each other's implementation details, and Maven automatically rejects dependency cycles between modules. A single `app` module then packages everything into one deployable unit.

===

## Q6
Why are code-level boundaries (like Spring Modulith tests or Maven `-api` modules) not enough on their own in a modular monolith?

### Option A
Because Maven cannot compile more than three modules at once.

### Option B [CORRECT]
Because modules can still stay tightly coupled at the database level if every module joins every table instead of owning its own tables or schema.

### Option C
Because code boundaries prevent adding a second developer to the team.

### Option D
Because JPMS `module-info.java` automatically deletes database foreign keys.

### Explanation
If every module freely reads and writes every table, the modules remain coupled through shared data even when Java packages are clean. Separating data ownership early (distinct tables or schemas, referencing other modules by ID) keeps the boundaries real and makes a future split much safer.
