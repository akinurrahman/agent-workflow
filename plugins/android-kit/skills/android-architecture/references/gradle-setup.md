# Gradle setup

The build files of the worked example. They compile as they stand. Every
version, the SDK levels included, is in `gradle/libs.versions.toml`, and
nowhere else. A dependency is added there first and used as `libs.<name>`.

Gradle is the package manager and the build in one. `libs.versions.toml` is
the version list, `build.gradle.kts` the scripts, one per module.

## Root

```kotlin
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.android.kotlin.multiplatform.library) apply false
    alias(libs.plugins.kotlin.multiplatform) apply false
    alias(libs.plugins.kotlin.compose) apply false
    alias(libs.plugins.kotlin.serialization) apply false
    alias(libs.plugins.android.lint) apply false
    alias(libs.plugins.ksp) apply false
    alias(libs.plugins.room) apply false
    alias(libs.plugins.spotless)
}

spotless {
    lineEndings = com.diffplug.spotless.LineEnding.UNIX
    kotlin {
        target("*/src/**/*.kt")
        ktlint(libs.versions.ktlint.get())
    }
    kotlinGradle {
        target("*.gradle.kts", "*/*.gradle.kts")
        ktlint(libs.versions.ktlint.get())
    }
}
```

`lineEndings` and a `.gitattributes` file with `* text=auto eol=lf` keep the
formatter from rewriting every file on Windows. The targets name the source
folders. A target of `**/*.kt` also walks through `build/`, and fails when
another task is writing there.

`.editorconfig`, which ktlint reads:

```ini
root = true

[*.{kt,kts}]
ktlint_code_style = android_studio
ktlint_function_naming_ignore_when_annotated_with = Composable
ij_kotlin_allow_trailing_comma = true
ij_kotlin_allow_trailing_comma_on_call_site = true
```

After changing `.editorconfig`, run `./gradlew --stop` once. A running Gradle
keeps using the old rules.

## `shared/build.gradle.kts`

```kotlin
plugins {
    alias(libs.plugins.kotlin.multiplatform)
    alias(libs.plugins.android.kotlin.multiplatform.library)
    alias(libs.plugins.android.lint)
    alias(libs.plugins.ksp)
    alias(libs.plugins.room)
}

kotlin {
    android {
        namespace = "com.example.app.shared"
        compileSdk = libs.versions.compileSdk.get().toInt()
        minSdk = libs.versions.minSdk.get().toInt()
        withHostTest {}
        withDeviceTest {
            instrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
        }
    }
    jvm()

    compilerOptions {
        freeCompilerArgs.add("-Xexpect-actual-classes")
    }

    sourceSets {
        commonMain.dependencies {
            api(libs.coroutines.core)
            api(libs.datetime)
            implementation(libs.koin.core)
            implementation(libs.room.runtime)
            implementation(libs.sqlite.bundled)
        }
        androidMain.dependencies {
            implementation(libs.koin.android)
        }
        commonTest.dependencies {
            implementation(libs.kotlin.test)
            implementation(libs.coroutines.test)
        }
        jvmTest.dependencies {
            implementation(libs.room.testing)
        }
        getByName("androidDeviceTest").dependencies {
            implementation(libs.kotlin.test)
            implementation(libs.coroutines.test)
            implementation(libs.androidx.test.runner)
            implementation(libs.androidx.test.ext.junit)
            implementation(libs.androidx.test.core)
        }
    }
}

dependencies {
    add("kspAndroid", libs.room.compiler)
    add("kspJvm", libs.room.compiler)
}

room3 {
    schemaDirectory("$projectDir/schemas")
}
```

- Tests are off by default in this kind of module. `withHostTest` and
  `withDeviceTest` turn them on.
- Room generates code once per target, so it is added for both `kspAndroid`
  and `kspJvm`.
- The block is `room3 { }`. Older pages show `room { }`, which does not
  compile with this plugin.
- `com.android.lint` is what lets lint see this module. Without it,
  `:app:lintDebug` passes and never looks here.

## `app/build.gradle.kts`

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.compose)
    alias(libs.plugins.kotlin.serialization)
}

android {
    namespace = "com.example.app"
    compileSdk = libs.versions.compileSdk.get().toInt()

    defaultConfig {
        applicationId = "com.example.app"
        minSdk = libs.versions.minSdk.get().toInt()
        targetSdk = libs.versions.targetSdk.get().toInt()
        versionCode = 1
        versionName = "0.1.0"
        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }

    buildTypes {
        debug {
            applicationIdSuffix = ".debug"
        }
        release {
            optimization {
                enable = true
            }
        }
    }

    buildFeatures {
        compose = true
    }

    testOptions {
        unitTests.isIncludeAndroidResources = true
    }

    lint {
        checkDependencies = true
    }
}

dependencies {
    implementation(project(":shared"))
    implementation(platform(libs.compose.bom))
    implementation(libs.compose.material3)
    implementation(libs.compose.ui.tooling.preview)
    implementation(libs.activity.compose)
    implementation(libs.lifecycle.runtime.compose)
    implementation(libs.lifecycle.viewmodel.navigation3)
    implementation(libs.lifecycle.viewmodel.savedstate)
    implementation(libs.navigation3.runtime)
    implementation(libs.navigation3.ui)
    implementation(libs.serialization.core)
    implementation(libs.koin.android)
    implementation(libs.koin.compose.viewmodel)
    implementation(libs.work.runtime)
    debugImplementation(libs.compose.ui.tooling)
    debugImplementation(libs.compose.ui.test.manifest)

    testImplementation(platform(libs.compose.bom))
    testImplementation(libs.kotlin.test.junit)
    testImplementation(libs.coroutines.test)
    testImplementation(libs.robolectric)
    testImplementation(libs.androidx.test.ext.junit)
    testImplementation(libs.compose.ui.test.junit4)
    testImplementation(libs.lifecycle.viewmodel.testing)
    testImplementation(libs.work.testing)

    androidTestImplementation(platform(libs.compose.bom))
    androidTestImplementation(libs.kotlin.test.junit)
    androidTestImplementation(libs.androidx.test.runner)
    androidTestImplementation(libs.androidx.test.ext.junit)
    androidTestImplementation(libs.compose.ui.test.junit4)
}
```

- `checkDependencies = true` makes `:app:lintDebug` report problems in
  `:shared` too. Do not run `:shared:lint`: it also reads the code Room
  generated for the tests and fails on it.
- `kotlin-test-junit`, not `kotlin-test`. Only a multiplatform module picks
  the JUnit half by itself.
- `isIncludeAndroidResources` is needed by Robolectric.
- There is no `kotlin.android` plugin. The Android plugin brings Kotlin with
  it.

`src/debug/res/values/strings.xml` holds the debug app's `app_name`, and
`src/main` the real one.

## Task names

| Task                                         | Does                                          |
| -------------------------------------------- | --------------------------------------------- |
| `:shared:jvmTest`                            | rules, repositories and migrations, on the PC |
| `:shared:testAndroidHostTest`                | the `commonTest` tests again, as Android code |
| `:app:testDebugUnitTest`                     | ViewModels and screens, on the PC             |
| `:app:lintDebug`                             | lint for both modules                         |
| `:app:assembleDebug`, `:app:assembleRelease` | the two builds                                |
| `:shared:connectedAndroidDeviceTest`         | the real database, on a device                |
| `:app:connectedDebugAndroidTest`             | full flows, on a device                       |

Plain `./gradlew test` runs nothing in `:shared`. Name the tasks.
