# Aplicaciones_moviles

Android mobile-development project organized as a standard Gradle application.

This repository is part of my software-development portfolio and demonstrates experience working with Android project structure, Gradle/Kotlin build configuration and mobile application development.

## Repository structure

```text
Aplicaciones_moviles/
├── app/                  # Android application module
├── gradle/               # Gradle wrapper/configuration
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
└── gradlew.bat
```

## Technologies

- Android
- Kotlin / Kotlin-based Android tooling
- Gradle Kotlin DSL
- Android Studio
- Git

## What this repository demonstrates

- organization of an Android application project;
- management of a Gradle-based mobile project;
- use of Android application modules;
- mobile-development workflow with Android Studio;
- source-control management for an Android project.

## Build

On Linux/macOS:

```bash
./gradlew build
```

On Windows:

```powershell
gradlew.bat build
```

The application can also be opened directly with Android Studio.

## Repository hygiene

IDE caches and local Kotlin/Android build metadata are development artifacts and should not be versioned. The portfolio update script included with this repository removes tracked `.idea/` and `.kotlin/` metadata while leaving the application source code untouched.
