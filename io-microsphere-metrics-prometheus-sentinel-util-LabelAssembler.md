# LabelAssembler

**Type:** `Class` | **Module:** `microsphere-observability-metrics-prometheus` | **Package:** `io.microsphere.metrics.prometheus.sentinel.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-observability-metrics-prometheus/src/main/java/io/microsphere/metrics/prometheus/sentinel/util/LabelAssembler.java`](https://github.com/microsphere-projects/microsphere-observability/blob/main/microsphere-observability-metrics-prometheus/src/main/java/io/microsphere/metrics/prometheus/sentinel/util/LabelAssembler.java)

## Overview

The Assembler of the Prometheus Metrics Labels

### Declaration

```java
public class LabelAssembler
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
import io.microsphere.metrics.prometheus.sentinel.util.LabelAssembler;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `commonLabel` | Configure the common label |

## See Also

- `MetricFamilyDescriptor`
- `Sample`

---

*This documentation was auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability).*
