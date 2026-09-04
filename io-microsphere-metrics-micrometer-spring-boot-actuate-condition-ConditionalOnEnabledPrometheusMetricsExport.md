# ConditionalOnEnabledPrometheusMetricsExport

**Type:** `Annotation` | **Module:** `microsphere-observability-metrics-spring-boot` | **Package:** `io.microsphere.metrics.micrometer.spring.boot.actuate.condition` | **Since:** `1.0.0`

> **Source:** [`microsphere-observability-metrics-spring-boot/src/main/java/io/microsphere/metrics/micrometer/spring/boot/actuate/condition/ConditionalOnEnabledPrometheusMetricsExport.java`](https://github.com/microsphere-projects/microsphere-observability/blob/main/microsphere-observability-metrics-spring-boot/src/main/java/io/microsphere/metrics/micrometer/spring/boot/actuate/condition/ConditionalOnEnabledPrometheusMetricsExport.java)

## Overview

The `Conditional` annotation test whether the Prometheus metrics export is enabled or not.

### Declaration

```java
public @interface ConditionalOnEnabledPrometheusMetricsExport
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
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
    <artifactId>microsphere-observability-metrics-spring-boot</artifactId>
    <version>${microsphere-observability.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-observability-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-observability#getting-started) guide.

### Import

```java
import io.microsphere.metrics.micrometer.spring.boot.actuate.condition.ConditionalOnEnabledPrometheusMetricsExport;
```

## See Also

- `ConditionalOnEnabledMetricsExport`
- `PrometheusMetricsExportAutoConfiguration`
- `io.micrometer.prometheusmetrics.PrometheusMeterRegistry`

---

*This documentation was auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability).*
