---
name: kmp-ui-testing
description: Writes and runs shared UI tests for Compose Multiplatform apps from commonTest with the multiplatform compose UI test API (runComposeUiTest), finders, assertions, actions and test tags, and wires them to run on Android instrumented tests, the iOS simulator and desktop with Gradle. Use when the user asks to test Kotlin Multiplatform or Compose Multiplatform UI, share UI tests between Android and iOS, set up compose.uiTest dependencies, fix a failing shared UI test, or run iosSimulatorArm64Test or connectedAndroidTest for shared code.
---

# Kotlin Multiplatform UI testing

Write Compose UI tests once in `commonTest` and run them on Android, iOS and desktop.

## When to use

- Testing composables that live in shared code.
- Setting up the Gradle wiring so the same tests run on each target.

## When not to use

- Native iOS UI written in SwiftUI or UIKit; use XCTest and XCUITest.
- Android only UI in an Android only module; plain Android Compose tests are simpler.

## Before you start

- Ask for the Kotlin and Compose Multiplatform plugin versions, and which targets the project has (androidTarget, iosSimulatorArm64, iosX64, jvm desktop, wasm).
- The common test API is marked experimental and its setup has changed between releases. Read the JetBrains guide "Testing Compose Multiplatform UI" for the project's version before editing Gradle files.
- iOS tests need a Mac with Xcode.

## Workflow

1. Dependencies in the shared module's `build.gradle.kts`:

```kotlin
kotlin {
    androidTarget {
        @OptIn(ExperimentalKotlinGradlePluginApi::class)
        instrumentedTestVariant.sourceSetTree.set(KotlinSourceSetTree.test)
    }
    sourceSets {
        commonTest.dependencies {
            implementation(kotlin("test"))
            @OptIn(org.jetbrains.compose.ExperimentalComposeLibrary::class)
            implementation(compose.uiTest)
        }
    }
}

android {
    defaultConfig {
        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }
}

dependencies {
    androidTestImplementation("androidx.compose.ui:ui-test-junit4-android:<version>")
    debugImplementation("androidx.compose.ui:ui-test-manifest:<version>")
}
```

   The `sourceSetTree` line makes Android instrumented tests pick up `commonTest`. Take the androidx versions from the guide or the project's version catalog; they must match the Compose version in use.
2. Give testable elements stable tags in shared code: `Modifier.testTag("login_button")`. Prefer tags or semantics over display text that gets translated.
3. Write the test in `src/commonTest/kotlin`:

```kotlin
import androidx.compose.ui.test.*
import kotlin.test.Test

@OptIn(ExperimentalTestApi::class)
class LoginScreenTest {
    @Test
    fun submitEnablesAfterInput() = runComposeUiTest {
        setContent { LoginScreen(onSubmit = {}) }

        onNodeWithTag("login_button").assertIsNotEnabled()
        onNodeWithTag("email_field").performTextInput("a@example.com")
        onNodeWithTag("password_field").performTextInput("secret123")
        onNodeWithTag("login_button").assertIsEnabled().performClick()
        onNodeWithText("Signing in").assertExists()
    }
}
```

4. Async work: use `waitUntil(timeoutMillis = 5_000) { onAllNodesWithTag("row").fetchSemanticsNodes().isNotEmpty() }` or `waitForIdle()`. For animations, set `mainClock.autoAdvance = false` and step with `mainClock.advanceTimeBy(ms)`.
5. Inject fakes: pass repositories or view models as parameters, or use the project's DI test module, so tests do not hit the network.
6. Run per target:
   - Android (device or emulator running): `./gradlew :shared:connectedAndroidTest`
   - iOS simulator: `./gradlew :shared:iosSimulatorArm64Test` (Apple silicon) or `iosX64Test` (Intel)
   - Desktop: `./gradlew :shared:desktopTest` or the JVM target's test task name
   - List tasks with `./gradlew :shared:tasks --group verification`.
   Replace `:shared` with the module name.
7. In CI, run desktop tests on Linux for fast feedback, iOS tests on a macOS runner, and Android tests on an emulator job.

## Checks / Common mistakes

- Missing `@OptIn(ExperimentalTestApi::class)`, causing compile errors.
- `ui-test-manifest` missing, so Android fails with an activity not found error.
- Android tests not found because the `sourceSetTree` line is missing.
- Platform resources or `expect` declarations without test implementations on one target.
- Text matchers breaking under locale changes; prefer tags.
- Flaky waits: replace `Thread.sleep` or `delay` with `waitUntil`.
- Run every target once before calling the setup done; a test that passes on desktop can fail on iOS.

## Output

- The Gradle changes, the test files, the commands for each target, and the pass or fail result of each run.
