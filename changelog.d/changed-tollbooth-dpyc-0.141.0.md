- tollbooth-dpyc 0.140.0 → 0.141.0, with the `telemetry` extra. Request-driven
  OpenTelemetry metrics now record in process, and `service_status` publishes
  `telemetry_version` 1 and a compact `telemetry` snapshot. An OTLP push runs
  only when `OTEL_EXPORTER_OTLP_ENDPOINT` is set.
