# SystemUtils

**Type:** `Class` | **Module:** `microsphere-observability-metrics-micrometer` | **Package:** `io.microsphere.metrics.micrometer.instrument.binder.system.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-observability-metrics-micrometer/src/main/java/io/microsphere/metrics/micrometer/instrument/binder/system/util/SystemUtils.java`](https://github.com/microsphere-projects/microsphere-observability/blob/main/microsphere-observability-metrics-micrometer/src/main/java/io/microsphere/metrics/micrometer/instrument/binder/system/util/SystemUtils.java)

## Overview

The Utilities of System

### Declaration

```java
public abstract class SystemUtils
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
    <artifactId>microsphere-observability-metrics-micrometer</artifactId>
    <version>${microsphere-observability.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-observability-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-observability#getting-started) guide.

### Import

```java
import io.microsphere.metrics.micrometer.instrument.binder.system.util.SystemUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getCGroupDirectoryPath` | Get the CGroup Directory Path |
| `getNetworkStatsFilePath` | Get the Network Stats File Path |
| `getMetricsCollectionInterval` | Get the Metrics Collection Interval(unit : millisecond) |
| `readLines` | Read the lines of file |

### Method Details

#### `getMetricsCollectionInterval`

```java
public static long getMetricsCollectionInterval()
```

Get the Metrics Collection Interval(unit : millisecond)

## See Also

- `SystemConstants`

---

*This documentation was auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability).*
