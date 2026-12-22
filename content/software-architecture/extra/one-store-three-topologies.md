# One Store, Three Topologies

This is an illustrative case, not a real company. It follows an online
store whose topology changes only when a concrete problem appears.

---

## Stage 1: layered monolith

Four developers, one product, requirements changing weekly. They ship
one application with one database.

**It works:** one build, one deploy, and placing an order is a single
local transaction.

**The pain, a year later:** a change in payment rules breaks order
history, because any class can call any other.

---

## Stage 2: modular monolith

The team splits the code into `orders`, `inventory` and `payment`, and
adds tests that reject access to internals.

```text
Title:    Modularize before extracting services
Status:   Accepted
Context:  8 developers, frequent regressions, one release train
Decision: Modules by capability, each owning its tables
Consequences:
  + Boundaries are checked on every build
  - Releases are still shared
```

**What went wrong:** the code was split but the tables were not. A
report still joined orders and stock, so every schema change touched
two modules. They had to replace the join with a module API.

---

## Stage 3: one extracted service

Sales campaigns multiply payment traffic, and the payment provider is
slow. Waiting requests exhaust resources used by the whole application.

The team first adds timeouts and limits concurrent calls. They also
want payment to deploy and scale on its own, so they extract it behind a
routing facade.

| Before | After |
|---|---|
| Method call | Network call or event |
| One transaction | Local transactions and a saga |
| One log to read | Tracing across services |

**What went wrong:** a redelivered event charged a customer twice. The
fix was an idempotent consumer that records processed payment keys, and
passing an idempotency key to the provider.

---

## What to take from it

- Each step answered a measured problem, not a trend.
- Data ownership was harder than splitting code.
- Only one service was extracted. The rest stayed a monolith.
- The end state is a hybrid, and that is fine.

**Question for your project:** which pain do you have today, and what is
the smallest change that removes it?
