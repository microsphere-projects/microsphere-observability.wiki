# SentinelMetricUtitls

**Type:** `Class` | **Module:** `microsphere-observability-metrics-alibaba-sentinel` | **Package:** `io.microsphere.metrics.sentinel.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-observability-metrics-alibaba-sentinel/src/main/java/io/microsphere/metrics/sentinel/util/SentinelMetricUtitls.java`](https://github.com/microsphere-projects/microsphere-observability/blob/main/microsphere-observability-metrics-alibaba-sentinel/src/main/java/io/microsphere/metrics/sentinel/util/SentinelMetricUtitls.java)

## Overview

The utilities class of Sentinel Metrics

### Declaration

```java
public abstract class SentinelMetricUtitls implements Utils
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
    <artifactId>microsphere-observability-metrics-alibaba-sentinel</artifactId>
    <version>${microsphere-observability.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-observability-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-observability#getting-started) guide.

### Import

```java
import io.microsphere.metrics.sentinel.util.SentinelMetricUtitls;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getMetricFamily` | The required labels of the Metrics Family |
| `buildMetricName` | Build the metric name of the given `MetricFamily` |
| `buildMetricName` | Build the metric name of the given name and unit |
| `getRequiredLabelValue` | Get the `Map` of `MetricNode` by time interval |
| `getMetricValue` | Get the metric value of the given `MetricNode` by index |

### Method Details

#### `getMetricFamily`

```java
public static MetricFamily getMetricFamily(int index)
```

The required labels of the Metrics Family
/
public static final Set REQUIRED_LABEL_NAMES = REQUIRED_LABEL_NAME_TO_VALUE_FUNCTION_MAP.keySet();

/**
The `MetricFamily` list of Alibaba Sentinel Metrics
/
public static final List METRIC_FAMILIES = ofList(
builder().name(RT_METRIC_NAME).unit("millseconds").type(GAUGE).help("The Response Time (RT) of the Sentinel Resource").labelNames(REQUIRED_LABEL_NAMES).build(),
builder().name(CONCURRENCY_METRIC_NAME).type(GAUGE).help("The Concurrency of the Sentinel Resource").labelNames(REQUIRED_LABEL_NAMES).build(),
builder().name(SUCCESS_QPS_METRIC_NAME).type(GAUGE).help("The Success QPS of the Sentinel Resource").labelNames(REQUIRED_LABEL_NAMES).build(),
builder().name(PASS_QPS_METRIC_NAME).type(GAUGE).help("The Pass QPS of the Sentinel Resource").labelNames(REQUIRED_LABEL_NAMES).build(),
builder().name(OCCUPIED_PASS_QPS_METRIC_NAME).type(GAUGE).help("The Occupied Pass QPS of the Sentinel Resource").labelNames(REQUIRED_LABEL_NAMES).build(),
builder().name(BLOCK_QPS_METRIC_NAME).type(GAUGE).help("The Block QPS of the Sentinel Resource").labelNames(REQUIRED_LABEL_NAMES).build(),
builder().name(EXCEPTION_QPS_METRIC_NAME).type(GAUGE).help("The Block QPS of the Sentinel Resource").labelNames(REQUIRED_LABEL_NAMES).build()
);

/**
The `Function` list of `MetricNode` to `Number`
/
public static final List> METRIC_NODE_TO_VALUE_FUNCTIONS = ofList(
MetricNode::getRt,
MetricNode::getConcurrency,
MetricNode::getSuccessQps,
MetricNode::getPassQps,
MetricNode::getOccupiedPassQps,
MetricNode::getBlockQps,
MetricNode::getExceptionQps
);

/**
The size of `#REQUIRED_LABEL_NAMES`
/
public static final int REQUIRED_LABEL_NAMES_SIZE = REQUIRED_LABEL_NAMES.size();

/**
The size of `#METRIC_FAMILIES`
/
public static final int METRIC_FAMILIES_SIZE = METRIC_FAMILIES.size();

/**
Get the `MetricFamily` by index

#### `buildMetricName`

```java
public static String buildMetricName(MetricFamily metricFamily)
```

Build the metric name of the given `MetricFamily`

#### `getRequiredLabelValue`

```java
public static String getRequiredLabelValue(String labelName, String context, MetricNode metricNode)
```

Get the `Map` of `MetricNode` by time interval

#### `getMetricValue`

```java
public static double getMetricValue(MetricNode metricNode, int index)
```

Get the metric value of the given `MetricNode` by index

## See Also

- `SentinelMetricsRepository`

---

*This documentation was auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability).*
