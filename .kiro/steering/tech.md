# Technical Stack

## Build System

- **Gradle** with Kotlin DSL (`.kts` files)
- Android Gradle Plugin version: 9.0.1
- Minimum SDK: 29 (Android 10)
- Target SDK: 36
- Compile SDK: 36

## Language & Runtime

- **Kotlin** as the primary language
- Java Compatibility: VERSION_11

## Core Libraries

| Library | Version | Purpose |
|---------|---------|---------|
| `androidx.core.ktx` | 1.18.0 | Kotlin extensions for AndroidX |
| `androidx.appcompat` | 1.7.1 | AppCompat support library |
| `material` | 1.14.0 | Material Design components |
| `androidx.activity` | 1.13.0 | Activity Kotlin extensions |
| `androidx.constraintlayout` | 2.2.1 | Constraint-based layout |

## Testing

| Library | Version | Purpose |
|---------|---------|---------|
| `junit` | 4.13.2 | Unit testing |
| `androidx.junit` | 1.3.0 | Instrumented tests |
| `androidx.espresso.core` | 3.7.0 | UI testing |

## Project Structure

- Package: `com.example.businesscard`
- Main Activity: `MainActivity.kt`
- Layout: `activity_main.xml`

## Common Commands

```bash
# Build the project
./gradlew build

# Run tests
./gradlew test

# Run instrumented tests
./gradlew connectedAndroidTest

# Install debug APK
./gradlew installDebug

# Clean build
./gradlew clean
```