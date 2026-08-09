# MicrometerUtils

**Type:** `Class` | **Module:** `microsphere-observability-metrics-micrometer` | **Package:** `io.microsphere.metrics.micrometer.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-observability-metrics-micrometer/src/main/java/io/microsphere/metrics/micrometer/util/MicrometerUtils.java`](https://github.com/microsphere-projects/microsphere-observability/blob/main/microsphere-observability-metrics-micrometer/src/main/java/io/microsphere/metrics/micrometer/util/MicrometerUtils.java)

## Overview

The utilities class for Micrometer

### Declaration

```java
public abstract class MicrometerUtils extends BaseUtils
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
import io.microsphere.metrics.micrometer.util.MicrometerUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `async` | The property name of scheduled executor core size: "microsphere.metrics.micrometer.scheduled-executor.core-size" |
| `getScheduledExecutor` | Get the instance of `ScheduledExecutorService` |

### Method Details

#### `async`

```java
public static void async(Runnable task)
```

The property name of scheduled executor core size: "microsphere.metrics.micrometer.scheduled-executor.core-size"
/
public static final String MICROETER_SCHEDULED_EXECUTOR_SIZE_PROPERTY_NAME = "microsphere.metrics.micrometer.scheduled-executor.core-size";

/**
The default property value of scheduled executor core size: "1"
/
public static final String DEFAULT_SCHEDULED_EXECUTOR_SIZE_PROPERTY_VALUE = "1";

/**
The default scheduled executor core size of Micrometer : 1
/
public static final int DEFAULT_SCHEDULED_EXECUTOR_SIZE = parseInt(DEFAULT_SCHEDULED_EXECUTOR_SIZE_PROPERTY_VALUE);

/**
The scheduled executor core size of Micrometer
/

#### `getScheduledExecutor`

```java
public static ScheduledExecutorService getScheduledExecutor()
```

Get the instance of `ScheduledExecutorService`

---

*This documentation was auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability).*
