---
title: "APP FND Toolkit"
source: "https://pages.github.tools.sap/application-foundation/agent-documentation/#destinations"
author:
published:
created: 2026-04-11
description:
tags:
  - "clippings"
---
## Code-based Agents

### Using Destinations

#### Access BTP Cockpit

Destinations allow your agents to securely connect to external services and APIs with managed authentication.

Navigate to your BTP Cockpit:

1. Log in to SAP BTP Cockpit
2. Navigate to your **Subaccount**
3. Go to **Connectivity** → **Destinations**
4. Click **New Destination** to create one

⚠️ Warning:

**Don't use uppercase letters or underscores** in your destination name. Instead of underscores use dashes, e.g., call it `my-s4-system` and not `My_S4_system`.  
The names should **not be longer than 32 characters.**

What are Destinations?

Destinations store connection details and credentials for external services, allowing your agents to:

- Connect to REST APIs securely
- Manage authentication centrally
- Support OAuth2, Basic Auth, and more
- Enable connectivity across cloud and on-premise systems

Pro Tip:

Use destination names that clearly describe the service they connect to, like `northwind-api` or `sap-s4-system`.

In case you need more detailed instructions, use the `SAP developer tutorial for creating destinations`.

#### Configure Destination

Configure your destination with the necessary connection details and authentication settings.

Example destination configuration:

```
{
  "Name": "my-api-destination",
  "Type": "HTTP",
  "URL": "https://api.example.com",
  "Authentication": "OAuth2ClientCredentials",
  "ProxyType": "Internet",
  "tokenServiceURL": "https://oauth.example.com/token",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret"
}
```

Common configuration fields:

- `Name`: Unique identifier for your destination
- `Type`: HTTP for REST APIs, RFC for SAP systems
- `URL`: Base URL of the target service
- `Authentication`: NoAuthentication, BasicAuthentication, OAuth2ClientCredentials, etc.
- `ProxyType`: Internet (cloud) or OnPremise (via Cloud Connector)

Security Best Practice:

Store sensitive credentials like client secrets securely in BTP Cockpit. Never hardcode credentials in your agent code.

#### Use in Your Agent

Access destinations using the Transparent Proxy (Required for on-premise connections).

Now Available: SDK Transparent Proxy Support

The SDK now provides built-in transparent proxy support, making it easier to route requests through the connectivity proxy for on-premise systems and private network resources.

SDK Transparent Proxy Examples:

```
# Using Transparent Proxy with SDK

# Enable proxy by default (uses APPFND_CONHOS_TRANSP_PROXY env var)
client = create_client(instance="default", use_default_proxy=True)

# All get methods now return TransparentProxyDestination
dest = client.get_instance_destination("my-destination")
dest = client.get_subaccount_destination("my-destination", 
    access_strategy=AccessStrategy.PROVIDER_ONLY)
dest = client.get_destination("my-api")

# Or enable per-request
client = create_client(instance="default")
dest = client.get_instance_destination("my-destination", proxy_enabled=True)

# TransparentProxyDestination includes:
# - url: "http://connectivity-proxy.my-namespace"
# - headers: {"X-destination-name": "my-destination"}
```

Transparent Proxy Configuration & Usage:

- **Client-Level Default:** Enable `use_default_proxy=True` when creating the client (uses APPFND\_CONHOS\_TRANSP\_PROXY env var)
- **Explicit Configuration:** Use `set_proxy()` method to configure proxy after client creation
- **Per-Request Override:** Set `proxy_enabled` parameter in get methods to override client default
- **Works with all APIs:** V1 Admin API (`get_instance_destination`, `get_subaccount_destination`) and V2 Runtime API (`get_destination`)

Direct Gateway Access (Alternative):

You can also directly access the transparent proxy gateway:

```
# bash - Using Transparent Proxy Example
curl appfnd-destination-proxy.app-fnd-managed -H "X-destination-name: destination-name"
```

⚠️ Important Notes:

- Transparent proxy is **only available in cloud mode** (not in local development)
- When using SDK proxy support, destination configuration is retrieved by the proxy service automatically
- The SDK returns `TransparentProxyDestination` with pre-configured URL and headers
- V2 Runtime API (`get_destination`) supports proxy with automatic token retrieval for OAuth2 destinations

Directly access destinations in your agent code using the Application Foundation SDK.

Request destination binding in app.yaml:

```
# app.yaml - Request Destination service binding
apiVersion: workload.appfnd.sap/v1
kind: Agent
spec:
  requires:
    - name: destination-instance-name
      service: destination
      plan: lite
```

Use the Destination Service SDK:

