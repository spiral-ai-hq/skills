---
name: gradle-builds
description: Writes and fixes Gradle builds for Java, Kotlin and Android projects, covering the Kotlin DSL (build.gradle.kts, settings.gradle.kts), version catalogs in libs.versions.toml, convention plugins in a build-logic included build, the build cache and configuration cache, the Gradle wrapper, and diagnosing dependency conflicts with dependencyInsight, platforms, constraints and resolution strategies. Use when a user has a failing Gradle build, a slow build, duplicate class or version conflict errors, wants to migrate from Groovy to Kotlin DSL, add a version catalog, share build logic across modules, or upgrade Gradle or the Android Gradle Plugin.
---

# Gradle Builds

Writes clean multi-module Gradle builds and fixes the usual failures: version conflicts, slow builds and copy-pasted config.

## When to use

- Setting up or cleaning up a multi-module build.
- Moving to the Kotlin DSL, version catalogs or convention plugins.
- Dependency conflicts, duplicate classes, slow or non-cacheable builds.

## When not to use

- Maven projects (unless migrating to Gradle).
- Problems inside application code that only show up at build time; fix the code.

## Before you start

- Run `./gradlew --version` to get the Gradle, Kotlin and JVM versions. For Android, get the Android Gradle Plugin (AGP) version too; each AGP version needs a minimum Gradle version. Check the AGP release notes compatibility table and the Gradle compatibility matrix before upgrading anything.
- Always use the wrapper (`./gradlew`), never a system `gradle`.
- Get the full error output: rerun with `--stacktrace`, and `--info` if needed.

## Workflow

### 1. Settings and repositories

`settings.gradle.kts`:

```kotlin
pluginManagement {
    includeBuild("build-logic")
    repositories { gradlePluginPortal(); google(); mavenCentral() }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories { google(); mavenCentral() }
}
rootProject.name = "shop"
include(":app", ":core", ":data")
```

### 2. Version catalog

`gradle/libs.versions.toml`:

```toml
[versions]
kotlin = "<version>"
junit = "<version>"

[libraries]
junit-bom = { module = "org.junit:junit-bom", version.ref = "junit" }
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter" }

[plugins]
kotlin-jvm = { id = "org.jetbrains.kotlin.jvm", version.ref = "kotlin" }
```

Use it as `implementation(libs.some.lib)`, `testImplementation(platform(libs.junit.bom))` and `alias(libs.plugins.kotlin.jvm)`. Dashes in names become dots in accessors. Fill in real versions from the project or the library's release page.

### 3. Convention plugins

Shared config goes in `build-logic`, not `allprojects {}` or `subprojects {}` blocks.

`build-logic/build.gradle.kts`:

```kotlin
plugins { `kotlin-dsl` }
repositories { gradlePluginPortal(); mavenCentral() }
```

`build-logic/src/main/kotlin/shop.java-library.gradle.kts`:

```kotlin
plugins { `java-library` }
java { toolchain { languageVersion.set(JavaLanguageVersion.of(21)) } }
tasks.withType<Test>().configureEach { useJUnitPlatform() }
```

Modules then apply `plugins { id("shop.java-library") }`. To use the version catalog inside `build-logic`, follow the Gradle docs on sharing catalogs with included builds.

### 4. Performance

`gradle.properties`:

```properties
org.gradle.caching=true
org.gradle.configuration-cache=true
org.gradle.parallel=true
```

- Register tasks lazily: `tasks.register("x")`, not `tasks.create`; configure with `configureEach`.
- Declare task inputs and outputs so tasks can be up to date and cached.
- Configuration cache problems are listed in the HTML report Gradle prints; fix them (usually reading `project` at execution time) rather than turning it off.
- Profile with `./gradlew build --scan` (publishes to a public scan service; ask the user before using it on private code) or `--profile` (local HTML report).

### 5. Dependency conflicts

1. See the tree: `./gradlew :app:dependencies --configuration runtimeClasspath`.
2. Find why a version was picked: `./gradlew :app:dependencyInsight --dependency jackson-databind --configuration runtimeClasspath`.
3. Fix with the least force needed:
   - Align families with a BOM: `implementation(platform("com.fasterxml.jackson:jackson-bom:<version>"))`.
   - Add a constraint: `constraints { implementation("group:artifact:<version>") { because("CVE fix") } }`.
   - Exclude a transitive module only when it is truly unwanted.
   - `resolutionStrategy.force(...)` and `failOnVersionConflict()` as a last resort or to detect drift.
4. Duplicate class errors usually mean two artifacts ship the same classes (relocated groups, old and new names). Find both with `dependencyInsight` and exclude one.

Gradle picks the highest requested version by default; a lower forced version can break libraries at runtime.

### 6. Upgrades

- Fix deprecations first: `./gradlew build --warning-mode all`.
- Upgrade the wrapper: `./gradlew wrapper --gradle-version <version>`, then run again (it updates the wrapper jar and properties). Commit `gradle/wrapper/*`, `gradlew` and `gradlew.bat`.
- Read the upgrade guide for each major version skipped.

## Checks

- `./gradlew build` passes from a clean checkout (`./gradlew clean build`).
- A second run with no changes shows tasks UP-TO-DATE or FROM-CACHE.
- No versions hard-coded outside the catalog (search build files for `:[0-9]`).
- No `allprojects` or `subprojects` config left that belongs in a convention plugin.
- CI uses the wrapper and caches Gradle's user home.

## Common mistakes

- Upgrading Gradle without checking AGP and Kotlin plugin compatibility.
- `implementation` vs `api`: exposing types from a dependency in a library's public API needs `api`.
- Reading files or environment variables at configuration time, which breaks the configuration cache.
- Forcing versions instead of using a BOM.

## Output

- The changed build files, the commands run and their results.
- For conflicts: which modules asked for which versions, the chosen fix and why.
