# PayPayDemo — Kotlin Multiplatform currency converter

Technical assignment for the Multiplatform Developer role at PayPay.

## What it is

A currency converter with a shared Kotlin Multiplatform module and native UIs on both platforms:

- `shared/` — Kotlin Multiplatform module (business logic, networking)
- `androidApp/` — Jetpack Compose UI
- `iosApp/` — SwiftUI app consuming the shared module

## Stack

- Kotlin 1.9.0 · Kotlin Multiplatform · KMP Native Coroutines · kmm-viewmodel-core
- Jetpack Compose (Android) · SwiftUI (iOS)
- Ktor Client 2.3.2 (content negotiation, kotlinx.serialization JSON, logging)
- Koin 3.4.2 for dependency injection
- Realm Kotlin 1.10.0
- kotlinx.serialization 1.5.1 · Coroutines 1.7.3
- Gradle 8.1.0 with version catalog · KSP
- minSdk 26 · compileSdk/targetSdk 33

## Run it

Android:
```bash
./gradlew :androidApp:assembleDebug
iOS:
Open iosApp/iosApp.xcodeproj in Xcode and run.
