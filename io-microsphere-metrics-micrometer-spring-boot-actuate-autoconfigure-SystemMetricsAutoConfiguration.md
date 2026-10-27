# SystemMetricsAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-observability-metrics-spring-boot` | **Package:** `io.microsphere.metrics.micrometer.spring.boot.actuate.autoconfigure`

> **Source:** [`microsphere-observability-metrics-spring-boot/src/main/java/io/microsphere/metrics/micrometer/spring/boot/actuate/autoconfigure/SystemMetricsAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-observability/blob/main/microsphere-observability-metrics-spring-boot/src/main/java/io/microsphere/metrics/micrometer/spring/boot/actuate/autoconfigure/SystemMetricsAutoConfiguration.java)

## Overview

`SystemMetricsAutoConfiguration` is a class in the `io.microsphere.metrics.micrometer.spring.boot.actuate.autoconfigure` package of the `microsphere-observability-metrics-spring-boot` module.

### Declaration

```java
public class SystemMetricsAutoConfiguration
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

#### `networkStatisticsMetrics`

```java
String prefix = SystemMetricsAutoConfiguration.SYSTEM_METRICS_PROPERTY_NAME_PREFIX;
// Result: "microsphere.metrics.micrometer.system."
```

```java
// application.properties or application.yml
microsphere.metrics.micrometer.system.enabled=false
```

```java
system_network_receive_bytes       : Total bytes received by all network interfaces
system_network_transmit_bytes      : Total bytes transmitted by all network interfaces
system_network_receive_packets     : Total packets received
system_network_transmit_packets    : Total packets transmitted
```

```java
// Use default /proc/net/dev
system.network.stats.file=/proc/net/dev

// Or customize path
system.network.stats.file=/var/metrics/net/dev
```

#### `systemMemoryMetrics`

```java
system_memory_heap_used          : Current heap memory used
system_memory_heap_committed     : Heap memory committed
system_memory_heap_max           : Maximum heap memory
system_memory_non_heap_used      : Current non-heap memory used
```

```java
// No special configuration needed - uses OperatingSystemMXBean automatically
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
import io.microsphere.metrics.micrometer.spring.boot.actuate.autoconfigure.SystemMetricsAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `networkStatisticsMetrics` | The Property Name Prefix of System Metrics: "microsphere.metrics.micrometer.system." |
| `systemMemoryMetrics` | Creates a `SystemMemoryMetrics` bean for collecting JVM memory statistics. |

### Method Details

#### `networkStatisticsMetrics`

```java
public NetworkStatisticsMetrics networkStatisticsMetrics(
            @Value(NETWORK_STATS_FILE_LOCATION_PLACEHOLDER)
```

The Property Name Prefix of System Metrics: "microsphere.metrics.micrometer.system."



All system-related configuration properties use this prefix.

### Example Usage
<pre>`String prefix = SystemMetricsAutoConfiguration.SYSTEM_METRICS_PROPERTY_NAME_PREFIX;
// Result: "microsphere.metrics.micrometer.system."
`</pre>
/
public static final String SYSTEM_METRICS_PROPERTY_NAME_PREFIX = PREFIX + "system" + DOT;

/**
The Property Name of enabling System metrics: "microsphere.metrics.micrometer.system.enabled"



Set to `false` to disable automatic system metrics registration. Defaults to `true`.

### Example Configuration
<pre>`// application.properties or application.yml
microsphere.metrics.micrometer.system.enabled=false
`</pre>
/

#### `systemMemoryMetrics`

```java
public SystemMemoryMetrics systemMemoryMetrics()
```

Creates a `SystemMemoryMetrics` bean for collecting JVM memory statistics.



This bean is conditionally created only if the OperatingSystemMXBean is available on the platform.
It exposes metrics for heap and non-heap memory usage.

### Example Metrics Registered
<pre>`system_memory_heap_used          : Current heap memory used
system_memory_heap_committed     : Heap memory committed
system_memory_heap_max           : Maximum heap memory
system_memory_non_heap_used      : Current non-heap memory used
`</pre>
### Example Configuration
<pre>`// No special configuration needed - uses OperatingSystemMXBean automatically
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability).*
