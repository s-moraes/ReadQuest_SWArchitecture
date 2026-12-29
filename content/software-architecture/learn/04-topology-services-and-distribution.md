# Topology in Java: Services and Distribution

The previous lesson kept the store in one deployable. Now capabilities
run separately, and the network becomes part of the design.

> Baseline: Java 25, Quarkus 3.40 LTS, Helidon 4.5 LTS, Jakarta EE 11,
> Maven.

---

## Microservices

Small services built around business capabilities, each designed to be
deployed independently and owning its data. Containers or network calls
alone do not make a system microservices.

```text
store/
├── orders-service/       Quarkus, own database
├── inventory-service/    Helidon SE, own database
└── payment-service/      own database
```

One repository or many is a separate choice. A monorepo can hold
microservices.

### Synchronous call: Quarkus client

Extension: `quarkus-rest-client-jackson`.

```java
@RegisterRestClient(configKey = "inventory")
@Path("/stock")
public interface InventoryClient {

    @GET
    @Path("/{sku}")
    @Timeout(800)
    @Retry(maxRetries = 2)
    Stock find(@PathParam("sku") String sku);
}
```

```properties
quarkus.rest-client.inventory.url=http://inventory:8080
```

The fault tolerance annotations need
`quarkus-smallrye-fault-tolerance`. Retry only operations that are safe
to repeat.

### The other side: Helidon SE

```java
public class Main {

    public static void main(String[] args) {
        WebServer.builder()
            .port(8080)
            .routing(r -> r.get("/stock/{sku}", (req, res) -> {
                var sku = req.path()
                             .pathParameters()
                             .get("sku");
                res.send("{\"sku\":\"" + sku + "\",\"qty\":7}");
            }))
            .build()
            .start();
    }
}
```

The response is hand-written to keep the example short. Use a JSON media
module in real code.

Helidon 27 renames SE to **Helidon Core**, requires Java 27 and ships
without MicroProfile. This lesson stays on the 4.5 LTS line.

### Asynchronous events: the outbox

Saving to the database and publishing to Kafka are two separate writes.
If one fails, the services disagree. The **transactional outbox** stores
the event in the same transaction as the order.

![Order and outbox saved together, then relayed](../assets/outbox.svg)

```java
@Transactional
public void place(Order order) {
    em.persist(order);
    em.persist(OutboxEvent.orderPlaced(order));
}
```

A relay publishes pending rows. Extensions:
`quarkus-messaging-kafka` and `quarkus-scheduler`.

```java
@Inject
@Channel("orders-out")
Emitter<String> emitter;

@Scheduled(every = "2s")
@Transactional
void relay() {
    for (OutboxEvent e : pending()) {
        emitter.send(e.payload())
               .toCompletableFuture()
               .join();
        e.markSent();
    }
}
```

If the process stops after sending and before committing, the event is
sent again. **Consumers must be idempotent.** With several instances,
also prevent two relays from taking the same rows.

| You gain | You pay with |
|---|---|
| Independent releases and scaling | Network latency and failures |
| Fault isolation, if designed for | Sagas instead of one transaction |
| Team autonomy | Tracing, pipelines, contracts |

**In the repository:** several deployables, separate data sources,
client URLs or topics in configuration, and no shared entity library.

A **distributed monolith** is the warning sign: services that must be
released together, share tables or call each other in long synchronous
chains.

---

## SOA

Service-oriented architecture exposes business capabilities as services
for reuse across applications, often across a whole organization.

| Aspect | SOA (typical) | Microservices |
|---|---|---|
| Scope | Enterprise integration | One product or domain |
| Integration | Often a central bus | Smart endpoints, simple pipes |
| Data | Often shared | Owned by each service |
| Goal | Reuse | Independent change |

These are tendencies, not strict rules. A Jakarta EE consumer of a
shared JMS queue:

```java
@MessageDriven(activationConfig = {
    @ActivationConfigProperty(
        propertyName = "destinationLookup",
        propertyValue = "java:app/jms/Invoices"),
    @ActivationConfigProperty(
        propertyName = "destinationType",
        propertyValue = "jakarta.jms.Queue")
})
public class InvoiceListener implements MessageListener {

    @Override
    public void onMessage(Message message) {
        // hand over to the billing capability
    }
}
```

The queue must be defined in the server or the application. Using JMS
alone does not make a system SOA.

**In the repository:** WSDL or XSD contracts, bus or integration
configuration (such as Apache Camel routes) and canonical data models.

---

## Distributed systems and serverless

A system is network-distributed when cooperating runtime components
communicate across a network boundary. A monolithic application can be
one part of a distributed system when it works with a remote **worker**,
database, broker or cache.

| Shape | Java example |
|---|---|
| Web app plus worker | Two processes from one codebase (co-located via IPC or network-distributed across hosts) |
| Replicated monolith | Multiple instances behind a load balancer; still monolithic in decomposition |
| Managed function | Quarkus on AWS Lambda |

Running multiple processes on one host does not automatically establish
network distribution. Serverless is mainly an execution and operating
model, not a decomposition style—it can host functions, services or
parts of an application. With `quarkus-amazon-lambda`:

```java
public class ReceiptHandler
        implements RequestHandler<OrderPlaced, String> {

    @Override
    public String handleRequest(OrderPlaced event, Context ctx) {
        return "receipt for " + event.orderId();
    }
}
```

Plan for cold starts, execution limits and duplicate events. Quarkus
native builds can reduce startup time, at the cost of longer builds.

---

## Choosing and migrating

| Situation | Reasonable starting point |
|---|---|
| Small team, new product | Modular monolith |
| Stable domain, simple needs | Layered monolith |
| Teams blocked by shared releases | Extract services |
| One part has very different load | Extract that part |
| Many legacy systems to connect | Service-oriented integration |

These are starting points. Constraints and quality attributes decide.

### Strangler Fig

Migrate one capability at a time behind a routing facade.

![A facade routes to the monolith and a new service](../assets/strangler.svg)

1. Choose a capability with a clear boundary.
2. Separate its data ownership.
3. Build the service and route part of the traffic to it.
4. Compare behavior, then move the rest.
5. Delete the old code.

Keeping a way to route back lowers risk, but data written by the new
service must remain usable.

---

## Key takeaways

- Microservices mean independent deployment and data ownership.
- Network calls need timeouts, careful retries and observability.
- The outbox avoids dual writes and can deliver duplicates.
- SOA and microservices differ mostly in scope and goals.
- Distributed does not imply microservices.
- Move gradually, and only for a concrete problem.
