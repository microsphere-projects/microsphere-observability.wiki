# CGroupMemoryMetrics

**Type:** `Class` | **Module:** `microsphere-observability-metrics-micrometer` | **Package:** `io.microsphere.metrics.micrometer.instrument.binder.system`

> **Source:** [`microsphere-observability-metrics-micrometer/src/main/java/io/microsphere/metrics/micrometer/instrument/binder/system/CGroupMemoryMetrics.java`](https://github.com/microsphere-projects/microsphere-observability/blob/main/microsphere-observability-metrics-micrometer/src/main/java/io/microsphere/metrics/micrometer/instrument/binder/system/CGroupMemoryMetrics.java)

## Overview

CGroup Memory Metrics binder for Micrometer.



This class collects and exposes memory metrics from Linux CGroup (Control Groups) v1 filesystem.
It reads memory usage statistics from `/sys/fs/cgroup/memory/` directory and exposes them
as Prometheus-compatible metrics.




Supported metrics include:


  - `cgroup_memory_usage_in_bytes` - Current memory usage
  - `cgroup_memory_max_usage_in_bytes` - Maximum memory usage observed
  - `cgroup_memory_memsw_usage_in_bytes` - Memory + swap usage
  - `cgroup_memory_limit_in_bytes` - Memory limit
  - `cgroup_memory_stat_cache`, `cgroup_memory_stat_rss`, etc. - Detailed memory stats

### Example Usage
<pre>`// Create with default CGroup path
CGroupMemoryMetrics metrics = new CGroupMemoryMetrics();
metrics.bindTo(meterRegistry);

// Or customize path
Path customPath = Paths.get("/custom/cgroup/path");
CGroupMemoryMetrics metrics2 = new CGroupMemoryMetrics(customPath);
`</pre>
### Example Configuration
<pre>`// application.properties
system.cgroup.dir=/sys/fs/cgroup
`</pre>

### Declaration

```java
public class CGroupMemoryMetrics extends AbstractMeterBinder
```

**Author:** Mercy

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

### Example 1

```java
// Create with default CGroup path
CGroupMemoryMetrics metrics = new CGroupMemoryMetrics();
metrics.bindTo(meterRegistry);

// Or customize path
Path customPath = Paths.get("/custom/cgroup/path");
CGroupMemoryMetrics metrics2 = new CGroupMemoryMetrics(customPath);
```

### Example 2

```java
// application.properties
system.cgroup.dir=/sys/fs/cgroup
```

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
import io.microsphere.metrics.micrometer.instrument.binder.system.CGroupMemoryMetrics;
```

## See Also

- `<a href="https://www.kernel.org/doc/Documentation/cgroup-v1/memory.txt">CGroup Memory Documentation</a>`
- `JvmMemoryMetrics`

---

*This documentation was auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability).*
