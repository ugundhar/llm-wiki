---
title: "APP FND Toolkit"
source: "https://pages.github.tools.sap/application-foundation/agent-documentation/#debugging"
author:
published:
created: 2026-04-11
description:
tags:
  - "clippings"
---
## Code-based Agents

### Debugging / Tracing

#### Add Debug Logging

Implement comprehensive logging in your agent code to track execution flow and identify issues.

Example debug logging setup:

```
// Enable debug logging in your agent
import logging

# Configure logging level
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

logger = logging.getLogger(__name__)

# Add debug statements
logger.debug("Processing request with parameters: %s", params)
logger.info("Agent execution started")
logger.error("Failed to connect to API: %s", error)
```

Logging Best Practices:

- **DEBUG**: Detailed information for diagnosing problems
- **INFO**: General informational messages about agent execution
- **WARNING**: Warning messages for potentially harmful situations
- **ERROR**: Error messages when the agent encounters issues
- **CRITICAL**: Critical issues that may cause agent failure

⚠️ Tip:

Use structured logging with context (timestamps, request IDs, user info) to make debugging easier in production. Avoid logging sensitive information like passwords or tokens.

#### Find Your Pod

Before viewing logs, you need to identify your agent's pod in the Kyma cluster.

Commands to find your pod:

```
# List all pods in your namespace
kubectl get pods -n <namespace>

# Find pods by label (your agent's deployment)
kubectl get pods -n <namespace> -l app=your-agent-name

# Get detailed pod information
kubectl describe pod <pod-name> -n <namespace>

# Check pod status and events
kubectl get events -n <namespace> --sort-by='.lastTimestamp'
```

Understanding Pod Names:

- Pod names typically follow the pattern: `<agent-name>-<deployment-id>-<random-string>`
- Your namespace is usually tied to your Application Foundation project
- Use labels to filter pods belonging to your specific agent

Pro Tip:

Use `kubectl get pods -w` to watch pods in real-time and see status changes as they happen.

#### Download kubectl

To access your agent's logs and debug in the Kyma cluster, you need to download and configure kubectl from the BTP Cockpit.

Steps to download kubectl:

1. Log in to your **SAP BTP Cockpit**
2. Navigate to your **Subaccount**
3. Go to **Services** → **Instances and Subscriptions**
4. Find your Kyma environment instance
5. Click on the instance to open the Kyma Dashboard

Kyma Dashboard - Download kubectl:

![Kyma Dashboard showing kubectl download button](https://pages.github.tools.sap/application-foundation/agent-documentation/assets/dashboard-CN-HTKJb.png)

After Downloading:

- The dashboard will provide you with a **kubeconfig** file
- Download and save the kubeconfig file to your local machine
- Set the `KUBECONFIG` environment variable to point to this file
- Verify your connection with `kubectl cluster-info`

⚠️ Important:

Keep your kubeconfig file secure as it contains credentials to access your Kyma cluster. Never commit it to version control or share it publicly.

#### View Logs in UI

View your agent's logs directly in the Kyma Dashboard for a visual, user-friendly debugging experience.

Steps to view logs in the UI:

1. Open the **Kyma Dashboard** from BTP Cockpit
2. Navigate to **Workloads** → **Pods**
3. Find your agent's pod in the list
4. Click on the pod name to view details
5. Click the **Logs** tab to view real-time logs

Kyma Dashboard - Logs View:

![Kyma Dashboard showing pod logs view](https://pages.github.tools.sap/application-foundation/agent-documentation/assets/logs-view-DZwkKGQV.png)

UI Features:

- **Real-time streaming**: Logs update automatically as new entries arrive
- **Search & filter**: Quickly find specific log entries
- **Download logs**: Export logs for offline analysis
- **Multi-container support**: Switch between containers in the same pod

#### View Logs via CLI

Access and monitor your agent's logs using kubectl commands for advanced troubleshooting and automation.

Basic log viewing commands:

```
# View logs from your agent pod
kubectl logs <pod-name> -n <namespace>

# Follow logs in real-time
kubectl logs -f <pod-name> -n <namespace>

# View logs from previous pod instance (after crash/restart)
kubectl logs <pod-name> -n <namespace> --previous

# View logs from a specific container in a pod
kubectl logs <pod-name> -c <container-name> -n <namespace>

# Tail last 100 lines
kubectl logs <pod-name> -n <namespace> --tail=100
```

Common Log Viewing Scenarios:

- Use `-f` flag to follow logs in real-time (like tail -f)
- Check previous logs with `--previous` if your pod crashed
- Limit output with `--tail=N` to see last N lines
- Add `--timestamps` to see when each log entry was created

⚠️ Important:

Logs are ephemeral in Kubernetes. Once a pod is deleted, its logs are gone. Consider using a logging solution for long-term log retention.

#### Advanced Debugging

Use advanced kubectl commands for deeper debugging and troubleshooting of your agent.

Advanced debugging techniques:

```
# Execute commands inside running pod
kubectl exec -it <pod-name> -n <namespace> -- /bin/sh

# Port-forward to access your agent locally
kubectl port-forward <pod-name> 8080:8080 -n <namespace>

# Stream logs from all pods with a label
kubectl logs -f -l app=your-agent-name -n <namespace> --all-containers=true

# View logs with timestamps
kubectl logs <pod-name> -n <namespace> --timestamps=true

# Filter logs by time range (last 1 hour)
kubectl logs <pod-name> -n <namespace> --since=1h
```

Advanced Debugging Strategies:

- **kubectl exec**: Access the running container's shell for live debugging
- **Port forwarding**: Test your agent locally by forwarding its port
- **Log aggregation**: View logs from multiple pods simultaneously
- **Time filtering**: Focus on recent logs using `--since` flag

You're Ready to Debug!

With these tools and techniques, you can effectively troubleshoot and monitor your agents in the Kyma cluster. ✓