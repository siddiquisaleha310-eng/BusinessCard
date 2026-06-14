# Project Structure

```
BusinessCard/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/businesscard/
│   │   │   │   └── MainActivity.kt          # Main entry point
│   │   │   ├── res/
│   │   │   │   ├── drawable/                 # Image resources
│   │   │   │   │   ├── catering_profile.jpeg
│   │   │   │   │   └── ic_launcher_*.xml
│   │   │   │   ├── layout/
│   │   │   │   │   └── activity_main.xml     # Main UI layout
│   │   │   │   ├── values/
│   │   │   │   │   ├── colors.xml
│   │   │   │   │   ├── strings.xml
│   │   │   │   │   └── themes.xml
│   │   │   │   ├── values-night/
│   │   │   │   │   └── themes.xml
│   │   │   │   └── xml/
│   │   │   │       ├── backup_rules.xml
│   │   │   │       └── data_extraction_rules.xml
│   │   │   ├── mipmap-*/                    # App icons (various densities)
│   │   │   └── AndroidManifest.xml
│   │   ├── test/                            # Unit tests
│   │   └── androidTest/                     # Instrumented tests
│   ├── build.gradle.kts
│   └── proguard-rules.pro
├── gradle/
│   └── libs.versions.toml                   # Dependency versions
├── build.gradle.kts
├── settings.gradle.kts
└── .kiro/
    └── steering/                            # Steering documents
```

## Key Directories

| Directory | Purpose |
|-----------|---------|
| `app/src/main/java/com/example/businesscard/` | Kotlin source code |
| `app/src/main/res/layout/` | XML UI layouts |
| `app/src/main/res/drawable/` | Image and drawable resources |
| `app/src/main/res/values/` | String, color, and theme resources |
| `app/src/main/res/mipmap-*/` | App launcher icons |
| `gradle/libs.versions.toml` | Centralized dependency version management |