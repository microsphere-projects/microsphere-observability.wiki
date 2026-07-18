# CGroupUtils

**Type:** `Class` | **Module:** `microsphere-observability-micrometer` | **Package:** `io.microsphere.metrics.micrometer.instrument.binder.system.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-observability-micrometer/src/main/java/io/microsphere/metrics/micrometer/instrument/binder/system/util/CGroupUtils.java`](https://github.com/microsphere-projects/microsphere-observability/blob/main/microsphere-observability-micrometer/src/main/java/io/microsphere/metrics/micrometer/instrument/binder/system/util/CGroupUtils.java)

## Overview

The Utilities of CGroup

### Declaration

```java
public abstract class CGroupUtils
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
    <artifactId>microsphere-observability-micrometer</artifactId>
    <version>${microsphere-observability.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-observability-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-observability#getting-started) guide.

### Import

```java
import io.microsphere.metrics.micrometer.instrument.binder.system.util.CGroupUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getCGroupDirectoryPath` | Get the CGroup Directory Path |

## See Also

- `CGroupConstants`

---

*This documentation was auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability).*
