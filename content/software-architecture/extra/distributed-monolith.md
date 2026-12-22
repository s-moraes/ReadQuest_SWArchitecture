# The Distributed Monolith

You split the system into services, but they still have to move
together. You now pay for distribution and get little of the autonomy.

---

## Symptoms

| Symptom | What it reveals |
|---|---|
| Services are released in lockstep | Contracts are not compatible |
| Several services write one table | No data ownership |
| Long chains of synchronous calls | Runtime coupling |
| A shared library of domain entities | One model everywhere |
| Nothing runs without everything | Boundaries are wrong |

---

## Finding it in a repository

- One pipeline that deploys every service at once.
- The same database URL in many configurations.
- A `common` module that changes in most feature pull requests.
- Commits that routinely edit several services together.

None of these is proof alone. Check the history and the runtime calls.

---

## Conway's law

In 1968, Melvin Conway observed that organizations tend to design
systems that mirror how their people communicate.

If one team owns all services, or every feature needs three teams,
drawing more boxes will not create independence. Align service
boundaries with teams that can decide and release on their own.

---

## Ways out

1. Merge services that always change together.
2. Give each table a single owner.
3. Version contracts and keep them backward compatible.
4. Replace chains with events where a delayed result is acceptable.

Merging is not a failure. A good modular monolith beats a tangled set of
services.
