# Topology on Android

An Android app is a client installed as one product. Its topology is
about how code is split into modules, what is delivered together and how
it spreads across processes, devices and the backend.

The examples use an illustrative study app with a **catalog**, a
**reader** and **quizzes**.

> Baseline: Kotlin, Jetpack Compose, Android Gradle Plugin 9, Gradle
> Kotlin DSL.

---

## Units of topology

| Unit | What it separates |
|---|---|
| Gradle module | Code and dependencies at build time |
| APK and App Bundle | What is published and installed |
| Process | Memory and crashes at runtime |
| Device target | Phone, watch, TV, car |

| Question | Backend | Android |
|---|---|---|
| Who deploys? | Your pipeline | The store and the user's device |
| Versions live at once | Few, you control | Many, you do not control |
| Scaling copies | Yes | No, one install per user |
| Microservices inside? | Possible topology | Does not apply |

Modules are **not** services. They usually run in one process and are
released together.

---

## Single-module monolith

Everything lives in `:app`, often split into packages by layer.

```text
app/src/main/kotlin/com/example/study/
├── ui/          screens and ViewModels
├── domain/      use cases
└── data/        Room, network, repositories
```

It is a sound choice for a small app or a prototype. Kotlin `internal`
does not help much here, since the whole app is one module.

**In the repository:** `settings.gradle.kts` includes only `:app`.

---

## Modular app

The code is split by feature, with shared capabilities in core modules.
It is still one application.

![Features depend on APIs and core modules](../assets/android-modules.svg)

```kotlin
// settings.gradle.kts
include(":app")
include(":feature:catalog:api", ":feature:catalog:impl")
include(":feature:quiz:api", ":feature:quiz:impl")
include(":core:model", ":core:data", ":core:designsystem")
```

Android Gradle Plugin 9 compiles Kotlin itself, so modules no longer
apply `org.jetbrains.kotlin.android`.

```kotlin
// feature/quiz/impl/build.gradle.kts
plugins {
    alias(libs.plugins.android.library)
    alias(libs.plugins.kotlin.compose)
    alias(libs.plugins.ksp)
    alias(libs.plugins.hilt)
}

android {
    namespace = "com.example.study.quiz.impl"
    compileSdk = 37
    defaultConfig { minSdk = 26 }
    buildFeatures { compose = true }
}

dependencies {
    implementation(project(":feature:quiz:api"))
    implementation(project(":core:data"))
    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler)
}
```

Compose and navigation libraries are omitted. In a real project, move
repeated configuration into **convention plugins**.

### Hilt across modules

A feature can depend on an interface while another module provides it.

```kotlin
// :core:data
interface QuizRepository {
    fun quiz(id: String): Flow<Quiz>
}

@Module
@InstallIn(SingletonComponent::class)
internal interface DataModule {

    @Binds
    fun quizRepository(
        impl: OfflineQuizRepository
    ): QuizRepository
}
```

The app module must depend, directly or transitively, on every module
that contributes bindings.

---

## Boundaries between modules

| Mechanism | Effect |
|---|---|
| `implementation` | Dependency is not exposed to consumers |
| `api` | Dependency leaks into the consumer classpath |
| `internal` | Declaration is visible only inside its module |
| `api` and `impl` modules | Features never see each other's code |

Do not confuse the `api` configuration with an `:api` module.

### Navigation between features

With Navigation 3, the `:api` module holds the **navigation key**. The
`:impl` module holds the screen.

```kotlin
// :feature:quiz:api
@Serializable
data class QuizKey(val quizId: String) : NavKey
```

```kotlin
// :feature:quiz:impl
fun EntryProviderScope<NavKey>.quizEntry() {
    entry<QuizKey> { key -> QuizRoute(key.quizId) }
}
```

```kotlin
// :app
val backStack = rememberNavBackStack(CatalogKey)

NavDisplay(
    backStack = backStack,
    onBack = { backStack.removeLastOrNull() },
    entryProvider = entryProvider {
        catalogEntry(onQuiz = { backStack.add(QuizKey(it)) })
        quizEntry()
    }
)
```

The catalog only reports an event. `:app` decides where it leads, so the
catalog does not depend on the quiz implementation.

| You gain | You pay with |
|---|---|
| Clear ownership | More build files |
| Better incremental builds, if well split | Wiring between modules |
| Features testable in isolation | Risk of tiny, pointless modules |

---

## On-demand delivery

**Play Feature Delivery** splits an App Bundle so that some features are
installed only when needed. It suits a large, rarely used feature, such
as an exam simulator.

The dependency direction is reversed: a dynamic feature depends on
`:app`, and `:app` does not depend on it at compile time.

```kotlin
// app/build.gradle.kts
android {
    dynamicFeatures += setOf(":feature:exam")
}
```

The feature applies `com.android.dynamic-feature` and declares on-demand
delivery in its manifest. The app then requests it:

```kotlin
val request = SplitInstallRequest.newBuilder()
    .addModule("exam")
    .build()

splitInstallManager.startInstall(request)
    .addOnFailureListener { error -> showError(error) }
```

Production code must also observe progress, handle confirmation and
work offline. Navigation support for dynamic features keeps evolving, so
check the current release of the library.

---

## Beyond one process or app

### A second process

```xml
<service
    android:name=".sync.ImportService"
    android:process=":import"
    android:exported="false" />
```

The service gets its own memory space. Consequences:

- `Application.onCreate` runs again in the new process.
- Singletons are **not** shared.
- Communication needs IPC, such as Binder or messages.
- Stores such as Room need explicit multi-process care.

Use it for a concrete isolation need, not for code organization.

### More than one device

```text
:app            phone application
:wear           watch application
:core:model     shared by both
:core:data      shared by both
```

`:app` and `:wear` are separate deliverables built from shared modules.
They do not share memory or a database.

With Kotlin Multiplatform, shared modules can also target iOS or
desktop. On Android, such a module uses the
`com.android.kotlin.multiplatform.library` plugin.

---

## App and backend

The full system is distributed. An **offline-first** app treats the local
database as the source of truth.

![The UI reads Room, which a worker updates](../assets/offline-first.svg)

```kotlin
@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted params: WorkerParameters,
    private val content: ContentRepository
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result =
        try {
            content.sync()
            Result.success()
        } catch (e: IOException) {
            Result.retry()
        }
}
```

Hilt workers also require the Hilt WorkManager setup. Make `sync`
idempotent, because work can run more than once.

| Backend shape | Fits when |
|---|---|
| Static files or CDN | Read-only content |
| General API | Several similar clients |
| Backend for Frontend | Mobile needs differ from the web |

Old app versions stay installed, so backend contracts must remain
compatible.

---

## Choosing and recognizing

| Situation | Reasonable starting point |
|---|---|
| Prototype, one developer | Single module |
| Growing app, several features | Modular app |
| Large, rarely used feature | On-demand module |
| Another form factor | Separate app, shared modules |

| Evidence | Suggests |
|---|---|
| `include` lines in settings | Module structure |
| `com.android.dynamic-feature` | On-demand or split delivery |
| `android:process` in manifests | Multiple processes |
| Several `android.application` plugins | Multiple deliverables |
| Room plus WorkManager | Possible offline-first design |

Confirm by reading dependencies and data flow. Many modules can still
form a tightly coupled app.

---

## Key takeaways

- An Android app is a client monolith that may be modular.
- Gradle modules are build-time boundaries, not services.
- Split by feature and keep implementations hidden.
- Processes, delivery modules and extra devices need concrete reasons.
- Backend compatibility matters because users update at their own pace.
