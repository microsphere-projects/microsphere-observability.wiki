# JvmMetricsAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-observability-metrics-spring-boot` | **Package:** `io.microsphere.metrics.micrometer.spring.boot.actuate.autoconfigure`

> **Source:** [`microsphere-observability-metrics-spring-boot/src/main/java/io/microsphere/metrics/micrometer/spring/boot/actuate/autoconfigure/JvmMetricsAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-observability/blob/main/microsphere-observability-metrics-spring-boot/src/main/java/io/microsphere/metrics/micrometer/spring/boot/actuate/autoconfigure/JvmMetricsAutoConfiguration.java)

## Overview

`JvmMetricsAutoConfiguration` is a class in the `io.microsphere.metrics.micrometer.spring.boot.actuate.autoconfigure` package of the `microsphere-observability-metrics-spring-boot` module.

### Declaration

```java
public class JvmMetricsAutoConfiguration
```

## Version Information

- **Introduced in:** `0.2.4-SNAPSHOT` (current)
- **Current Project Version:** `0.2.4-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `registerExecutorServiceMetrics`

```java
String prefix = JvmMetricsAutoConfiguration.JVM_METRICS_PROPERTY_NAME_PREFIX;
// Result: "microsphere.metrics.micrometer.jvm."
```

```java
String executorPrefix = JvmMetricsAutoConfiguration.EXECUTOR_SERVICE_METRICS_PROPERTY_NAME_PREFIX;
// Result: "microsphere.metrics.micrometer.jvm.executor-service."
```

```java
// application.properties or application.yml
microsphere.metrics.micrometer.jvm.enabled=false
```

```java
// application.properties
microsphere.metrics.micrometer.jvm.executor-service.prefix=tomcat-executors
```

```java
// application.properties
microsphere.metrics.micrometer.jvm.executor-service.tags=service=user-service,environment=production
```

```java
// When Spring Boot application starts, automatically registers metrics like:
// - tomcat-api-executor_threads_active
// - myScheduledExecutor_pool_size
// - ForkJoinPool-commonPool_active_count
```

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
import io.microsphere.metrics.micrometer.spring.boot.actuate.autoconfigure.JvmMetricsAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `registerExecutorServiceMetrics` | The Property Name prefix of JVM metrics collection: "microsphere.metrics.micrometer.jvm." |

### Method Details

#### `registerExecutorServiceMetrics`

```java
public void registerExecutorServiceMetrics(ApplicationStartedEvent event)
```

The Property Name prefix of JVM metrics collection: "microsphere.metrics.micrometer.jvm."



All JVM-related configuration properties start with this prefix.

### Example Usage
<pre>`String prefix = JvmMetricsAutoConfiguration.JVM_METRICS_PROPERTY_NAME_PREFIX;
// Result: "microsphere.metrics.micrometer.jvm."
`</pre>
/
public static final String JVM_METRICS_PROPERTY_NAME_PREFIX = PREFIX + "jvm" + DOT;

/**
The Property Name prefix of `ExecutorService` Metrics: "microsphere.metrics.micrometer.jvm.executor-service."



Used to configure all ExecutorService metric properties including prefix and tags.

### Example Usage
<pre>`String executorPrefix = JvmMetricsAutoConfiguration.EXECUTOR_SERVICE_METRICS_PROPERTY_NAME_PREFIX;
// Result: "microsphere.metrics.micrometer.jvm.executor-service."
`</pre>
/
public static final String EXECUTOR_SERVICE_METRICS_PROPERTY_NAME_PREFIX = JVM_METRICS_PROPERTY_NAME_PREFIX + "executor-service" + DOT;

/**
The Property Name of enabling JVM metrics: "microsphere.metrics.micrometer.jvm.enabled"



Set to `false` to disable automatic JVM metrics registration. Defaults to `true`.

### Example Configuration
<pre>`// application.properties or application.yml
microsphere.metrics.micrometer.jvm.enabled=false
`</pre>
/

---

*This documentation was auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability).*
