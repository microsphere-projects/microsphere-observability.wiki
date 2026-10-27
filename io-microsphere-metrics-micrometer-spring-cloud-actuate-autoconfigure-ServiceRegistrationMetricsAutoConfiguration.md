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

#### `commonMeterRegistryCustomizer`

```java
String tagKey = ServiceRegistrationMetricsAutoConfiguration.INSTANCE_TAG_KEY;
// Result: "instance"

// Metrics will include:
// http_requests_total{instance="localhost:8080", ...}
```

```java
// When Spring Cloud service registration is available:
// Registration.getHost() -> "192.168.1.100"
// server.port -> 8080
// instance = "192.168.1.100:8080"

// When not available:
// instance remains null
```

```java
MeterRegistryCustomizer customizer = commonMeterRegistryCustomizer();
customizer.customize(registry);

// Result: All meters will have tag: instance=localhost:8080
Gauge gauge = Gauge.builder("memory.used")
    .register(registry);
// Effectively registered as: memory_used{instance="localhost:8080"}
```

#### `sentinelMultiCollectorBeanPostProcessor`

```java
SentinelMultiCollector collector = new SentinelMultiCollector(60000);
// Before post-processing:
// - No instance label

// After post-processing via processBeforeInitialization():
// - Collector has commonLabel("instance", "192.168.1.100:8080")

// Collected metrics will include:
// sentinel_rt{instance="192.168.1.100:8080", resource="login"} 45.2
```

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
| `commonMeterRegistryCustomizer` | The constant key for instance tag used in metric common tags. |
| `sentinelMultiCollectorBeanPostProcessor` | Internal configuration class for Prometheus-specific setup. |

### Method Details

#### `commonMeterRegistryCustomizer`

```java
public MeterRegistryCustomizer commonMeterRegistryCustomizer()
```

The constant key for instance tag used in metric common tags.



This tag value is the host:port combination of the service instance.
All metrics will include this tag for proper identification in distributed systems.

### Example Usage
<pre>`String tagKey = ServiceRegistrationMetricsAutoConfiguration.INSTANCE_TAG_KEY;
// Result: "instance"

// Metrics will include:
// http_requests_total{instance="localhost:8080", ...`
}</pre>
/
public static final String INSTANCE_TAG_KEY = "instance";

private static String instance;

/**
Constructs a new `ServiceRegistrationMetricsAutoConfiguration` instance.



This constructor retrieves the service registration information from Spring Cloud
and extracts the host:port combination to use as a common tag for all metrics.

### Example Behavior
<pre>`// When Spring Cloud service registration is available:
// Registration.getHost() -> "192.168.1.100"
// server.port -> 8080
// instance = "192.168.1.100:8080"

// When not available:
// instance remains null
`</pre>

#### `sentinelMultiCollectorBeanPostProcessor`

```java
public BeanPostProcessor sentinelMultiCollectorBeanPostProcessor()
```

Internal configuration class for Prometheus-specific setup.



Activated only when Prometheus metrics export is enabled. Adds Sentinel collector
bean post-processing to inject instance labels.

/

---

*This documentation was auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability).*
