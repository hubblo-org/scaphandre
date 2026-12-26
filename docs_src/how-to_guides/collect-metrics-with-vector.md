# Collect Scaphandre metrics with Vector

Vector can scrape the [Prometheus exporter](../references/exporter-prometheus.md)
directly. You can use this setup without running a Prometheus server.

Start Scaphandre on the same host as Vector, binding the exporter to loopback:

```sh
scaphandre prometheus --address 127.0.0.1
```

In another terminal, check that `curl http://127.0.0.1:8080/metrics` returns
metrics. Save this example as `vector.yaml`:

```yaml
sources:
  scaphandre:
    type: prometheus_scrape
    endpoints:
      - http://127.0.0.1:8080/metrics
    scrape_interval_secs: 15

sinks:
  preview:
    type: console
    inputs: [scaphandre]
    encoding:
      codec: json
```

Run `vector --config vector.yaml`. The console sink prints the collected
[metrics](../references/metrics.md) as JSON. Look for a metric such as
`scaph_host_power_microwatts` if your sensor provides host power readings.

To forward metrics to your existing destination, add the `scaphandre`
source to your Vector configuration and include `scaphandre` in the
`inputs` of a sink that accepts metrics. You can omit the preview sink.

If Vector runs in a separate container, its loopback address points to
that container. Use an exporter address reachable from Vector and update
`endpoints` to match. See Vector's
[Prometheus scrape source](https://vector.dev/docs/reference/configuration/sources/prometheus_scrape/)
for more options.
