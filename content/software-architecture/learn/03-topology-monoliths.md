# Topology in Java: Monoliths

Topology answers how a system is divided into units that are built,
deployed and run. This lesson compares the layered and the modular
monolith. The next one covers services and distribution.

Both use the same domain, an online store with **orders**, **inventory**
and **payment**.

> Baseline: Java 25, Spring Boot 4.2, Jakarta EE 11, Maven.

---

## Criteria for comparing topologies

| Criterion | Question |
|---|---|
| Deployment unit | What must be released together? |
| Boundaries | What stops one part from using another's internals? |
| Data | Who can read and write each table? |
| Failure | What goes down when one part fails? |
| Teams | Who can change and release on their own? |

A framework does not choose the topology. Each one below can serve
several.

| Technology | Monolith | Modular | Services |
|---|---|---|---|
| Jakarta EE | WAR or EAR | Maven modules, EAR | One WAR each |
| Spring Boot | Executable JAR | Spring Modulith | One app each |
| Quarkus | One app | Maven modules | One app each |
| Helidon | One server | Maven modules | One app each |

---

## Layered monolith

One application, packaged and released as a whole, usually organized by
technical layer. Here it is a Jakarta EE WAR for WildFly, Payara or Open
Liberty.

```text
store/
├── pom.xml                      (packaging: war)
└── src/main/java/com/acme/store/
    ├── resource/                Jakarta REST endpoints
    ├── service/                 business rules
    ├── repository/              Jakarta Persistence
    └── model/                   entities
```

The runtime provides the APIs, so the dependency is `provided`:

```xml
<dependency>
  <groupId>jakarta.platform</groupId>
  <artifactId>jakarta.jakartaee-api</artifactId>
  <version>11.0.0</version>
  <scope>provided</scope>
</dependency>
```

One local transaction can span the whole order:

```java
@ApplicationScoped
public class OrderService {

    @Inject OrderRepository orders;
    @Inject InventoryService inventory;
    @Inject PaymentService payments;

    @Transactional
    public Order place(Order order) {
        inventory.reserve(order.items());
        payments.charge(order);
        return orders.save(order);
    }
}
```

This is the great strength of a monolith. Note the limit: if `charge`
calls an external payment provider, a database rollback does **not**
undo the charge.

| Use it when | Watch out for |
|---|---|
| One team, domain still changing | Any class can call any other |
| Simple operations matter | Every change releases everything |
| Strong consistency is needed | Scaling copies the whole application |

**In the repository:** a single `war` or `ear`, top-level packages named
after layers, one `persistence.xml` and entities shared by everything.

---

## Modular monolith

Still **one deployable**, but divided by business capability, with
boundaries that are checked.

![Three modules inside one deployable](../assets/modular-boundaries.svg)

### Spring Modulith

Each direct subpackage of the application package is a module. Types in
its base package are its API. Subpackages are internal.

```text
com.acme.store
├── StoreApplication.java
├── orders/
│   ├── OrderService.java        public API
│   ├── OrderPlaced.java         published event
│   └── internal/                hidden from other modules
├── inventory/
└── payment/
```

A test fails the build on cycles or access to internals:

```java
class ModularityTest {

    @Test
    void verifiesModuleBoundaries() {
        ApplicationModules.of(StoreApplication.class).verify();
    }
}
```

Modules can collaborate through events instead of direct calls:

```java
// orders
@Service
public class OrderService {

    private final OrderRepository orders;
    private final ApplicationEventPublisher events;

    // constructor omitted

    @Transactional
    public void place(Order order) {
        orders.save(order);
        events.publishEvent(new OrderPlaced(order.getId()));
    }
}

// inventory
@Component
class InventoryListener {

    @ApplicationModuleListener
    void on(OrderPlaced event) {
        // reserve stock
    }
}
```

`@ApplicationModuleListener` runs asynchronously, after the commit, in a
new transaction. Stock is now **eventually consistent** with the order,
even inside one process. Add the Event Publication Registry so that
pending events are not lost on a crash.

### Without Spring: Maven modules

With Quarkus, Helidon or Jakarta EE, the build can enforce boundaries.

```text
store/
├── pom.xml                      parent
├── orders-api/
├── orders/                      depends on inventory-api
├── inventory-api/
├── inventory/
└── app/                         assembles the deployable
```

`orders` depends on `inventory-api`, never on `inventory`. Maven rejects
cycles between modules. JPMS (`module-info.java`) can hide packages too,
but check how your framework behaves on the module path.

### Data boundaries

Code boundaries are not enough if every module joins every table. Give
each module its own tables or schema, and refer to other modules by ID.

| Use it when | Watch out for |
|---|---|
| Domain areas are becoming clear | Boundaries decay without checks |
| Teams want autonomy in the code | Releases are still shared |
| A future split is possible | A crash still affects every module |

**In the repository:** packages named after capabilities, Spring
Modulith tests or several Maven modules with `-api` artifacts, and a
single module that produces the deployable.

---

## Key takeaways

- A monolith is defined by its deployment unit, not by poor structure.
- Jakarta EE, Spring, Quarkus and Helidon can all build one.
- A modular monolith needs boundaries that something verifies.
- Asynchronous events bring eventual consistency, even in one process.
- Separate data ownership early if you may split later.
