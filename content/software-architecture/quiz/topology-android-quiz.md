## Q1
In a multi-module Android project, how do Gradle modules relate to services?

### Option A
Each Gradle module is deployed and scaled independently in the cloud.

### Option B [CORRECT]
Gradle modules are build-time boundaries; they usually run in one process and are installed together as one app.

### Option C
Every `:feature:*:impl` module runs in its own isolated Linux process by default.

### Option D
A single-module Android app cannot use Kotlin packages at all.

### Explanation
On Android, modules are **not** microservices. A modular Android app is still a client monolith delivered as an APK or App Bundle, where Gradle modules separate code and dependencies at build time.

===

## Q2
Which statement correctly distinguishes Gradle's `api` configuration from an `:api` module in a feature split?

### Option A
They are synonyms that have the exact same effect on compile-time visibility.

### Option B
`implementation` leaks a dependency into consumers, while `api` hides it.

### Option C [CORRECT]
An `:api` module holds public contracts (such as navigation keys), whereas Gradle's `api` dependency configuration exposes a transitive dependency on the consumer's classpath.

### Option D
Kotlin `internal` hides a declaration from other classes in the same `:app` module.

### Explanation
Do not confuse the two: an `:api` module (like `:feature:quiz:api`) is a **module boundary** containing contracts/keys so features avoid depending on each other's `:impl`. Gradle's `api(...)` configuration **leaks** a dependency to consumers, whereas `implementation(...)` keeps it encapsulated.

===

## Q3
With Navigation 3 in a modular Android app, how does `:feature:catalog` navigate to a quiz screen without depending on `:feature:quiz:impl`?

### Option A
`:feature:catalog:impl` directly imports `QuizRoute` from `:feature:quiz:impl`.

### Option B
`:feature:quiz:impl` puts its entire Compose UI inside `:core:model`.

### Option C [CORRECT]
`:feature:quiz:api` defines the serializable `QuizKey : NavKey`; `:feature:catalog` emits an event and `:app` wires the `entryProvider` to push `QuizKey` onto the back stack.

### Option D
It launches an Android dynamic feature using `SplitInstallManager` on every tap.

### Explanation
Keeping the navigation key (`QuizKey`) in `:feature:quiz:api` and the screen (`QuizRoute`) in `:feature:quiz:impl` decouples the features. `:feature:catalog` simply reports an event, and `:app` decides where to navigate in its `NavDisplay` / `entryProvider`.

===

## Q4
In **Play Feature Delivery**, how does the compile-time dependency direction work for an on-demand dynamic feature like `:feature:exam`?

### Option A [CORRECT]
It is reversed: the dynamic feature depends on `:app`, and `:app` does not depend on `:feature:exam` at compile time.

### Option B
`:app` adds `implementation(project(":feature:exam"))` like a normal library module.

### Option C
`:feature:exam` replaces `:app` as the main launcher APK.

### Option D
Dynamic features cannot interact with `SplitInstallManager` at runtime.

### Explanation
With `com.android.dynamic-feature`, `:app` lists the module in `dynamicFeatures`, while the dependency arrow points **from the dynamic feature to `:app`**. At runtime, the app requests installation via `SplitInstallManager` when needed.

===

## Q5
An Android app adds `android:process=":import"` to a `<service>` in its manifest. Which consequence must the team plan for?

### Option A
All in-memory singletons are automatically shared across both processes.

### Option B
`Application.onCreate` runs only once for the entire device, never in `:import`.

### Option C
Room databases automatically become lock-free across processes with no extra setup.

### Option D [CORRECT]
The service gets its own memory space: `Application.onCreate` runs again, singletons are not shared, communication needs IPC, and Room needs multi-process care.

### Explanation
A separate `android:process` isolates memory and crashes, which means `Application.onCreate` runs in the new process too, singletons are not shared, cross-process calls require IPC (such as Binder or messages), and databases like Room need explicit multi-process handling.

===

## Q6
In an offline-first Android app using Room and `WorkManager` (`SyncWorker`), why should `content.sync()` be **idempotent**?

### Option A
Because Android only allows `WorkManager` to run once per lifetime of a device.

### Option B [CORRECT]
Because background work can be retried or executed more than once, and users may stay on older app versions that keep calling the backend.

### Option C
Because Room deletes the local database every time `doWork()` returns `Result.success()`.

### Option D
Because `CoroutineWorker` forces every network request to use SOAP/WSDL.

### Explanation
In an offline-first design, the local Room database is the source of truth and `WorkManager` updates it—potentially retrying on `IOException` or running again later. Making `sync()` **idempotent** guarantees that repeated executions leave local data in a consistent state.
