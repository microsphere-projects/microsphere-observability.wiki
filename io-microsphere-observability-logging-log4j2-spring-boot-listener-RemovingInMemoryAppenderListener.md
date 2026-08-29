# RemovingInMemoryAppenderListener

**Type:** `Class` | **Module:** `microsphere-observability-logging-spring-boot` | **Package:** `io.microsphere.observability.logging.log4j2.spring.boot.listener` | **Since:** `1.0.0`

> **Source:** [`microsphere-observability-logging-spring-boot/src/main/java/io/microsphere/observability/logging/log4j2/spring/boot/listener/RemovingInMemoryAppenderListener.java`](https://github.com/microsphere-projects/microsphere-observability/blob/main/microsphere-observability-logging-spring-boot/src/main/java/io/microsphere/observability/logging/log4j2/spring/boot/listener/RemovingInMemoryAppenderListener.java)

## Overview

The `SpringApplication` `ApplicationListener Listener` for removing `InMemoryAppender`

### Declaration

```java
public class RemovingInMemoryAppenderListener implements ApplicationListener<ApplicationReadyEvent>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.2-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-observability-logging-spring-boot</artifactId>
    <version>${microsphere-observability.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-observability-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-observability#getting-started) guide.

### Import

```java
import io.microsphere.observability.logging.log4j2.spring.boot.listener.RemovingInMemoryAppenderListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onApplicationEvent` |  |

## See Also

- `InMemoryAppender`
- `ApplicationListener`
- `ApplicationStartedEvent`

---

*This documentation was auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability).*
