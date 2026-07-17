# MicrometerAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-observability-micrometer-spring-boot` | **Package:** `io.microsphere.metrics.micrometer.spring.boot.actuate.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-observability-micrometer-spring-boot/src/main/java/io/microsphere/metrics/micrometer/spring/boot/actuate/autoconfigure/MicrometerAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-observability/blob/main/microsphere-observability-micrometer-spring-boot/src/main/java/io/microsphere/metrics/micrometer/spring/boot/actuate/autoconfigure/MicrometerAutoConfiguration.java)

## Overview

Micrometer(Metrics) Auto-Configuration for Actuator

### Declaration

```java
public class MicrometerAutoConfiguration
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.0-SNAPSHOT`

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
    <artifactId>microsphere-observability-micrometer-spring-boot</artifactId>
    <version>${microsphere-observability.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-observability-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-observability#getting-started) guide.

### Import

```java
import io.microsphere.metrics.micrometer.spring.boot.actuate.autoconfigure.MicrometerAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `networkStatisticsMetrics` |  |
| `systemMemoryMetrics` |  |
| `cGroupMemoryMetrics` |  |
| `jvmCompilationMetrics` |  |
| `jvmInfoMetrics` |  |
| `registerExecutorServiceMetrics` |  |
| `sentinelCollector` |  |
| `sentinelMetrics` |  |
| `applicationReadyEventApplicationListener` |  |

## See Also

- `MeterRegistry`

---

*This documentation was auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability).*
