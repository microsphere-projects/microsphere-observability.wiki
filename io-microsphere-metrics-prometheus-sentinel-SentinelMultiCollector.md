# SentinelMultiCollector

**Type:** `Class` | **Module:** `microsphere-observability-metrics-prometheus` | **Package:** `io.microsphere.metrics.prometheus.sentinel` | **Since:** `1.0.0`

> **Source:** [`microsphere-observability-metrics-prometheus/src/main/java/io/microsphere/metrics/prometheus/sentinel/SentinelMultiCollector.java`](https://github.com/microsphere-projects/microsphere-observability/blob/main/microsphere-observability-metrics-prometheus/src/main/java/io/microsphere/metrics/prometheus/sentinel/SentinelMultiCollector.java)

## Overview

Prometheus `MultiCollector` based on ALibaba Sentinel Metrics

### Declaration

```java
public class SentinelMultiCollector implements MultiCollector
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
    <artifactId>microsphere-observability-metrics-prometheus</artifactId>
    <version>${microsphere-observability.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-observability-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-observability#getting-started) guide.

### Import

```java
import io.microsphere.metrics.prometheus.sentinel.SentinelMultiCollector;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `commonLabel` |  |
| `collect` |  |
| `toLabels` |  |
| `getMetricFamilyDescriptors` |  |

## See Also

- `MultiCollector`
- `io.microsphere.metrics.micrometer.instrument.binder.sentinel.SentinelMetrics`

---

*This documentation was auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability).*
