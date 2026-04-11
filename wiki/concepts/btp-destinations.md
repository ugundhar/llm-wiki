# BTP Destinations

**Type**: Infrastructure Component  
**Domain**: SAP BTP, AI Agents  
**Source**: APP FND Toolkit 4 (§Using Destinations)

---

## Definition

**Destinations** are configuration objects in SAP BTP that store connection details and credentials for external services. They enable agents to securely connect to APIs with centrally managed authentication.

## What Destinations Provide

- Connect to REST APIs securely
- Manage authentication centrally
- Support OAuth2, Basic Auth, and more
- Enable connectivity across cloud and on-premise systems

## Accessing Destinations

**BTP Cockpit Navigation**:
1. Log in to SAP BTP Cockpit
2. Navigate to your **Subaccount**
3. Go to **Connectivity** → **Destinations**
4. Click **New Destination** to create one

⚠️ **Naming Conventions**:
- ❌ Don't use uppercase letters or underscores
- ✅ Use dashes instead: `my-s4-system` not `My_S4_system`
- ❌ Max 32 characters

💡 **Pro Tip**: Use descriptive names like `northwind-api` or `sap-s4-system`

## Configuration Example

```json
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

### Common Configuration Fields

- **Name**: Unique identifier for your destination
- **Type**: `HTTP` for REST APIs, `RFC` for SAP systems
- **URL**: Base URL of the target service
- **Authentication**: 
  - `NoAuthentication`
  - `BasicAuthentication`
  - `OAuth2ClientCredentials`
  - `OAuth2JWTBearer` (for principal propagation)
  - `PrincipalPropagation` (for on-premise)
- **ProxyType**: 
  - `Internet` (cloud)
  - `OnPremise` (via Cloud Connector)

🔒 **Security Best Practice**: Store sensitive credentials like client secrets securely in BTP Cockpit. Never hardcode credentials in agent code.

## Usage in Agents

### 1. Request Destination Binding in app.yaml

```yaml
# app.yaml - Request Destination service binding
apiVersion: workload.appfnd.sap/v1
kind: Agent
spec:
  requires:
    - name: destination-instance-name
      service: destination
      plan: lite
```

⚠️ **Important**: The destination instance name must **exactly match** the name in `app.yaml`.

### 2. Use Destination Service SDK

```python
from application_foundation.destination import (
    create_client,
    Level,
    AccessStrategy,
    ConsumptionOptions
)

# Create destination client
# NOTE: Use the same destination instance name defined in app.yaml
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

## SDK Features

- ✅ Automatic token refresh for OAuth2
- ✅ Environment-specific destination resolution
- ✅ Built-in transparent proxy support for on-premise connectivity
- ✅ Flexible proxy configuration (client-level, explicit, or per-request)

## Related Concepts

- [[transparent-proxy.md]] - Routing requests through connectivity proxy for on-premise systems
- [[principal-propagation.md]] - Forwarding user identity to downstream services
- [[sap-ai-core.md]] - SAP's AI/ML service that uses destinations

---

**Why It Matters**: Destinations provide a secure, centralized way to manage external service connections. Critical for agents that need to integrate with SAP systems, third-party APIs, or on-premise resources.
