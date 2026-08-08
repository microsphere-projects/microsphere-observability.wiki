# MetricFamily

**Type:** `Class` | **Module:** `microsphere-observability-metrics-prometheus` | **Package:** `io.microsphere.metrics.prometheus.sentinel` | **Since:** `1.0.0`

> **Source:** [`microsphere-observability-metrics-prometheus/src/main/java/io/microsphere/metrics/prometheus/sentinel/MetricFamily.java`](https://github.com/microsphere-projects/microsphere-observability/blob/main/microsphere-observability-metrics-prometheus/src/main/java/io/microsphere/metrics/prometheus/sentinel/MetricFamily.java)

## Overview

The model of Metric Family

### Declaration

```java
public class MetricFamily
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
import io.microsphere.metrics.prometheus.sentinel.MetricFamily;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getName` |  |
| `getUnit` |  |
| `getType` |  |
| `getHelp` |  |
| `getLabelNames` |  |
| `builder` |  |
| `name` |  |
| `unit` |  |
| `type` |  |
| `help` |  |
| `labelNames` |  |
| `build` |  |

## See Also

- `io.prometheus.metrics.model.snapshots.MetricFamilyDescriptor`
- `io.prometheus.client.Collector.MetricFamilySamples`

---

*This documentation was auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability).*
