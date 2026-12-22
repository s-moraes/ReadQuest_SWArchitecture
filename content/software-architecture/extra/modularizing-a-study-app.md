# Modularizing a Study App

An illustrative migration of an Android app from a single `:app` module
to feature and core modules. The app has a catalog, a reader and
quizzes.

---

## The starting point

Builds are slow, the quiz screen reads Room DAOs directly and two people
keep editing the same files.

Before moving anything, note the current clean build time and an
incremental build time. Without them, "faster" is just a feeling.

---

## Step by step

Keep the app releasable after every step.

1. **Extract `:core:model`.** Pure Kotlin types with no Android
   dependencies.
2. **Extract `:core:designsystem`.** Theme and shared composables.
3. **Extract `:core:data`.** Room, network and repositories. Features
   now see interfaces, not DAOs.
4. **Extract one feature.** Start with the quiz: split it into `api`
   and `impl`.
5. **Move navigation wiring to `:app`.** Features report events and do
   not call each other.
6. **Repeat** for reader and catalog.
7. **Add convention plugins** once repetition is visible.

---

## Problems to expect

| Symptom | Likely cause | Fix |
|---|---|---|
| Circular dependency | Features call each other | Depend on `api` |
| Missing Hilt binding | Module not on app classpath | Add dependency |
| Everything recompiles | `api` used everywhere | Use `implementation` |
| Huge `:core` module | Dumping ground | Split by purpose |

---

## When to stop

Stop when ownership is clear and builds are acceptable. A module with two
small files usually costs more than it gives.

Measure the build again and compare it with the numbers from the start.
