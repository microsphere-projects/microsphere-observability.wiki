# Microsphere Observability - API Documentation

Welcome to the **Microsphere Observability** wiki! This documentation is auto-generated from the project source code and provides detailed information about each Java component.

## Project Information

- **Current Version:** `0.2.2-SNAPSHOT`
- **Java Compatibility:** Java 17, Java 21, Java 25
- **License:** Apache License 2.0
- **Repository:** [microsphere-projects/microsphere-observability](https://github.com/microsphere-projects/microsphere-observability)

## Modules

### microsphere-observability-logging

**`io.microsphere.observability.logging.log4j2`**

- 📦 [DynamicLayout](io-microsphere-observability-logging-log4j2-DynamicLayout) - Class - Since 1.0.0

### microsphere-observability-logging-spring-boot

**`io.microsphere.observability.logging.log4j2.spring.boot`**

- 📦 [Log4j2KafkaAppenderProperties](io-microsphere-observability-logging-log4j2-spring-boot-Log4j2KafkaAppenderProperties) - Class - Since 1.0.0

**`io.microsphere.observability.logging.log4j2.spring.boot.autoconfigure`**

- 📦 [Log4j2AutoConfiguration](io-microsphere-observability-logging-log4j2-spring-boot-autoconfigure-Log4j2AutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.observability.logging.log4j2.spring.boot.condition`**

- 🏷️ [ConditionalOnLog4j2Available](io-microsphere-observability-logging-log4j2-spring-boot-condition-ConditionalOnLog4j2Available) - Annotation - Since 1.0.0

**`io.microsphere.observability.logging.log4j2.spring.boot.listener`**

- 📦 [AddingInMemoryAppenderListener](io-microsphere-observability-logging-log4j2-spring-boot-listener-AddingInMemoryAppenderListener) - Class - Since 1.0.0
- 📦 [RemovingInMemoryAppenderListener](io-microsphere-observability-logging-log4j2-spring-boot-listener-RemovingInMemoryAppenderListener) - Class - Since 1.0.0

**`io.microsphere.observability.logging.spring.boot.autoconfigure`**

- 📦 [ApplicationLoggingAutoConfiguration](io-microsphere-observability-logging-spring-boot-autoconfigure-ApplicationLoggingAutoConfiguration) - Class - Since 1.0.0
- 📦 [WebMvcLoggingAutoConfiguration](io-microsphere-observability-logging-spring-boot-autoconfigure-WebMvcLoggingAutoConfiguration) - Class - Since 1.0.0
- 📦 [WebServerLoggingAutoConfiguration](io-microsphere-observability-logging-spring-boot-autoconfigure-WebServerLoggingAutoConfiguration) - Class - Since 1.0.0

### microsphere-observability-metrics-alibaba-sentinel

**`io.microsphere.metrics.sentinel.constants`**

- 🔌 [SentinelMetricsConstants](io-microsphere-metrics-sentinel-constants-SentinelMetricsConstants) - Interface - Since 1.0.0

**`io.microsphere.metrics.sentinel.util`**

- 📦 [SentinelMetricUtitls](io-microsphere-metrics-sentinel-util-SentinelMetricUtitls) - Class - Since 1.0.0

### microsphere-observability-metrics-commons

**`io.microsphere.metrics.commons`**

- 📦 [MetricFamily](io-microsphere-metrics-commons-MetricFamily) - Class - Since 1.0.0
- 🔢 [MetricType](io-microsphere-metrics-commons-MetricType) - Enum - Since 1.0.0

### microsphere-observability-metrics-micrometer

**`io.microsphere.metrics.micrometer.instrument.binder`**

- 📦 [AbstractMeterBinder](io-microsphere-metrics-micrometer-instrument-binder-AbstractMeterBinder) - Class

**`io.microsphere.metrics.micrometer.instrument.binder.jdbc.p6spy`**

- 📦 [MicrometerJdbcEventListener](io-microsphere-metrics-micrometer-instrument-binder-jdbc-p6spy-MicrometerJdbcEventListener) - Class - Since 1.0.0

**`io.microsphere.metrics.micrometer.instrument.binder.jmx`**

- 🔌 [MBeanAttributeMeterBinder](io-microsphere-metrics-micrometer-instrument-binder-jmx-MBeanAttributeMeterBinder) - Interface - Since 1.0.0
- 📦 [MBeanMetrics](io-microsphere-metrics-micrometer-instrument-binder-jmx-MBeanMetrics) - Class - Since 1.0.0

**`io.microsphere.metrics.micrometer.instrument.binder.sentinel`**

- 📦 [SentinelMetrics](io-microsphere-metrics-micrometer-instrument-binder-sentinel-SentinelMetrics) - Class - Since 1.0.0

**`io.microsphere.metrics.micrometer.instrument.binder.system`**

- 📦 [CGroupMemoryMetrics](io-microsphere-metrics-micrometer-instrument-binder-system-CGroupMemoryMetrics) - Class
- 📦 [NetworkStatisticsMetrics](io-microsphere-metrics-micrometer-instrument-binder-system-NetworkStatisticsMetrics) - Class
- 📦 [SystemMemoryMetrics](io-microsphere-metrics-micrometer-instrument-binder-system-SystemMemoryMetrics) - Class - Since 1.0.0

**`io.microsphere.metrics.micrometer.instrument.binder.system.constants`**

- 🔌 [SystemConstants](io-microsphere-metrics-micrometer-instrument-binder-system-constants-SystemConstants) - Interface - Since 1.0.0

**`io.microsphere.metrics.micrometer.instrument.binder.system.util`**

- 📦 [SystemUtils](io-microsphere-metrics-micrometer-instrument-binder-system-util-SystemUtils) - Class - Since 1.0.0

**`io.microsphere.metrics.micrometer.util`**

- 📦 [MicrometerUtils](io-microsphere-metrics-micrometer-util-MicrometerUtils) - Class - Since 1.0.0

### microsphere-observability-metrics-prometheus

**`io.microsphere.metrics.prometheus.sentinel`**

- 📦 [SentinelMultiCollector](io-microsphere-metrics-prometheus-sentinel-SentinelMultiCollector) - Class - Since 1.0.0

**`io.microsphere.metrics.prometheus.sentinel.client`**

- 📦 [SentinelCollector](io-microsphere-metrics-prometheus-sentinel-client-SentinelCollector) - Class - Since 1.0.0

### microsphere-observability-metrics-spring-boot

**`io.microsphere.metrics.micrometer.spring.boot.actuate.autoconfigure`**

- 📦 [CGGroupMetricsAutoConfiguration](io-microsphere-metrics-micrometer-spring-boot-actuate-autoconfigure-CGGroupMetricsAutoConfiguration) - Class
- 📦 [JvmMetricsAutoConfiguration](io-microsphere-metrics-micrometer-spring-boot-actuate-autoconfigure-JvmMetricsAutoConfiguration) - Class
- 📦 [KafkaMetricsAutoConfiguration](io-microsphere-metrics-micrometer-spring-boot-actuate-autoconfigure-KafkaMetricsAutoConfiguration) - Class
- 📦 [SentinelMetricsAutoConfiguration](io-microsphere-metrics-micrometer-spring-boot-actuate-autoconfigure-SentinelMetricsAutoConfiguration) - Class
- 📦 [SystemMetricsAutoConfiguration](io-microsphere-metrics-micrometer-spring-boot-actuate-autoconfigure-SystemMetricsAutoConfiguration) - Class

**`io.microsphere.metrics.micrometer.spring.boot.actuate.condition`**

- 🏷️ [ConditionalOnCGroupAvailable](io-microsphere-metrics-micrometer-spring-boot-actuate-condition-ConditionalOnCGroupAvailable) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnEnabledPrometheusMetricsExport](io-microsphere-metrics-micrometer-spring-boot-actuate-condition-ConditionalOnEnabledPrometheusMetricsExport) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnEnabledPrometheusPushGateway](io-microsphere-metrics-micrometer-spring-boot-actuate-condition-ConditionalOnEnabledPrometheusPushGateway) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnMicrometerAvailable](io-microsphere-metrics-micrometer-spring-boot-actuate-condition-ConditionalOnMicrometerAvailable) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnMicrometerEnabled](io-microsphere-metrics-micrometer-spring-boot-actuate-condition-ConditionalOnMicrometerEnabled) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnPlatformMXBeanAvailable](io-microsphere-metrics-micrometer-spring-boot-actuate-condition-ConditionalOnPlatformMXBeanAvailable) - Annotation - Since 1.0.0
- 📦 [PlatformMXBeanCondition](io-microsphere-metrics-micrometer-spring-boot-actuate-condition-PlatformMXBeanCondition) - Class - Since 1.0.0

### microsphere-observability-metrics-spring-cloud

**`io.microsphere.metrics.micrometer.spring.cloud.actuate.autoconfigure`**

- 📦 [ServiceRegistrationMetricsAutoConfiguration](io-microsphere-metrics-micrometer-spring-cloud-actuate-autoconfigure-ServiceRegistrationMetricsAutoConfiguration) - Class

## Quick Links

- [Getting Started](https://github.com/microsphere-projects/microsphere-observability#getting-started)
- [Building from Source](https://github.com/microsphere-projects/microsphere-observability#building-from-source)
- [Contributing](https://github.com/microsphere-projects/microsphere-observability#contributing)
- [JavaDoc](https://javadoc.io/doc/io.github.microsphere-projects)

---

*This wiki is auto-generated from the source code of [microsphere-observability](https://github.com/microsphere-projects/microsphere-observability). To update, trigger the `wiki-publish` workflow.*
