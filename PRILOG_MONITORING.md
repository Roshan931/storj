# Prilog monitoring

This repository is prepared to send application errors and traces to Prilog through OpenTelemetry.

## Complete the setup

1. Install the OpenTelemetry distribution and OTLP exporter for your application runtime.
2. Add the generated OTEL_* values to your deployment secret manager; never commit the token.
3. Start the application with OpenTelemetry zero-code instrumentation where your runtime supports it.
4. Deploy storj and send one test exception so Prilog can verify the connection.
5. The selected repository provider is github.

## Runtime examples

Python: `pip install opentelemetry-distro opentelemetry-exporter-otlp && opentelemetry-bootstrap -a install`, then launch with `opentelemetry-instrument`.

Node.js: install `@opentelemetry/auto-instrumentations-node` and load its register module before the application entry point.

Other runtimes: use the official OpenTelemetry OTLP HTTP/protobuf exporter with the variables in `.prilog/monitoring.env.example`.

After deployment, send one test exception. The service remains in Waiting for telemetry until Prilog receives it.
