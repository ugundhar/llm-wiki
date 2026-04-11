---
title: "APP FND Toolkit"
source: "https://pages.github.tools.sap/application-foundation/agent-documentation/#telemetry"
author:
published:
created: 2026-04-11
description:
tags:
  - "clippings"
---
## Code-based Agents

### Telemetry

Instrument your agents with telemetry to monitor performance, troubleshoot issues, and gain insights into your agent's behavior. All telemetry data — traces, metrics, and logs — flows to Application Foundation's **OctoRoute** producer, centralizing it and enabling you to create your own consumers.

[View SDK Telemetry Documentation](https://github.tools.sap/application-foundation/sdk-python/blob/demo-agent-telemetry/src/application_foundation/common/telemetry/user-guide.md)

#### Traces

Available

The SDK provides helpers for traces, including auto-instrumentation for AI models and context overlays for contextual spans.

Auto-Instrumentation

```
from application_foundation.common.telemetry import auto_instrument

auto_instrument()  # Initialize once at startup

from litellm import completion
# Automatically instrumented
response = completion(model="gpt-4", messages=[...])
```

Enrich Trace Spans with Context Overlay

```
from application_foundation.common.telemetry import context_overlay, GenAIOperation

with context_overlay(GenAIOperation.CHAT, {"correlation_id": "123", "custom_attr": "custom_ttr"}):
    # All correlated through the custom attributes dict
    response = process_user_request(message)
    action = parse_user_response(response)
    ...
```

#### Metrics

Coming Soon

SDK helpers for metrics are not yet available. However, the managed runtime offers an OTEL collector out of the box. Plug in your metrics and they'll automatically flow to OctoRoute.

#### Logs

Coming Soon

SDK helpers for logs are not yet available. However, the managed runtime offers an OTEL collector out of the box. Plug in your logs and they'll automatically flow to OctoRoute.

Direct OTEL Integration

The managed runtime exposes an OTEL collector endpoint via the `OTEL_EXPORTER_OTLP_ENDPOINT` environment variable. Configure your OTEL exporters to use this endpoint, and your telemetry will automatically flow to OctoRoute.

```
import os

# Configure your traces/metrics/logs with this url.
appfnd_collector_endpoint = os.getenv('OTEL_EXPORTER_OTLP_ENDPOINT')
```