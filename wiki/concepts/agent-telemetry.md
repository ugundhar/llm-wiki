# Agent Telemetry

**Type**: Observability Concept  
**Domain**: SAP AI Agents, Monitoring  
**Source**: APP FND Toolkit 5 (§Telemetry)

---

## Definition

**Agent Telemetry** enables monitoring performance, troubleshooting issues, and gaining insights into agent behavior. All telemetry data — traces, metrics, and logs — flows to Application Foundation's **OctoRoute** producer, centralizing it for consumption.

## Three Pillars

| Type | Status | Description |
|------|--------|-------------|
| **Traces** | ✅ Available | Track execution flow, auto-instrument AI models |
| **Metrics** | 🔜 Coming Soon | Performance measurements (via OTEL collector) |
| **Logs** | 🔜 Coming Soon | Structured log output (via OTEL collector) |

---

## Traces

### Auto-Instrumentation

Automatically instrument AI model calls:

```python
from application_foundation.common.telemetry import auto_instrument

auto_instrument()  # Initialize once at startup

from litellm import completion
# Automatically instrumented
response = completion(model="gpt-4", messages=[...])
```

### Context Overlay

Enrich trace spans with custom attributes:

```python
from application_foundation.common.telemetry import context_overlay, GenAIOperation

with context_overlay(GenAIOperation.CHAT, {
    "correlation_id": "123", 
    "custom_attr": "custom_ttr"
}):
    # All correlated through the custom attributes dict
    response = process_user_request(message)
    action = parse_user_response(response)
    ...
```

**Use Cases**:
- Correlation IDs for tracing requests across services
- Custom attributes for business context
- Operation types (CHAT, COMPLETION, etc.)

---

## Metrics

🔜 **Coming Soon**: SDK helpers for metrics not yet available.

**Current Approach**: The managed runtime offers an OTEL collector out of the box. Plug in your metrics and they'll automatically flow to OctoRoute.

---

## Logs

🔜 **Coming Soon**: SDK helpers for logs not yet available.

**Current Approach**: The managed runtime offers an OTEL collector out of the box. Plug in your logs and they'll automatically flow to OctoRoute.

---

## Direct OTEL Integration

The managed runtime exposes an OTEL collector endpoint via the `OTEL_EXPORTER_OTLP_ENDPOINT` environment variable.

```python
import os

# Configure your traces/metrics/logs with this url
appfnd_collector_endpoint = os.getenv('OTEL_EXPORTER_OTLP_ENDPOINT')
```

Configure your OTEL exporters to use this endpoint, and telemetry automatically flows to OctoRoute.

---

## OctoRoute

**OctoRoute** is Application Foundation's centralized telemetry producer. It:
- Receives all telemetry data (traces, metrics, logs)
- Enables custom consumers to process data
- Provides a single integration point

---

## SDK Documentation

[View SDK Telemetry Documentation](https://github.tools.sap/application-foundation/sdk-python/blob/demo-agent-telemetry/src/application_foundation/common/telemetry/user-guide.md)

---

## Related Concepts

- [[agent-debugging.md]] - Debugging and viewing logs for agents
- [[sap-ai-core.md]] - AI service where agents run
- [[app-fnd-toolkit.md]] - Complete toolkit for building agents

---

**Why It Matters**: Telemetry is critical for production agents. Without visibility into traces, metrics, and logs, troubleshooting issues and optimizing performance becomes impossible. Auto-instrumentation makes this easy to adopt.