```
# Using Destination Service in your agent
from application_foundation.destination import (
    create_client,
    Level,
    AccessStrategy,
    ConsumptionOptions
)

# Create destination client
# NOTE: Use the same destination instance name defined in the app.yaml file
client = create_client(instance="destination-instance-name")

# V1 Admin API - Get destination configuration
dest_instance = client.get_instance_destination("my-destination")
dest_subaccount = client.get_subaccount_destination(
    "my-destination", 
    access_strategy=AccessStrategy.PROVIDER_ONLY
)

# V2 Runtime API - Get destination with automatic token retrieval
dest = client.get_destination("my-api")
# With options for fragment and tenant context
options = ConsumptionOptions(fragment_name="production", tenant="tenant-1")
dest = client.get_destination("my-api", options=options)
```

⚠️ Important:

The destination instance name must **exactly match** the name specified in your `app.yaml` file. This is critical for the correctly usage of the Destination module of SDK.

SDK Features:

- Automatic token refresh for OAuth2
- Environment-specific destination resolution
- Built-in transparent proxy support for on-premise connectivity
- Flexible proxy configuration (client-level, explicit, or per-request)

Ready to Connect!

Your agent can now securely access external services through configured destinations. ✓

#### Principal Propagation

Principal Propagation allows your agent to forward the authenticated user's identity to downstream SAP services, so the target system enforces authorization based on the actual user—not just the agent's service account. The approach differs depending on whether your destination is Internet-accessible or On-Premise.

🌐 Internet Destinations

Cloud-to-cloud scenarios

Authentication: OAuth2JWTBearer

🏢 On-Premise Destinations

Via Cloud Connector (S/4HANA PCE, etc.)

Authentication: PrincipalPropagation

🌐 Internet Destinations (OAuth2JWTBearer)

For Internet-accessible APIs (cloud-to-cloud), the recommended approach is `OAuth2JWTBearer` authentication. The Destination Service automatically exchanges the user's JWT for a token valid for the target system.

How it works:

1. User authenticates → your agent receives their JWT in the incoming request
2. Agent calls the Destination Service V2 API (`get_destination`)
3. Destination Service performs the JWT bearer token exchange (RFC 7523)
4. Target API receives a token scoped to the user's identity and applies their authorizations

Destination configuration (BTP Cockpit):

```
{
  "Name": "app2app",
  "Type": "HTTP",
  "Description": "",
  "URL": "https://<app2 url>",
  "ProxyType": "Internet",
  "Authentication": "OAuth2JWTBearer",
  "clientId": "<app1 client id>",
  "clientSecret": "<app1 client secret>",
  "tokenServiceURL": "https://<SAP Cloud Identity Services tenant url>/oauth2/token",
  "tokenServiceURLType": "Dedicated",
  "tokenService.body.resource": "<app2 reference>"
}
```

SDK usage:

```
# Internet: Principal Propagation with OAuth2JWTBearer (cloud-to-cloud)
# The Destination Service V2 API exchanges the user's JWT for a target-system token

from application_foundation.destination import create_client

client = create_client(instance="destination-instance-name")

# V2 Runtime API - when the destination uses OAuth2JWTBearer,
# the Destination Service performs the token exchange automatically.
# The returned destination already contains the exchanged token in its headers.
dest = client.get_destination("my-cloud-api")

# Use dest.url and dest.headers to call the API on behalf of the user
import httpx
response = httpx.get(dest.url + "/path", headers=dest.headers)
```

🏢 On-Premise Destinations (PrincipalPropagation)

For on-premise systems connected via Cloud Connector (e.g., S/4HANA PCE), use the `PrincipalPropagation` authentication type with `ProxyType: OnPremise`.

Requirements:

- Destination configured with `Authentication: PrincipalPropagation` and `ProxyType: OnPremise`
- Must be used with the `Transparent Proxy` feature
- Requires SDK version `≥1.4.4`
- Cloud Connector properly configured between your on-premise system and BTP

Forward the user token using the SDK:

```
# On-Premise: Forwarding Principal Propagation token via Transparent Proxy
from application_foundation.destination import create_client, AccessStrategy, TransparentProxyHeader

client = create_client(instance="default", use_default_proxy=True)

dest = client.get_destination("my-onpremise-api")

# Set the user's JWT so the Transparent Proxy can forward identity
# to the on-premise system via Cloud Connector
dest.set_header(TransparentProxyHeader.AUTHORIZATION, "Bearer <user-jwt-from-request>")
```

#### Agent Identity

For scenarios where your agent needs to authenticate to another service using its own identity (instead of forwarding the user's identity with Principal Propagation), you can create and use an agent identity.

Agent User How-To

The details for how to create and use an agent user are still being finalized, details can be found at [Agent User PoC How-To](https://github.tools.sap/AIAM/iam-for-agents/blob/main/Agent-User-PoC-How-To.md)