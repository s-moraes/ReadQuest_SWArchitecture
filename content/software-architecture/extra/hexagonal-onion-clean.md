# Hexagonal, Onion and Clean

Three names that appeared over several years and push in the same
direction: keep business rules independent from technical details.

---

## Timeline

| When | Name | Author |
|---|---|---|
| 2005 | Hexagonal, or Ports and Adapters | Alistair Cockburn |
| 2008 | Onion Architecture | Jeffrey Palermo |
| 2012 | Clean Architecture | Robert C. Martin |

---

## Hexagonal

The application talks to the outside world through **ports**, and
**adapters** translate for each technology. A test, a web page and a
message consumer can drive the same core.

The hexagon does not mean six of anything. It is a drawing that leaves
room for several ports.

## Onion

Concentric layers with the domain model at the center. Dependencies point
inward, and inner layers declare the interfaces that outer layers
implement.

## Clean

Martin's article gathered these ideas and others into one picture with a
single **Dependency Rule**: source code dependencies point inward.

---

## What differs

| Aspect | Hexagonal | Onion | Clean |
|---|---|---|---|
| Focus | Inside vs. outside | Domain layers | Dependency rule |
| Inner detail | Left open | Domain services | Use cases |

In practice, projects mix their vocabulary. Judge a codebase by the
direction of its dependencies, not by the name in its README.
