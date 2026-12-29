# An E-commerce Platform in Seven Dimensions

An illustrative platform with many teams, seasonal peaks and separate
sales, inventory and payment domains. Each decision answers a need and
brings a cost.

---

| Dimension | Decision | Why | Cost |
|---|---|---|---|
| Topology and decomposition | Microservices | Teams release alone | Operations |
| Deployment and distribution topology | Containerized services distributed across multiple nodes on AWS | Scale per service | Platform skills |
| Internal | Clean Architecture | Testable rules | Indirection |
| Communication | REST and events | Queries and reactions | Two styles |
| Data | Database per service | Clear ownership | No global join |
| Processing | CQRS and saga | Busy reads, long flows | Delay, undo logic |
| Presentation | MVC | Server-rendered admin | Coupled views |

---

## Following one order

1. The client sends the order over REST to the sales service.
2. Sales stores it as *pending* and publishes an event.
3. Inventory reserves the items and publishes the result.
4. Payment charges the customer.
5. Sales marks the order as *confirmed*.

If payment fails, inventory releases the reservation and sales cancels
the order. The customer may briefly see *pending*: that is eventual
consistency reaching the user interface.

---

## Change one constraint

| If | Then reconsider |
|---|---|
| There is one small team | A modular monolith |
| Reads and writes are similar | Dropping CQRS |
| Stock must never lag | Where the service boundary sits |
| Nobody can run the platform | Managed services or fewer units |

The table above is not a recipe. It is one set of answers for one set of
constraints.
