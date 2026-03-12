# Building HomeManager from Source

This page covers how to build HomeManager from source.

## Prerequisites

- Java Development Kit (JDK) 21 or later: <https://adoptium.net/temurin/releases/>
- Git

## Clone the Repository

```bash
git clone https://github.com/WinSMP/HomeManager.git
cd HomeManager
```

## Build Commands

This project uses Gradle as a build system, so use the following command to build the project:

```bash
./gradlew build
```

After a successful build, the compiled JAR is located at:

```
build/libs/HomeManager.jar
```

## Development Workflow

### Running Tests

```bash
./gradlew test
```

### Watching for Changes (Optional)

For automatic rebuilding during development, consider using:

```bash
./gradlew build --continuous
```

## Troubleshooting

### JDK Version Error

Ensure you have JDK 21 installed:

```bash
java -version
```

If using a different JDK version, you can set `JAVA_HOME`:

```bash
export JAVA_HOME=/path/to/jdk-21
```

### Gradle Wrapper Issues

If the Gradle wrapper is not executable:

```bash
chmod +x ./gradlew
```

### Out of Memory

Increase JVM memory for Gradle:

```bash
./gradlew build -Dorg.gradle.jvmargs="-Xmx2G"
```
