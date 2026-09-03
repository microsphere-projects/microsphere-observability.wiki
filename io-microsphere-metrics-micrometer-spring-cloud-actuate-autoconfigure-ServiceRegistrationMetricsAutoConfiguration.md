# ServiceRegistrationMetricsAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-observability-metrics-spring-cloud` | **Package:** `io.microsphere.metrics.micrometer.spring.cloud.actuate.autoconfigure`

> **Source:** [`microsphere-observability-metrics-spring-cloud/src/main/java/io/microsphere/metrics/micrometer/spring/cloud/actuate/autoconfigure/ServiceRegistrationMetricsAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-observability/blob/main/microsphere-observability-metrics-spring-cloud/src/main/java/io/microsphere/metrics/micrometer/spring/cloud/actuate/autoconfigure/ServiceRegistrationMetricsAutoConfiguration.java)

## Overview

`ServiceRegistrationMetricsAutoConfiguration` is a class in the `io.microsphere.metrics.micrometer.spring.cloud.actuate.autoconfigure` package of the `microsphere-observability-metrics-spring-cloud` module.

### Declaration

```java
public class ServiceRegistrationMetricsAutoConfiguration
```

## Version Information

- **Introduced in:** `0.2.3-SNAPSHOT` (current)
- **Current Project Version:** `0.2.3-SNAPSHOT`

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
    <artifactId>microsphere-observability-metrics-spring-cloud</artifactId>
    <version>${microsphere-observability.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-observability-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-observability#getting-started) guide.

### Import

```java
import io.microsphere.metrics.micrometer.spring.cloud.actuate.autoconfigure.ServiceRegistrationMetricsAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `commonMeterRegistryCustomizer` |  |
| `sentinelMultiCollectorBeanPostProcessor` |  |

---

*This documentation was auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability).*
