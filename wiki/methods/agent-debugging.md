# Agent Debugging and Tracing

**Source**: [APP FND Agent Documentation - Debugging](https://pages.github.tools.sap/application-foundation/agent-documentation/#debugging)

---

## Overview

Comprehensive guide for debugging and troubleshooting AI agents running on SAP Application Foundation / Kyma cluster.

---

## 1. Add Debug Logging

Implement comprehensive logging in your agent code to track execution flow.

### Setup

```python
import logging

# Configure logging level
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

logger = logging.getLogger(__name__)

# Usage
logger.debug("Processing request with parameters: %s", params)
logger.info("Agent execution started")
logger.error("Failed to connect to API: %s", error)
```

### Log Levels

| Level | Use Case |
|-------|----------|
| **DEBUG** | Detailed information for diagnosing problems |
| **INFO** | General informational messages about execution |
| **WARNING** | Potentially harmful situations |
| **ERROR** | Errors when agent encounters issues |
| **CRITICAL** | Critical issues that may cause failure |

### Best Practices

- Use structured logging with context (timestamps, request IDs)
- **Never log sensitive information** (passwords, tokens, API keys)
- Include correlation IDs for tracing requests across services

---

## 2. Find Your Pod

Identify your agent's pod in the Kyma cluster before viewing logs.

### Commands

```bash
# List all pods in your namespace
kubectl get pods -n <namespace>

# Find pods by label (your agent's deployment)
kubectl get pods -n <namespace> -l app=your-agent-name

# Get detailed pod information
kubectl describe pod <pod-name> -n <namespace>

# Check pod status and events
kubectl get events -n <namespace> --sort-by='.lastTimestamp'
```

### Pod Naming Convention

```
<agent-name>-<deployment-id>-<random-string>
```

Example: `my-sales-agent-7d9f8b6c4-x2k9p`

**Pro Tip**: Use `kubectl get pods -w` to watch pods in real-time.

---

## 3. Download kubectl

To access logs, you need kubectl configured for your Kyma cluster.

### Steps

1. Log in to **SAP BTP Cockpit**
2. Navigate to your **Subaccount**
3. Go to **Services** → **Instances and Subscriptions**
4. Find your Kyma environment instance
5. Open the **Kyma Dashboard**
6. Download **kubeconfig** file

### Configure kubectl

```bash
# Set environment variable
export KUBECONFIG=/path/to/your/kubeconfig.yaml

# Verify connection
kubectl cluster-info
```

⚠️ **Security**: Never commit kubeconfig to version control!

---

## 4. View Logs in UI

Visual debugging through Kyma Dashboard.

### Steps

1. Open **Kyma Dashboard** from BTP Cockpit
2. Navigate to **Workloads** → **Pods**
3. Find your agent's pod
4. Click pod name → **Logs** tab

### UI Features

- **Real-time streaming** - Auto-updates
- **Search & filter** - Find specific entries
- **Download logs** - Export for offline analysis
- **Multi-container** - Switch between containers

---

## 5. View Logs via CLI

Command-line log access for advanced troubleshooting.

### Basic Commands

```bash
# View logs
kubectl logs <pod-name> -n <namespace>

# Follow logs in real-time (like tail -f)
kubectl logs -f <pod-name> -n <namespace>

# View logs from crashed pod
kubectl logs <pod-name> -n <namespace> --previous

# View specific container logs
kubectl logs <pod-name> -c <container-name> -n <namespace>

# Tail last 100 lines
kubectl logs <pod-name> -n <namespace> --tail=100

# Logs with timestamps
kubectl logs <pod-name> -n <namespace> --timestamps=true

# Logs from last hour
kubectl logs <pod-name> -n <namespace> --since=1h
```

### Common Flags

| Flag | Purpose |
|------|---------|
| `-f` | Follow/stream logs in real-time |
| `--previous` | Logs from previous (crashed) instance |
| `--tail=N` | Last N lines only |
| `--timestamps` | Show timestamps |
| `--since=1h` | Logs from time period |

⚠️ **Note**: Logs are ephemeral - use logging solution for retention.

---

## 6. Advanced Debugging

Deep debugging techniques for complex issues.

### Commands

```bash
# Shell into running pod
kubectl exec -it <pod-name> -n <namespace> -- /bin/sh

# Port-forward to test locally
kubectl port-forward <pod-name> 8080:8080 -n <namespace>

# Stream logs from ALL pods with label
kubectl logs -f -l app=your-agent-name -n <namespace> --all-containers=true
```

### Strategies

| Technique | Use Case |
|-----------|----------|
| `kubectl exec` | Access container shell for live debugging |
| Port forwarding | Test agent locally via forwarded port |
| Log aggregation | View logs from multiple pods at once |
| Time filtering | Focus on recent issues with `--since` |

---

## Quick Reference

### Debugging Checklist

- [ ] Check pod status: `kubectl get pods -n <namespace>`
- [ ] View recent events: `kubectl get events -n <namespace>`
- [ ] Check logs: `kubectl logs <pod> -n <namespace>`
- [ ] Check previous crash: `kubectl logs <pod> --previous`
- [ ] Describe pod for details: `kubectl describe pod <pod>`
- [ ] Shell in if needed: `kubectl exec -it <pod> -- /bin/sh`

---

## Related Concepts

- [[../concepts/sap-ai-core.md]] - Runtime infrastructure
- [[app-fnd-toolkit.md]] - Full training course
- [[../concepts/a2a-protocol.md]] - Agent communication

## Source

[APP FND Agent Documentation - Debugging/Tracing](https://pages.github.tools.sap/application-foundation/agent-documentation/#debugging)
