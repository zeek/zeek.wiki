# Overview

The Telemetry API enables Zeek to collect and export performance data. Telemetry is generally used as an umbrella term for Traces, Metrics, and System Logs (cf., the [OpenTelemetry Project](https://opentelemetry.io/)). Currently, the Telemetry API in Zeek only covers Metrics: lightweight measurements (observations) of run-time events such as open connections or request duration.

# Metrics

Zeek implements three kinds of metrics:

- Gauges: quantities that flow up and down over time. For example, the number of active connections or RAM usage.
- Counters: quantities that only increase over time. For example, the total number of observed TCP handshakes.
- Histograms: samples of run-time observations sorted into configurable buckets. For example, the time needed to reassemble transferred files.

These definitions closely follow the Metric types in [Prometheus](https://prometheus.io/docs/concepts/metric_types/), an open-source monitoring and alerting system. Zeek can natively export its Metrics to Prometheus (via Broker/CAF), which *scrapes* monitored system regularly to retrieve a current snapshot of all metrics. After collecting Metrics, users can visualize changes in the system over time. Either directly in Prometheus using the [PromQL language](https://prometheus.io/docs/prometheus/latest/querying/basics/) or by creating dashboards in [Grafana](https://grafana.com/), an open-source system for observability dashboards.

## Exporting Data to Prometheus

To allow Prometheus to scrape metrics from a Zeek process, set the environment variable `BROKER_METRICS_PORT` before running Zeek to an available port. This causes Broker to spin up a background thread that waits for incoming HTTP requests.

For example, this would cause Zeek to try exporting its Metrics on port 4242 (run before starting Zeek):

```sh
export BROKER_METRICS_PORT=4242
```

For troubleshooting whether Zeek did start the background thread correctly, run `curl`:

```sh
curl http://localhost:4242/metrics
```

Zeek should respond with text output using the Prometheus-native format that should look like this:

```txt
... snip ...
# HELP process_cpu_seconds_total Total user and system CPU time spent.
# TYPE process_cpu_seconds_total gauge
process_cpu_seconds_total 5.010000 1612538124000
# HELP process_resident_memory_bytes Resident memory size.
# TYPE process_resident_memory_bytes gauge
process_resident_memory_bytes 93908992 1612538124000
# HELP process_virtual_memory_bytes Virtual memory size.
# TYPE process_virtual_memory_bytes gauge
process_virtual_memory_bytes 771108864 1612538124000
... snip ...
```

For having Prometheus scrape Zeek Metrics periodically, adding a target for Zeek to your local `prometheus.yml` is an easy way to get started (also see the [Prometheus Getting Started Guide](https://prometheus.io/docs/introduction/first_steps/#configuring-prometheus). For example, this configuration would collect Zeek metrics once every five seconds and expect Zeek to expose its Metrics on port 4242:

```yml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: zeek
    static_configs:
      - targets: ['localhost:4242']
```

Shorter intervals increase accuracy at the expense of storage and some (small) run-time overhead. For debugging performance issues, intervals as low as 1s may help pinpoint root causes faster. However, recording Metrics of a live system generally uses higher intervals (may be well above 10s, depending on the system) to get a reasonable tradeoff between observability and storage requirements.

## Instrumenting Code

The Telemetry Manager in Zeek provides access to all Metrics in the system. Once created, a Metric exists until the Zeek process terminates.

Since the manager owns the individual Metric objects, users retrieve *handles* that are cheap to copy since they simply store a pointer internally. Metrics may use any number of *label dimensions*. For example, a metric for HTTP requests may use a label dimension for the *method* (i.e., "GET" or "PUT"). This allows consumers of the recorded data to filter later based on the labels.

Metrics with the same name must share the same set of label dimensions. Zeek groups all Metrics that share a name (and thus label dimensions) into a Metric *family*. Hence, getting a Metric handle usually follows these steps:

1. Get access to the Telemetry manager.
2. Get a handle to a Metrics family from the manager by name.
3. Get a handle to a single Metric from the family handle by providing values for all label dimensions.

Getting a family handle from the manager involves locking a mutex on the manager. Likewise, getting a Metric handle from the family involves locking a mutex on the family object. Hence, developers should get the Metrics object ideally *once* during initialization when adding instrumentation to a component and then hold on to that handle indefinitely.

In the Telemetry API, we call a Metric without any label dimension *singleton* since its family can only have exactly one member.

### C++ API

The C++ Telemetry API offers two flavors for each of its three Metric types (i.e., gauges, counters and histograms): one for 64-bit integer values (`int64_t`) and one for floating points (`double`). The integer versions can leverage more efficient atomic operations on most platforms, but the API is identical otherwise. As a rule of thumb, use the integer version when dealing with events that can only ever change in whole numbers such as the number of open connections. Otherwise (or when in doubt), use the `double` version.

The Telemetry manager basically represents a registry of Metric families. For each family, the manager stores:

- A prefix to group related families together. In "C++ speak", we would call prefixes namespaces. Metrics internal to Zeek should use the prefix "zeek".
- A unique name (unique within the prefix).
- A list of label dimensions.
- Human-readable helptext that Prometheus/Grafana should display to consumers of the data.
- The unit of measurement. Prometheus recommends sticking to base units, e.g., "seconds" or "bytes". Dimensionless counts use the pseudo-unit "1".
- A boolean flag that indicates whether the Metric represents an accumulated sum, where only the total value is of interest.

Zeek encodes all of this information when exporting data to Prometheus. Consider this example:

```cpp
auto fam = zeek::telemetry_mgr->CounterFamily("zeek", "my-counter", {"label1", "label2"}, "My useful helptext.", "1", true);
auto hdl = fam.GetOrAdd({"label1", "foo"}, {"label2", "bar"});
hdl.Inc();
```

The Prometheus output for this metric would look somewhat like this:

```txt
# HELP zeek_my_counter_total My useful helptext.
# TYPE zeek_my_counter_total counter
zeek_my_counter_total{label1="foo", label2="bar"} 1.000000 1612538124000
```

Note that Zeek converts the hyphenated name `my-counter` to the underscore style preferred by Prometheus (i.e., `my_counter`). Zeek encodes Metric names as `<prefix>_<name>(_<unit>)(_total)`, whereas Zeek omits the unit when passing the pseudo-unit "1" and omits the `_total` suffix when passing `false` as the last argument to `CounterFamily` (or omitting the argument since it defaults to `false`). Further, Prometheus uses floating point numbers for all Metric values. Hence, Zeek may render all values using floating point notation even when using integers internally. The third row in the Prometheus example output above (1612538124000) stores the UNIX timestamp for the scraped value.

The manager also provides convenience functions for retrieving singletons Metrics. For example, the manager would return the Metric object directly (rather than the family) for the gauge called `open-connections` below:

```cpp
auto hdl = zeek::telemetry_mgr->GaugeSingleton("zeek", "open-connections", "Number of open connections.");
hdl.Inc(42);
```

Note that both the unit (defaults to "1") and the `is_sum` flag (defaults to `false`) are optional. The rendered Prometheus output for the example would look as follows:

```txt
# HELP zeek_open_connections Number of open connections.
# TYPE zeek_open_connections gauge
zeek_open_connections 42.000000 1612538124000
```

To retrieve floating point Metric objects, pass `double` as template argument to the getter function. For example, `zeek::telemetry_mgr->GaugeSingleton<double>(...)`.

For seeing all available getter functions on the manager, please see
https://github.com/zeek/zeek/blob/master/src/telemetry/Manager.h.

### Zeek Scripting API

Currently, there is only a collection of BIFs available that wrap the C++ API. The BIFs are inconvenient to use on their own but are designated as building block for a higher-level Telemetry scripting framework that should follow soon. See https://github.com/zeek/zeek/issues/1491.

That being said, early adopters that wish to instrument their scripts without having to wait on the new framework can look at Zeek's btest suites on the Telemetry BIFs as a starting point: https://github.com/zeek/zeek/tree/master/testing/btest/telemetry. The directory contains one test script for each Metric type, each calling most (if not all) BIFs for that Metric type in both flavors (integers and doubles).

For digging deeper into the Telemetry BIFs (or for contributing), users can find the implementation at https://github.com/zeek/zeek/blob/master/src/telemetry/telemetry.bif.